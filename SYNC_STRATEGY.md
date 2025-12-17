# Sync Strategy Details

## Outbox Pattern Implementation

### Purpose
The outbox pattern ensures that all mutations are captured locally before attempting to sync, preventing data loss if the app closes or network fails mid-operation.

### Outbox Entry Structure
```typescript
interface OutboxEntry {
  id: string;                    // Unique ID for this outbox entry
  operation: 'create' | 'update' | 'delete';
  entityType: 'deck' | 'card' | 'review_state';
  entityId: string;              // The entity's ID (cardId, deckId, etc.)
  payload: {
    // For create: full entity data
    // For update: partial entity data (only changed fields)
    // For delete: null or tombstone marker
  };
  createdAt: number;             // Timestamp when entry was created
  retries: number;               // Number of sync attempts
  lastError?: string;            // Last error message (if failed)
}
```

### Mutation Workflow

#### Step 1: Write Locally
```typescript
// Example: Creating a card
async function createCard(deckId: string, front: string, back: string) {
  const cardId = generateUUID();
  const now = Date.now();
  
  // 1. Write to IndexedDB immediately
  await db.cards.add({
    id: cardId,
    deckId,
    front,
    back,
    tags: [],
    createdAt: now,
    updatedAt: now,
  });
  
  // 2. Add to outbox
  await db.outbox.add({
    id: generateUUID(),
    operation: 'create',
    entityType: 'card',
    entityId: cardId,
    payload: { deckId, front, back, tags: [] },
    createdAt: now,
    retries: 0,
  });
  
  // 3. Trigger sync (non-blocking)
  triggerSync();
}
```

#### Step 2: Sync Process
```typescript
async function sync() {
  if (!navigator.onLine) {
    return; // Skip if offline
  }
  
  // 1. Get all pending outbox entries
  const outboxEntries = await db.outbox
    .where('retries').below(MAX_RETRIES)
    .toArray();
  
  if (outboxEntries.length === 0) return;
  
  // 2. Get last sync timestamp
  const syncMeta = await db.syncMetadata.get('lastSync');
  const lastSyncAt = syncMeta?.lastSyncAt || 0;
  
  // 3. Send to server
  try {
    const response = await fetch('/api/sync', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${supabaseToken}`,
      },
      body: JSON.stringify({
        mutations: outboxEntries.map(entry => ({
          id: entry.id,
          operation: entry.operation,
          entityType: entry.entityType,
          entityId: entry.entityId,
          payload: entry.payload,
        })),
        lastSyncAt,
      }),
    });
    
    if (!response.ok) throw new Error('Sync failed');
    
    const result = await response.json();
    
    // 4. Process server updates
    await applyServerUpdates(result.updates, result.newSyncAt);
    
    // 5. Remove synced entries from outbox
    const syncedIds = outboxEntries.map(e => e.id);
    await db.outbox.bulkDelete(syncedIds);
    
    // 6. Update sync metadata
    await db.syncMetadata.put({
      id: 'lastSync',
      lastSyncAt: result.newSyncAt,
      userId: currentUserId,
    });
    
  } catch (error) {
    // 6. Increment retry count for failed entries
    await db.outbox
      .where('id').anyOf(outboxEntries.map(e => e.id))
      .modify(entry => {
        entry.retries += 1;
        entry.lastError = error.message;
      });
  }
}
```

## Server-Side Sync Endpoint

### POST /api/sync

**Request:**
```typescript
{
  mutations: [
    {
      id: string;              // Outbox entry ID (for idempotency)
      operation: 'create' | 'update' | 'delete';
      entityType: 'deck' | 'card' | 'review_state';
      entityId: string;
      payload: any;
    }
  ],
  lastSyncAt: number;          // Timestamp of last successful sync
}
```

**Response:**
```typescript
{
  mutations: [
    {
      id: string;              // Outbox entry ID
      status: 'success' | 'conflict' | 'error';
      serverId?: string;       // Server-generated ID (if create)
      error?: string;
    }
  ],
  updates: {
    decks: Deck[];
    cards: Card[];
    review_states: ReviewState[];
  },
  newSyncAt: number;
}
```

### Server Implementation Logic

```typescript
// Pseudocode for /api/sync handler
async function handleSync(req) {
  const { mutations, lastSyncAt } = req.body;
  const userId = req.user.id;  // From JWT
  
  const transaction = db.transaction();
  
  // 1. Process mutations idempotently
  const mutationResults = [];
  for (const mutation of mutations) {
    try {
      // Check if already processed (idempotency check)
      if (await isAlreadyProcessed(mutation.id)) {
        mutationResults.push({ id: mutation.id, status: 'success' });
        continue;
      }
      
      // Apply mutation based on type
      switch (mutation.operation) {
        case 'create':
          const newEntity = await createEntity(
            mutation.entityType,
            mutation.payload,
            userId,
            mutation.entityId  // Use client ID
          );
          mutationResults.push({
            id: mutation.id,
            status: 'success',
            serverId: newEntity.id,
          });
          break;
          
        case 'update':
          await updateEntity(
            mutation.entityType,
            mutation.entityId,
            mutation.payload,
            userId
          );
          mutationResults.push({ id: mutation.id, status: 'success' });
          break;
          
        case 'delete':
          await deleteEntity(
            mutation.entityType,
            mutation.entityId,
            userId
          );
          mutationResults.push({ id: mutation.id, status: 'success' });
          break;
      }
      
      // Mark as processed
      await markProcessed(mutation.id);
      
    } catch (error) {
      mutationResults.push({
        id: mutation.id,
        status: 'error',
        error: error.message,
      });
    }
  }
  
  // 2. Query all changes since lastSyncAt
  const updates = {
    decks: await getDecksUpdatedSince(userId, lastSyncAt),
    cards: await getCardsUpdatedSince(userId, lastSyncAt),
    review_states: await getReviewStatesUpdatedSince(userId, lastSyncAt),
  };
  
  // 3. Return results
  return {
    mutations: mutationResults,
    updates,
    newSyncAt: Date.now(),
  };
}
```

## Idempotency Strategy

### Client-Side IDs
- All entities use UUIDs generated client-side
- Server accepts and uses client-provided IDs (via Supabase's `gen_random_uuid()` or explicit ID)
- Prevents duplicate creation on retry

### Mutation IDempotency
- Each outbox entry has a unique ID
- Server tracks processed mutation IDs
- Duplicate mutation IDs are ignored (already processed)

### Example: Retry Handling
```
Attempt 1: Send mutation with id="abc123"
  → Network fails, mutation not processed
  
Attempt 2: Send same mutation with id="abc123" (retry)
  → Server checks: "abc123" already processed? No
  → Process mutation, mark "abc123" as processed
  
Attempt 3: Send same mutation again (duplicate retry)
  → Server checks: "abc123" already processed? Yes
  → Skip processing, return success
```

## Conflict Resolution Rules

### Last-Write-Wins (LWW)
The system uses timestamp-based conflict resolution:

1. **Compare `updatedAt` timestamps**
   - Server timestamp is authoritative
   - If server `updatedAt` > local `updatedAt`: Accept server version
   - If local `updatedAt` > server `updatedAt`: Keep local (will sync)

2. **Tie-Breaking**
   - If timestamps are equal: Prefer server version
   - Server is always the source of truth

3. **Handling Conflicts During Sync**
```typescript
async function applyServerUpdates(updates, newSyncAt) {
  // For each server update
  for (const serverCard of updates.cards) {
    const localCard = await db.cards.get(serverCard.id);
    
    if (!localCard) {
      // New card from server
      await db.cards.add({ ...serverCard, syncedAt: newSyncAt });
    } else {
      // Check for conflicts
      if (localCard.syncedAt && localCard.updatedAt > serverCard.updatedAt) {
        // Local is newer and was previously synced
        // Keep local (it will sync on next sync)
        continue;
      } else {
        // Server is newer or equal
        await db.cards.update(serverCard.id, {
          ...serverCard,
          syncedAt: newSyncAt,
        });
      }
    }
  }
}
```

### Conflict Scenarios

**Scenario 1: User edits offline, then syncs**
```
T0: User edits card (local updatedAt = 1000)
T1: User goes online, syncs
T2: Server processes update, sets updatedAt = 1000
T3: Server returns update with updatedAt = 1000
T4: Local compares: local (1000) === server (1000) → Accept server
```

**Scenario 2: Simultaneous edits on different devices**
```
Device A: Edits card at T=1000, syncs → Server updatedAt = 1000
Device B: Edits same card at T=1500 (offline), syncs → Server updatedAt = 1500
Device A: Syncs again, receives update with updatedAt = 1500
  → Local (1000) < Server (1500) → Accept server, lose local changes
```

**Scenario 3: Edit while sync in progress**
```
T0: User edits card (local updatedAt = 1000)
T1: Sync starts, sends update to server
T2: User edits again (local updatedAt = 2000)
T3: Server processes T1 update, returns with updatedAt = 1000
T4: Local compares: local (2000) > server (1000) → Keep local
T5: Next sync sends T2 update (updatedAt = 2000)
```

## Sync Triggers

### Automatic Triggers
1. **Online Event**: When `navigator.onLine` becomes `true`
2. **Periodic**: Every 30 seconds while app is active (if online)
3. **After Mutation**: Trigger sync 500ms after outbox entry is added (debounced)

### Manual Triggers
1. **User Action**: "Sync Now" button
2. **App Focus**: When window regains focus (if online)

### Sync Frequency Limits
- **Minimum Interval**: 5 seconds between sync attempts
- **Max Retries**: 3 attempts per outbox entry
- **Backoff**: Exponential backoff on failure (1s, 2s, 4s)

## Error Handling

### Network Errors
- Increment retry count
- Store error message in outbox entry
- Retry on next sync trigger

### Server Errors (4xx, 5xx)
- For 401/403: Clear auth, redirect to login
- For 409 (conflict): Apply conflict resolution
- For 500: Retry with backoff

### Partial Sync Failures
- Some mutations succeed, others fail
- Server returns status per mutation
- Client removes successful entries from outbox
- Failed entries remain for retry

## Performance Optimizations

### Batch Processing
- Send all outbox entries in one request
- Server processes in transaction
- Reduces network overhead

### Incremental Updates
- Only query changes since `lastSyncAt`
- Reduces payload size
- Faster sync times

### IndexedDB Indexes
- Index by `updatedAt` for fast queries
- Index by `syncedAt` for sync tracking
- Index by `entityType` + `entityId` for lookups

