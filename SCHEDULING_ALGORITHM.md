# Scheduling Algorithm (Simplified SM-2)

## Overview
This implementation uses a simplified version of the SM-2 (SuperMemo 2) algorithm, inspired by Anki's scheduling system. The algorithm calculates when cards should be reviewed next based on user performance.

## Core Concepts

### Card States
- **new**: Card has never been reviewed
- **learning**: Card is in initial learning phase (short intervals)
- **review**: Card has graduated from learning (longer intervals)

### Review State Fields
```typescript
interface ReviewState {
  intervalDays: number;    // Days until next review
  easeFactor: number;      // Difficulty multiplier (default 2.5)
  dueAt: number;           // Timestamp when card is due
  reps: number;            // Total number of successful reviews
  lapses: number;          // Number of times user answered "Again"
  state: 'new' | 'learning' | 'review';
}
```

## Algorithm Details

### Initial Values
```typescript
const DEFAULT_EASE_FACTOR = 2.5;
const LEARNING_STEPS = [1, 10];  // Minutes for learning phase
const MINIMUM_INTERVAL = 1;      // Minimum interval in days
const MAXIMUM_INTERVAL = 365;    // Maximum interval in days
```

### Answer Button Values
```typescript
enum AnswerQuality {
  AGAIN = 1,  // Forgotten / Hard to recall
  HARD = 2,   // Remembered with difficulty
  GOOD = 3,   // Remembered correctly (default)
  EASY = 4    // Very easy to recall
}
```

## Scheduling Logic

### 1. New Card → First Review
```typescript
function scheduleNewCard(quality: AnswerQuality): ReviewState {
  const now = Date.now();
  
  if (quality === AnswerQuality.AGAIN) {
    // Start learning phase with first step
    return {
      intervalDays: LEARNING_STEPS[0] / (24 * 60),  // Convert minutes to days
      easeFactor: DEFAULT_EASE_FACTOR,
      dueAt: now + (LEARNING_STEPS[0] * 60 * 1000),  // Minutes to milliseconds
      reps: 0,
      lapses: 1,
      state: 'learning',
    };
  } else {
    // Good/Easy answers graduate to learning phase
    return {
      intervalDays: LEARNING_STEPS[1] / (24 * 60),
      easeFactor: DEFAULT_EASE_FACTOR,
      dueAt: now + (LEARNING_STEPS[1] * 60 * 1000),
      reps: 1,
      lapses: 0,
      state: 'learning',
    };
  }
}
```

### 2. Learning Card → Next Review
```typescript
function scheduleLearningCard(
  current: ReviewState,
  quality: AnswerQuality
): ReviewState {
  const now = Date.now();
  
  if (quality === AnswerQuality.AGAIN) {
    // Failed: restart learning from first step
    return {
      ...current,
      intervalDays: LEARNING_STEPS[0] / (24 * 60),
      dueAt: now + (LEARNING_STEPS[0] * 60 * 1000),
      lapses: current.lapses + 1,
      state: 'learning',
    };
  } else if (quality === AnswerQuality.HARD) {
    // Hard: repeat current step
    const minutes = current.intervalDays * 24 * 60;
    return {
      ...current,
      dueAt: now + (minutes * 60 * 1000),
      reps: current.reps + 1,
      state: 'learning',
    };
  } else if (quality === AnswerQuality.GOOD) {
    // Good: move to next learning step, or graduate
    const currentStepIndex = LEARNING_STEPS.indexOf(
      current.intervalDays * 24 * 60
    );
    
    if (currentStepIndex < LEARNING_STEPS.length - 1) {
      // Move to next learning step
      const nextStep = LEARNING_STEPS[currentStepIndex + 1];
      return {
        ...current,
        intervalDays: nextStep / (24 * 60),
        dueAt: now + (nextStep * 60 * 1000),
        reps: current.reps + 1,
        state: 'learning',
      };
    } else {
      // Graduate to review phase
      return {
        ...current,
        intervalDays: 1,  // Start with 1 day
        easeFactor: DEFAULT_EASE_FACTOR,
        dueAt: now + (1 * 24 * 60 * 60 * 1000),  // 1 day
        reps: current.reps + 1,
        state: 'review',
      };
    }
  } else {  // EASY
    // Easy: graduate immediately to review with bonus
    return {
      ...current,
      intervalDays: 4,  // Start with 4 days
      easeFactor: DEFAULT_EASE_FACTOR,
      dueAt: now + (4 * 24 * 60 * 60 * 1000),
      reps: current.reps + 1,
      state: 'review',
    };
  }
}
```

### 3. Review Card → Next Review
```typescript
function scheduleReviewCard(
  current: ReviewState,
  quality: AnswerQuality
): ReviewState {
  const now = Date.now();
  
  if (quality === AnswerQuality.AGAIN) {
    // Forgotten: reset to learning phase, reduce ease factor
    const newEaseFactor = Math.max(
      1.3,
      current.easeFactor - 0.2
    );
    
    return {
      ...current,
      intervalDays: LEARNING_STEPS[0] / (24 * 60),
      easeFactor: newEaseFactor,
      dueAt: now + (LEARNING_STEPS[0] * 60 * 1000),
      lapses: current.lapses + 1,
      state: 'learning',
    };
  } else if (quality === AnswerQuality.HARD) {
    // Hard: increase interval by 1.2x, slight ease reduction
    const newEaseFactor = Math.max(
      1.3,
      current.easeFactor - 0.15
    );
    const newInterval = Math.max(
      MINIMUM_INTERVAL,
      Math.min(
        MAXIMUM_INTERVAL,
        current.intervalDays * 1.2
      )
    );
    
    return {
      ...current,
      intervalDays: newInterval,
      easeFactor: newEaseFactor,
      dueAt: now + (newInterval * 24 * 60 * 60 * 1000),
      reps: current.reps + 1,
    };
  } else if (quality === AnswerQuality.GOOD) {
    // Good: standard interval calculation
    const newInterval = Math.max(
      MINIMUM_INTERVAL,
      Math.min(
        MAXIMUM_INTERVAL,
        current.intervalDays * current.easeFactor
      )
    );
    
    return {
      ...current,
      intervalDays: newInterval,
      dueAt: now + (newInterval * 24 * 60 * 60 * 1000),
      reps: current.reps + 1,
    };
  } else {  // EASY
    // Easy: increase interval more, slight ease increase
    const newEaseFactor = Math.min(
      2.5,
      current.easeFactor + 0.15
    );
    const newInterval = Math.max(
      MINIMUM_INTERVAL,
      Math.min(
        MAXIMUM_INTERVAL,
        current.intervalDays * current.easeFactor * 1.3
      )
    );
    
    return {
      ...current,
      intervalDays: newInterval,
      easeFactor: newEaseFactor,
      dueAt: now + (newInterval * 24 * 60 * 60 * 1000),
      reps: current.reps + 1,
    };
  }
}
```

### Main Scheduling Function
```typescript
function scheduleCard(
  reviewState: ReviewState | null,
  quality: AnswerQuality
): ReviewState {
  // If no review state exists, card is new
  if (!reviewState) {
    return scheduleNewCard(quality);
  }
  
  // Route to appropriate scheduler based on state
  switch (reviewState.state) {
    case 'learning':
      return scheduleLearningCard(reviewState, quality);
    case 'review':
      return scheduleReviewCard(reviewState, quality);
    default:
      // Should not happen, but handle gracefully
      return scheduleNewCard(quality);
  }
}
```

## Example Progression

### Example 1: Successful Learning Path
```
Card created (new)
  ↓ User answers "Good"
Learning state, due in 10 minutes
  ↓ User answers "Good" (10 min later)
Review state, due in 1 day
  ↓ User answers "Good" (1 day later)
Review state, interval = 1 * 2.5 = 2.5 days
  ↓ User answers "Good" (2.5 days later)
Review state, interval = 2.5 * 2.5 = 6.25 days
  ↓ User answers "Good" (6.25 days later)
Review state, interval = 6.25 * 2.5 = 15.6 days
```

### Example 2: With Lapses
```
Review state, interval = 10 days, ease = 2.5
  ↓ User answers "Again" (forgot)
Learning state, due in 1 minute, ease = 2.3 (reduced)
  ↓ User answers "Good" (1 min later)
Learning state, due in 10 minutes
  ↓ User answers "Good" (10 min later)
Review state, due in 1 day, ease = 2.3 (still reduced)
  ↓ User answers "Good" (1 day later)
Review state, interval = 1 * 2.3 = 2.3 days (smaller due to lower ease)
```

### Example 3: Easy Answers
```
Review state, interval = 10 days, ease = 2.5
  ↓ User answers "Easy"
Review state, interval = 10 * 2.5 * 1.3 = 32.5 days, ease = 2.5 (capped)
```

## Edge Cases

### Maximum Interval Cap
- Intervals never exceed 365 days
- Prevents cards from disappearing for too long

### Minimum Ease Factor
- Ease factor never goes below 1.3
- Ensures cards don't become impossible

### Learning Steps
- Cards must pass through learning steps before graduating
- Provides spaced repetition even for new cards

### Due Date Calculation
- Always uses current time (`Date.now()`) as baseline
- Ensures consistent scheduling regardless of review timing

## Integration with Review Queue

```typescript
function isCardDue(reviewState: ReviewState | null): boolean {
  if (!reviewState) {
    return true;  // New cards are always due
  }
  
  return reviewState.dueAt <= Date.now();
}

function getDueCards(deckId: string, cards: Card[]): Card[] {
  return cards
    .filter(card => {
      const reviewState = getReviewState(card.id);
      return isCardDue(reviewState);
    })
    .sort((a, b) => {
      // Sort by dueAt (earliest first)
      const stateA = getReviewState(a.id);
      const stateB = getReviewState(b.id);
      
      if (!stateA) return -1;  // New cards first
      if (!stateB) return 1;
      
      return stateA.dueAt - stateB.dueAt;
    });
}
```

## Determinism

The algorithm is **deterministic**: given the same input (current review state + answer quality), it always produces the same output (new review state). This ensures:

1. **Consistency**: Same card, same answer = same schedule
2. **Predictability**: Users can understand how their answers affect scheduling
3. **Testability**: Algorithm can be unit tested with known inputs/outputs

## Notes

- This is a **simplified** SM-2 algorithm. Full SM-2 includes more complexity (forgetting curves, optimal intervals based on research, etc.)
- Anki uses a more sophisticated algorithm (FSRS in newer versions), but SM-2 is simpler and still effective
- The algorithm prioritizes **ease of understanding** and **predictability** over perfect optimality

