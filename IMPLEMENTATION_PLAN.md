# Step-by-Step Implementation Plan

## Phase 1: Project Setup & Foundation

### 1.1 Initialize Next.js Project
- [ ] Create Next.js 14+ app with TypeScript and App Router
- [ ] Configure Tailwind CSS
- [ ] Set up project structure (lib, components, hooks, app directories)
- [ ] Configure TypeScript paths (@/ aliases)

### 1.2 Install Dependencies
```bash
npm install @tanstack/react-query dexie @supabase/supabase-js
npm install -D @types/node
```

### 1.3 Supabase Setup
- [ ] Create Supabase project
- [ ] Get API keys and configure environment variables
- [ ] Set up Supabase client configuration
- [ ] Configure authentication

### 1.4 Database Schema (Supabase)
- [ ] Create `decks` table with RLS policies
- [ ] Create `cards` table with RLS policies
- [ ] Create `review_states` table with RLS policies
- [ ] Enable RLS on all tables
- [ ] Create indexes on frequently queried columns
- [ ] Set up foreign key constraints

## Phase 2: Local Database (IndexedDB/Dexie)

### 2.1 Dexie Database Setup
- [ ] Create database schema definition
- [ ] Define tables: decks, cards, review_states, outbox, sync_metadata
- [ ] Set up indexes for efficient queries
- [ ] Create database helper functions (get, add, update, delete)

### 2.2 Type Definitions
- [ ] Define TypeScript interfaces for all entities
- [ ] Create shared types between client and server
- [ ] Export types for use across application

## Phase 3: Sync Infrastructure

### 3.1 Outbox Implementation
- [ ] Create outbox add/remove functions
- [ ] Implement mutation queuing logic
- [ ] Add retry tracking

### 3.2 Sync Engine
- [ ] Implement sync trigger logic
- [ ] Create sync API endpoint (`/api/sync`)
- [ ] Implement client-side sync function
- [ ] Add conflict resolution logic
- [ ] Handle sync errors and retries

### 3.3 Server-Side Sync Handler
- [ ] Implement idempotent mutation processing
- [ ] Query changes since lastSyncAt
- [ ] Return updates to client
- [ ] Add authentication checks

## Phase 4: Spaced Repetition Algorithm

### 4.1 Scheduling Logic
- [ ] Implement SM-2 algorithm functions
- [ ] Create scheduler for new cards
- [ ] Create scheduler for learning cards
- [ ] Create scheduler for review cards
- [ ] Add unit tests for scheduling logic

### 4.2 Review State Management
- [ ] Create functions to update review states
- [ ] Implement due card calculation
- [ ] Create review queue generation

## Phase 5: Authentication

### 5.1 Auth Setup
- [ ] Create login page
- [ ] Create signup page
- [ ] Implement Supabase Auth hooks
- [ ] Add auth state management
- [ ] Create protected route wrapper

### 5.2 User Context
- [ ] Create auth context/provider
- [ ] Handle auth state changes
- [ ] Persist auth state locally

## Phase 6: Core UI Components

### 6.1 Layout Components
- [ ] Create main layout with navigation
- [ ] Add responsive header/navbar
- [ ] Create loading states
- [ ] Add error boundaries

### 6.2 Deck Components
- [ ] DeckList component (shows all decks with due counts)
- [ ] DeckCard component (individual deck display)
- [ ] DeckStats component (new/learning/due counts)
- [ ] CreateDeck component/form

### 6.3 Card Components
- [ ] CardEditor component (add/edit cards)
- [ ] CardHistory component (recent cards)
- [ ] CardBrowser component (search/filter)
- [ ] CardDisplay component

### 6.4 Review Components
- [ ] ReviewScreen component (main review interface)
- [ ] AnswerButtons component (Again/Hard/Good/Easy)
- [ ] CardFlip animation
- [ ] Review progress indicator

### 6.5 Import Components
- [ ] CSVImporter component
- [ ] Column mapping UI
- [ ] Import preview
- [ ] Import results display

## Phase 7: TanStack Query Integration

### 7.1 Query Hooks
- [ ] useDecks hook (fetch decks from IndexedDB)
- [ ] useCards hook (fetch cards by deck)
- [ ] useReviewState hook (fetch review states)
- [ ] useSync hook (trigger/manage sync)

### 7.2 Mutations
- [ ] useCreateDeck mutation
- [ ] useUpdateDeck mutation
- [ ] useDeleteDeck mutation
- [ ] useCreateCard mutation
- [ ] useUpdateCard mutation
- [ ] useDeleteCard mutation
- [ ] useAnswerCard mutation (updates review state)

### 7.3 Query Configuration
- [ ] Configure QueryClient
- [ ] Set up query defaults
- [ ] Configure error handling
- [ ] Set up optimistic updates

## Phase 8: Page Implementation

### 8.1 Deck List Page
- [ ] Display all user decks
- [ ] Show due counts per deck
- [ ] Add "Create Deck" button
- [ ] Link to individual deck pages

### 8.2 Deck Detail Page
- [ ] Display deck stats
- [ ] Show "Start Review" button (if cards due)
- [ ] Show "Add Card" button
- [ ] Show "Import CSV" button
- [ ] Show "Browse" button
- [ ] Display deck settings

### 8.3 Review Page
- [ ] Generate review queue
- [ ] Display one card at a time
- [ ] Show front, then reveal back
- [ ] Handle answer buttons
- [ ] Update review state on answer
- [ ] Move to next card
- [ ] Show completion screen

### 8.4 Add/Edit Card Pages
- [ ] Form for card fields (front, back, tags)
- [ ] Recent history panel
- [ ] Save to IndexedDB + outbox
- [ ] Navigate back on save

### 8.5 Browse Page
- [ ] Display all cards in deck
- [ ] Search functionality
- [ ] Filter by tags
- [ ] Edit/delete actions
- [ ] Sort options

### 8.6 Import Page
- [ ] File upload input
- [ ] CSV parsing
- [ ] Column mapping interface
- [ ] Preview imported cards
- [ ] Select target deck
- [ ] Execute import

## Phase 9: Offline Functionality

### 9.1 Offline Detection
- [ ] Monitor online/offline status
- [ ] Show offline indicator in UI
- [ ] Handle offline gracefully

### 9.2 Offline-First Logic
- [ ] Ensure all reads come from IndexedDB
- [ ] Queue all writes to outbox
- [ ] Disable sync when offline
- [ ] Enable sync when coming online

### 9.3 Data Persistence
- [ ] Verify all data survives page refresh
- [ ] Test offline card creation
- [ ] Test offline review completion
- [ ] Test offline CSV import

## Phase 10: Sync & Conflict Resolution

### 10.1 Sync Testing
- [ ] Test sync with new cards
- [ ] Test sync with updates
- [ ] Test sync with deletes
- [ ] Test sync after being offline

### 10.2 Conflict Resolution Testing
- [ ] Test simultaneous edits
- [ ] Test last-write-wins logic
- [ ] Test server as source of truth
- [ ] Verify no data loss

### 10.3 Multi-Device Testing
- [ ] Test sync across devices
- [ ] Verify data consistency
- [ ] Test conflict scenarios

## Phase 11: Manual Override / Cram Mode

### 11.1 Cram Mode Implementation
- [ ] Add "Cram Mode" toggle
- [ ] Override due date filtering
- [ ] Allow reviewing non-due cards
- [ ] Update scheduling normally

### 11.2 Learn Extra Implementation
- [ ] Add "Learn Extra" option
- [ ] Filter to new cards only
- [ ] Allow learning additional new cards
- [ ] Update scheduling normally

## Phase 12: Polish & Optimization

### 12.1 UI/UX Improvements
- [ ] Add loading states everywhere
- [ ] Add error messages
- [ ] Improve mobile responsiveness
- [ ] Add animations/transitions
- [ ] Improve typography and spacing

### 12.2 Performance
- [ ] Optimize IndexedDB queries
- [ ] Add pagination for large decks
- [ ] Lazy load components
- [ ] Optimize re-renders

### 12.3 Accessibility
- [ ] Add ARIA labels
- [ ] Keyboard navigation
- [ ] Screen reader support
- [ ] Focus management

## Phase 13: Testing & Documentation

### 13.1 Unit Tests
- [ ] Test scheduling algorithm
- [ ] Test conflict resolution
- [ ] Test sync logic
- [ ] Test utility functions

### 13.2 Integration Tests
- [ ] Test full review flow
- [ ] Test sync flow
- [ ] Test offline flow

### 13.3 Documentation
- [ ] Write README with setup instructions
- [ ] Document Supabase configuration
- [ ] Document sync strategy
- [ ] Add code comments
- [ ] Create seed data script

## Phase 14: Deployment

### 14.1 Vercel Setup
- [ ] Configure Vercel project
- [ ] Set environment variables
- [ ] Configure build settings
- [ ] Deploy to production

### 14.2 Supabase Configuration
- [ ] Verify RLS policies in production
- [ ] Test authentication in production
- [ ] Verify API endpoints

### 14.3 Final Testing
- [ ] Test in production environment
- [ ] Verify offline functionality
- [ ] Test sync across devices
- [ ] Verify no data loss

## Implementation Order Summary

1. **Setup** (Phase 1) - Foundation
2. **Local DB** (Phase 2) - Data layer
3. **Sync** (Phase 3) - Sync infrastructure
4. **Scheduling** (Phase 4) - Core algorithm
5. **Auth** (Phase 5) - User management
6. **Components** (Phase 6) - Reusable UI
7. **Queries** (Phase 7) - Data fetching
8. **Pages** (Phase 8) - User-facing screens
9. **Offline** (Phase 9) - Offline support
10. **Sync Testing** (Phase 10) - Sync validation
11. **Cram Mode** (Phase 11) - Advanced features
12. **Polish** (Phase 12) - UX improvements
13. **Testing** (Phase 13) - Quality assurance
14. **Deploy** (Phase 14) - Production

## Estimated Timeline

- Phases 1-4: Core infrastructure (2-3 days)
- Phases 5-8: UI and features (3-4 days)
- Phases 9-11: Advanced features (1-2 days)
- Phases 12-14: Polish and deploy (1-2 days)

**Total: ~7-11 days** (depending on complexity and polish level)

