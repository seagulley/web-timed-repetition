# Data Flow Explanation

## Overview
The application uses an offline-first architecture where all data operations happen locally first, then sync to the server when online.

## Read Flow (Offline-First)

### 1. Initial Load
```
User opens app
    ↓
Check IndexedDB for existing data
    ↓
Display data from IndexedDB (instant)
    ↓
If online: Trigger background sync
    ↓
Sync updates IndexedDB
    ↓
TanStack Query invalidates cache
    ↓
UI re-renders with fresh data
```

### 2. Subsequent Reads
```
User navigates to deck
    ↓
TanStack Query checks cache
    ↓
If cache valid: Return cached data
    ↓
If cache stale: Read from IndexedDB
    ↓
Return to component
    ↓
Background sync updates if needed
```

## Write Flow (Optimistic Updates)

### 1. Create Card (Offline)
```
User fills form and clicks "Save"
    ↓
1. Generate UUID for new card
    ↓
2. Write card to IndexedDB immediately
    ↓
3. Add outbox entry:
   {
     operation: 'create',
     entityType: 'card',
     entityId: generatedUUID,
     payload: cardData,
     createdAt: now
   }
    ↓
4. Update UI optimistically (TanStack Query)
    ↓
5. If online: Trigger sync
   If offline: Queue for later sync
```

### 2. Update Card (Offline)
```
User edits card and saves
    ↓
1. Update card in IndexedDB
   - Set updatedAt = now
    ↓
2. Add outbox entry:
   {
     operation: 'update',
     entityType: 'card',
     entityId: cardId,
     payload: updatedData,
     createdAt: now
   }
    ↓
3. Update UI optimistically
    ↓
4. Trigger sync if online
```

### 3. Delete Card
```
User deletes card
    ↓
1. Mark as deleted in IndexedDB (soft delete) OR
   Remove from IndexedDB (hard delete)
    ↓
2. Add outbox entry:
   {
     operation: 'delete',
     entityType: 'card',
     entityId: cardId,
     payload: null
   }
    ↓
3. Update UI
    ↓
4. Trigger sync
```

### 4. Review Card (Scheduling Update)
```
User answers "Good" during review
    ↓
1. Calculate new schedule using SM-2:
   - Update intervalDays
   - Update easeFactor
   - Update dueAt
   - Increment reps
    ↓
2. Update review_state in IndexedDB
    ↓
3. Add outbox entry for review_state update
    ↓
4. Update UI (move to next card)
    ↓
5. Trigger sync
```

## Sync Flow (Bidirectional)

### When Online + Outbox Has Items
```
Sync trigger (manual or automatic)
    ↓
1. Read all outbox entries from IndexedDB
    ↓
2. Group by entityType for batch processing
    ↓
3. POST /api/sync with:
   {
     mutations: [...outboxEntries],
     lastSyncAt: syncMetadata.lastSyncAt
   }
    ↓
4. Server processes mutations:
   a. Validate auth (JWT)
   b. Apply mutations idempotently
   c. Query all changes since lastSyncAt
   d. Return updates
    ↓
5. Client receives:
   {
     mutations: [...],
     updates: {
       decks: [...],
       cards: [...],
       review_states: [...]
     },
     newSyncAt: timestamp
   }
    ↓
6. Apply server updates to IndexedDB:
   For each update:
     a. Check if local version exists
     b. Compare updatedAt timestamps
     c. If server.newer: Replace local
       If local.newer: Keep local (will sync later)
     d. Update syncedAt = newSyncAt
    ↓
7. Delete successfully synced outbox entries
    ↓
8. Update syncMetadata.lastSyncAt
    ↓
9. Invalidate TanStack Query cache
    ↓
10. UI re-renders with synced data
```

### Conflict Resolution During Sync
```
Server update arrives for card X
    ↓
Check local version of card X
    ↓
If local doesn't exist:
    → Apply server update
    ↓
If local exists:
    Compare updatedAt timestamps
    ↓
    If server.updatedAt > local.updatedAt:
        → Replace local with server version
        → If local has unsynced changes, they're lost
          (last-write-wins)
    ↓
    If local.updatedAt > server.updatedAt:
        → Keep local version
        → Local change will sync on next sync
        → Mark outbox entry for retry
    ↓
    If equal (rare):
        → Prefer server version (source of truth)
```

## CSV Import Flow (Offline)

```
User uploads CSV file
    ↓
1. Parse CSV client-side (browser FileReader)
    ↓
2. User maps columns to fields (front, back, tags)
    ↓
3. For each row:
   a. Generate UUID
   b. Create card object
   c. Write to IndexedDB immediately
   d. Add outbox entry (create)
    ↓
4. Update UI (show new cards)
    ↓
5. If online: Trigger sync
   If offline: Queue for later
```

## Review Queue Generation

```
User clicks "Start Review"
    ↓
1. Read all cards for deck from IndexedDB
    ↓
2. For each card:
   a. Get review_state (if exists)
   b. Calculate if due:
      - state === 'new' → include
      - state === 'learning' && dueAt <= now → include
      - state === 'review' && dueAt <= now → include
   c. If due: add to queue
    ↓
3. Sort queue:
   - Learning cards first (ascending dueAt)
   - Then review cards (ascending dueAt)
   - Then new cards (random order)
    ↓
4. Display first card in queue
    ↓
5. On answer: update review_state, move to next
```

## Manual Override / Cram Mode

```
User enables "Cram Mode" or "Learn Extra"
    ↓
1. Read ALL cards for deck (ignore dueAt)
    ↓
2. Filter by criteria:
   - "Learn Extra": state === 'new'
   - "Cram": all cards
   - User can specify additional filters
    ↓
3. Generate queue (same as normal review)
    ↓
4. During review:
   a. Update review_state normally
   b. Mark as "extra review" (optional flag)
    ↓
5. Schedule updates apply normally
   (No special handling needed - SM-2 handles it)
```

## Data Consistency Guarantees

### Within a Device
- **Immediate Consistency**: All writes to IndexedDB are synchronous
- **Atomic Operations**: Dexie transactions ensure consistency
- **Optimistic Updates**: UI reflects changes immediately

### Across Devices
- **Eventual Consistency**: Changes sync when online
- **Last-Write-Wins**: Conflicts resolved by timestamp
- **No Guaranteed Order**: Simultaneous edits may overwrite each other

### Sync Guarantees
- **At-Least-Once Delivery**: Outbox retries on failure
- **Idempotent Operations**: UUIDs prevent duplicate processing
- **No Data Loss**: All local changes are preserved until synced

