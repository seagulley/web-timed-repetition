# Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client (Next.js)                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              UI Layer (React Components)              │   │
│  │  - Deck List, Review, Card Editor, Import, Browse    │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         State Management (TanStack Query)             │   │
│  │  - Server state cache                                 │   │
│  │  - Optimistic updates                                 │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │      Local Data Layer (Dexie.js / IndexedDB)         │   │
│  │  - decks, cards, review_states                        │   │
│  │  - outbox (pending mutations)                         │   │
│  │  - sync_metadata (lastSyncAt)                         │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Sync Engine (Custom Logic)                  │   │
│  │  - Outbox pattern                                     │   │
│  │  - Conflict resolution                                │   │
│  │  - Background sync                                    │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────┼──────────────────────────────────┘
                           │ HTTPS (when online)
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                  Backend (Supabase)                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              PostgreSQL Database                      │   │
│  │  - decks (id, user_id, name, timestamps)             │   │
│  │  - cards (id, deck_id, front, back, tags)            │   │
│  │  - review_states (card_id, user_id, scheduling data) │   │
│  │  - RLS policies enforce user isolation                │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │            API Layer (Edge Functions)                 │   │
│  │  - POST /sync (process outbox, return updates)       │   │
│  │  - CSV import endpoint                                │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Supabase Auth                            │   │
│  │  - User authentication                                │   │
│  │  - JWT tokens                                         │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Key Architectural Decisions

### 1. Offline-First Design
- **IndexedDB as Primary Store**: All reads/writes go to IndexedDB first
- **Optimistic UI**: UI updates immediately, sync happens in background
- **No Service Workers**: Pure client-side offline support using IndexedDB

### 2. Data Flow Pattern
1. User action → Write to IndexedDB immediately
2. Add mutation to outbox
3. Trigger sync (if online)
4. Sync applies mutations to server
5. Server returns updates since last sync
6. Apply server updates to IndexedDB
7. Clear synced outbox entries

### 3. Conflict Resolution Strategy
- **Last-Write-Wins**: Based on `updated_at` timestamp
- **Server as Source of Truth**: Server always wins ties
- **Idempotent Operations**: All mutations use client-generated UUIDs

### 4. Sync Architecture
- **Outbox Pattern**: All mutations queued locally before sync
- **Batch Sync**: Send multiple mutations in one request
- **Bidirectional**: Server sends updates, client applies them
- **Retry Logic**: Failed syncs retry automatically on reconnect

### 5. Spaced Repetition
- **Simplified SM-2 Algorithm**: Adapted for Anki-style scheduling
- **Local Calculation**: Review queue calculated client-side from IndexedDB
- **Deterministic**: Same input always produces same output

## Database Schema

### IndexedDB (Dexie)
```typescript
interface Deck {
  id: string;           // UUID
  userId: string;
  name: string;
  createdAt: number;
  updatedAt: number;
  syncedAt?: number;    // Last successful sync timestamp
}

interface Card {
  id: string;           // UUID
  deckId: string;
  front: string;
  back: string;
  tags: string[];
  createdAt: number;
  updatedAt: number;
  syncedAt?: number;
}

interface ReviewState {
  id: string;           // Composite: cardId-userId
  cardId: string;
  userId: string;
  intervalDays: number;
  easeFactor: number;   // Default 2.5
  dueAt: number;        // Timestamp
  reps: number;         // Total reviews
  lapses: number;       // Times forgotten
  state: 'new' | 'learning' | 'review';
  updatedAt: number;
  syncedAt?: number;
}

interface OutboxEntry {
  id: string;           // UUID
  operation: 'create' | 'update' | 'delete';
  entityType: 'deck' | 'card' | 'review_state';
  entityId: string;
  payload: any;
  createdAt: number;
  retries: number;
}

interface SyncMetadata {
  id: 'lastSync';
  lastSyncAt: number;
  userId: string;
}
```

### Supabase PostgreSQL
Same schema as IndexedDB, with:
- `created_at` and `updated_at` as timestamptz
- Foreign key constraints
- RLS policies enforcing user_id isolation

## Component Structure

```
app/
├── (auth)/
│   ├── login/
│   └── signup/
├── (main)/
│   ├── layout.tsx
│   ├── page.tsx              # Deck list
│   ├── decks/
│   │   ├── [id]/
│   │   │   ├── page.tsx      # Deck detail
│   │   │   ├── review/
│   │   │   │   └── page.tsx  # Review screen
│   │   │   ├── add/
│   │   │   │   └── page.tsx  # Add card
│   │   │   ├── edit/
│   │   │   │   └── [cardId]/page.tsx
│   │   │   ├── browse/
│   │   │   │   └── page.tsx  # Browse/search
│   │   │   └── import/
│   │   │       └── page.tsx  # CSV import
│   │   └── new/
│   │       └── page.tsx      # Create deck
│   └── api/
│       └── sync/
│           └── route.ts      # Sync endpoint
lib/
├── db/
│   └── index.ts              # Dexie database setup
├── sync/
│   ├── engine.ts             # Sync logic
│   ├── outbox.ts             # Outbox management
│   └── conflict.ts           # Conflict resolution
├── scheduler/
│   └── sm2.ts                # SM-2 algorithm
├── supabase/
│   ├── client.ts             # Supabase client
│   └── types.ts              # Generated types
components/
├── decks/
│   ├── DeckList.tsx
│   ├── DeckCard.tsx
│   └── DeckStats.tsx
├── cards/
│   ├── CardEditor.tsx
│   ├── CardHistory.tsx
│   └── CardBrowser.tsx
├── review/
│   ├── ReviewScreen.tsx
│   └── AnswerButtons.tsx
└── import/
    └── CSVImporter.tsx
hooks/
├── useDecks.ts
├── useCards.ts
├── useReview.ts
└── useSync.ts
```

