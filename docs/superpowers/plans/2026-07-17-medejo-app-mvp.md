# Medéjo App MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A playable Expo/React Native app for Medéjo's Phase 1: one device passed between players, text or voice word entry, ML-assisted auto-accept with human-vote fallback, 10s timer, theme mode, and a loss/gage screen.

**Architecture:** A pure, framework-free game engine (`gameReducer`) driven by a `useReducer` in `GameScreen`. All I/O (ML scoring, voice recognition, local SQLite logging) lives behind small interfaces with a real implementation and, where feasible, a fake used only in tests — so the reducer and its surrounding logic are testable without a device, network, or native module. Depends on `ml-service` (see `docs/superpowers/plans/2026-07-17-medejo-ml-service.md`) only through the `POST /similarity` HTTP contract — this plan can be built and its logic tested before that service is deployed anywhere, using a fake `SimilarityClient` for the app-side tests and manual local runs for integration.

**Tech Stack:** Expo (TypeScript, managed workflow), React Navigation (native-stack), Jest + `@testing-library/react-native`, `expo-sqlite`, `expo-speech-recognition`.

## Global Constraints

- 0€ récurrent : pas d'API cloud payante côté client non plus (voir `CLAUDE.md`).
- Français uniquement pour l'instant.
- React Native + Expo, une seule base de code iOS + Android.
- Le ML ne rejette jamais un mot seul — seuil haut = validation auto, tout le reste retombe sur le vote humain (`SIMILARITY_AUTO_ACCEPT_THRESHOLD` dans `config.ts`).
- Tout appel réseau vers `ml-service` doit avoir un repli gracieux (timeout -> vote humain), jamais de tour bloqué.
- 3 joueurs minimum.

---

### Task 1: Expo scaffold + Jest/RNTL config + smoke test

**Files:**
- Create: `app/` (via `create-expo-app`)
- Modify: `app/package.json`
- Create: `app/App.test.tsx`

**Interfaces:**
- Produces: a working `npm test` command in `app/`, used by every later task.

- [ ] **Step 1: Scaffold the Expo project**

Run (from the repo root `d:\medejo`):
```bash
npx create-expo-app@latest app --template blank-typescript
cd app
```

- [ ] **Step 2: Install test tooling**

Run (from `app/`):
```bash
npm install --save-dev jest jest-expo @testing-library/react-native @types/jest react-test-renderer
```

- [ ] **Step 3: Add the Jest config and test script to `package.json`**

Add to `app/package.json` (merge into the existing object — do not replace the whole file, `create-expo-app` already populated `name`, `dependencies`, etc.):
```json
{
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "preset": "jest-expo",
    "transformIgnorePatterns": [
      "node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg)"
    ]
  }
}
```

- [ ] **Step 4: Write a smoke test**

`app/App.test.tsx`:
```typescript
import { render, screen } from '@testing-library/react-native';

import App from './App';

test('renders without crashing', () => {
  render(<App />);
  expect(screen).toBeTruthy();
});
```

- [ ] **Step 5: Run the test to verify the tooling works**

Run (from `app/`): `npm test`
Expected: 1 passed. If it fails on a transform error, double-check the `transformIgnorePatterns` line was added exactly as above — this is the most common `jest-expo` setup mistake.

- [ ] **Step 6: Commit**

```bash
git add app/
git commit -m "chore(app): scaffold Expo TypeScript project with Jest/RNTL configured"
```

---

### Task 2: `config.ts` + `types.ts`

**Files:**
- Create: `app/src/config.ts`
- Create: `app/src/game/types.ts`

**Interfaces:**
- Produces: `GameState`, `GameAction`, `Phase`, `LossReason`, `TurnLogEntry` types (used by every game/UI task below) and the tunable constants `TURN_TIMER_SECONDS`, `SIMILARITY_AUTO_ACCEPT_THRESHOLD`, `VOICE_MAX_RETRIES`, `VOICE_CONFIDENCE_THRESHOLD`, `ML_SERVICE_BASE_URL`.

This task is type/constant declarations only — no behavior to unit test. It is verified by the TypeScript compiler instead of Jest.

- [ ] **Step 1: Create the config constants**

`app/src/config.ts`:
```typescript
export const TURN_TIMER_SECONDS = 10;
export const SIMILARITY_AUTO_ACCEPT_THRESHOLD = 0.75;
export const VOICE_MAX_RETRIES = 2;
export const VOICE_CONFIDENCE_THRESHOLD = 0.6;
// EXPO_PUBLIC_-prefixed env vars are inlined by Expo at build time.
export const ML_SERVICE_BASE_URL = process.env.EXPO_PUBLIC_ML_SERVICE_URL ?? 'http://localhost:8000';
```

Every value here is a starting point explicitly flagged in the spec as "à calibrer empiriquement" — expect to tune `SIMILARITY_AUTO_ACCEPT_THRESHOLD` and `VOICE_CONFIDENCE_THRESHOLD` after real playtests.

- [ ] **Step 2: Create the game types**

`app/src/game/types.ts`:
```typescript
export type Phase = 'awaiting_word' | 'awaiting_ml_score' | 'voting' | 'turn_lost';

export type LossReason = 'repeated_word' | 'invalid_input' | 'timer_expired' | 'vote_rejected';

export type TurnResolution = 'auto' | 'vote' | 'contestation';

export interface TurnLogEntry {
  wordA: string;
  wordB: string;
  score: number | null;
  resolution: TurnResolution;
  verdict: boolean;
}

export type VoteContext = 'pending_submission' | 'contest';

export interface GameState {
  players: string[];
  currentPlayerIndex: number;
  theme: string | null;
  wordHistory: string[];
  currentWord: string | null;
  pendingWord: string | null;
  pendingSubmitterIndex: number | null;
  phase: Phase;
  pendingScore: number | null;
  voteContext: VoteContext | null;
  lossReason: LossReason | null;
  losingPlayer: string | null;
  lossCounts: Record<string, number>;
  turnLog: TurnLogEntry[];
}

export type GameAction =
  | { type: 'SUBMIT_WORD'; word: string }
  | { type: 'ML_SCORE_RECEIVED'; score: number }
  | { type: 'ML_UNAVAILABLE' }
  | { type: 'CONTEST_CURRENT_WORD' }
  | { type: 'VOTE_RESOLVED'; accepted: boolean }
  | { type: 'TIMER_EXPIRED' }
  | { type: 'START_NEXT_ROUND'; word: string };
```

- [ ] **Step 3: Verify the project still type-checks**

Run (from `app/`): `npx tsc --noEmit`
Expected: no errors (these files aren't imported by anything yet, so this mostly checks the files themselves are syntactically/type valid).

- [ ] **Step 4: Commit**

```bash
git add app/src/config.ts app/src/game/types.ts
git commit -m "feat(app): add config constants and game state/action types"
```

---

### Task 3: `game/rules.ts` — input validation

**Files:**
- Create: `app/src/game/rules.ts`
- Create: `app/src/game/rules.test.ts`

**Interfaces:**
- Consumes: nothing.
- Produces: `normalizeWord`, `isPhrase`, `looksLikeFirstName`, `isRepeatedWord`, `isValidSubmission(word, history) -> { valid: boolean; reason?: 'invalid_input' | 'repeated_word' }`, used by Task 4 (`gameEngine.ts`).

- [ ] **Step 1: Write the failing tests**

`app/src/game/rules.test.ts`:
```typescript
import { isPhrase, isRepeatedWord, isValidSubmission, looksLikeFirstName, normalizeWord } from './rules';

describe('normalizeWord', () => {
  it('trims whitespace and lowercases', () => {
    expect(normalizeWord('  Voiture  ')).toBe('voiture');
  });
});

describe('isPhrase', () => {
  it('returns false for a single word', () => {
    expect(isPhrase('voiture')).toBe(false);
  });

  it('returns true for multiple words', () => {
    expect(isPhrase('petite voiture rouge')).toBe(true);
  });
});

describe('looksLikeFirstName', () => {
  it('flags a common first name, case-insensitive', () => {
    expect(looksLikeFirstName('Marie')).toBe(true);
  });

  it('does not flag a regular word', () => {
    expect(looksLikeFirstName('voiture')).toBe(false);
  });
});

describe('isRepeatedWord', () => {
  it('detects a word already in history, case-insensitive', () => {
    expect(isRepeatedWord('Roue', ['voiture', 'roue'])).toBe(true);
  });

  it('allows a new word', () => {
    expect(isRepeatedWord('pneu', ['voiture', 'roue'])).toBe(false);
  });
});

describe('isValidSubmission', () => {
  it('accepts a valid new single word', () => {
    expect(isValidSubmission('pneu', ['voiture', 'roue'])).toEqual({ valid: true });
  });

  it('rejects an empty submission', () => {
    expect(isValidSubmission('   ', [])).toEqual({ valid: false, reason: 'invalid_input' });
  });

  it('rejects a phrase', () => {
    expect(isValidSubmission('petite voiture', [])).toEqual({ valid: false, reason: 'invalid_input' });
  });

  it('rejects a first name', () => {
    expect(isValidSubmission('Julien', [])).toEqual({ valid: false, reason: 'invalid_input' });
  });

  it('rejects a repeated word', () => {
    expect(isValidSubmission('voiture', ['voiture'])).toEqual({ valid: false, reason: 'repeated_word' });
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run (from `app/`): `npm test -- rules.test.ts`
Expected: FAIL — `Cannot find module './rules'`

- [ ] **Step 3: Write the implementation**

`app/src/game/rules.ts`:
```typescript
const COMMON_FIRST_NAMES = new Set([
  'marie', 'jean', 'pierre', 'sophie', 'nicolas', 'julie', 'thomas', 'camille',
  'lucas', 'emma', 'louis', 'chloe', 'antoine', 'laura', 'maxime', 'sarah',
  'alexandre', 'manon', 'julien', 'lea',
]);

export function normalizeWord(word: string): string {
  return word.trim().toLowerCase();
}

export function isPhrase(word: string): boolean {
  return normalizeWord(word).split(/\s+/).filter(Boolean).length > 1;
}

export function looksLikeFirstName(word: string): boolean {
  return COMMON_FIRST_NAMES.has(normalizeWord(word));
}

export function isRepeatedWord(word: string, history: string[]): boolean {
  const normalized = normalizeWord(word);
  return history.some((entry) => normalizeWord(entry) === normalized);
}

export function isValidSubmission(
  word: string,
  history: string[],
): { valid: boolean; reason?: 'invalid_input' | 'repeated_word' } {
  if (word.trim().length === 0) return { valid: false, reason: 'invalid_input' };
  if (isPhrase(word)) return { valid: false, reason: 'invalid_input' };
  if (looksLikeFirstName(word)) return { valid: false, reason: 'invalid_input' };
  if (isRepeatedWord(word, history)) return { valid: false, reason: 'repeated_word' };
  return { valid: true };
}
```

`COMMON_FIRST_NAMES` is a best-effort heuristic, not a complete list — this is a known, accepted limitation (see the Phase 1 spec's non-goals).

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- rules.test.ts`
Expected: 11 passed

- [ ] **Step 5: Commit**

```bash
git add app/src/game/rules.ts app/src/game/rules.test.ts
git commit -m "feat(app): add word submission validation rules"
```

---

### Task 4: `game/gameEngine.ts` — the game state machine

**Files:**
- Create: `app/src/game/gameEngine.ts`
- Create: `app/src/game/gameEngine.test.ts`

**Interfaces:**
- Consumes: `isValidSubmission` from `rules.ts` (Task 3), `SIMILARITY_AUTO_ACCEPT_THRESHOLD` from `config.ts` (Task 2), all types from `types.ts` (Task 2).
- Produces: `createGame(players, theme, firstWord) -> GameState` and `gameReducer(state, action) -> GameState`, consumed by `GameScreen.tsx` (Task 14) via `useReducer`.

This is the core of the app — read it carefully before implementing. Key design point: after a word is auto-accepted or vote-accepted, `currentPlayerIndex` advances to the *next* player, who must respond to it. When a player loses (any reason), `currentPlayerIndex` stays on the loser — `START_NEXT_ROUND` is the loser supplying a fresh word, after which the index advances to the player who must respond to *that* word. Contesting an already-accepted word is different: the word being challenged was submitted by the *previous* player (`pendingSubmitterIndex` tracks this explicitly), not the current one — losing a contest vote must blame the original submitter, not whoever's turn it currently is.

- [ ] **Step 1: Write the failing tests**

`app/src/game/gameEngine.test.ts`:
```typescript
import { createGame, gameReducer } from './gameEngine';
import { GameState } from './types';

const PLAYERS = ['Alice', 'Bob', 'Chloe'];

function freshGame(): GameState {
  return createGame(PLAYERS, null, 'voiture');
}

describe('createGame', () => {
  it('throws with fewer than 3 players', () => {
    expect(() => createGame(['Alice', 'Bob'], null, 'voiture')).toThrow();
  });

  it('starts with the first word in history and player 0 active', () => {
    const state = freshGame();
    expect(state.wordHistory).toEqual(['voiture']);
    expect(state.currentWord).toBe('voiture');
    expect(state.currentPlayerIndex).toBe(0);
    expect(state.phase).toBe('awaiting_word');
  });
});

describe('SUBMIT_WORD', () => {
  it('moves to awaiting_ml_score for a valid word, recording the submitter', () => {
    const state = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    expect(state.phase).toBe('awaiting_ml_score');
    expect(state.pendingWord).toBe('roue');
    expect(state.pendingSubmitterIndex).toBe(0);
  });

  it('immediately loses the turn on a repeated word, blaming the current player', () => {
    const state = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'voiture' });
    expect(state.phase).toBe('turn_lost');
    expect(state.lossReason).toBe('repeated_word');
    expect(state.losingPlayer).toBe('Alice');
    expect(state.lossCounts.Alice).toBe(1);
  });

  it('immediately loses the turn on a phrase', () => {
    const state = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'petite voiture' });
    expect(state.phase).toBe('turn_lost');
    expect(state.lossReason).toBe('invalid_input');
  });

  it('is ignored outside the awaiting_word phase', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    const result = gameReducer(submitted, { type: 'SUBMIT_WORD', word: 'pneu' });
    expect(result).toEqual(submitted);
  });
});

describe('ML_SCORE_RECEIVED', () => {
  it('auto-accepts a high score, advances to the next player, and logs the turn', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    const state = gameReducer(submitted, { type: 'ML_SCORE_RECEIVED', score: 0.9 });
    expect(state.phase).toBe('awaiting_word');
    expect(state.currentWord).toBe('roue');
    expect(state.wordHistory).toEqual(['voiture', 'roue']);
    expect(state.currentPlayerIndex).toBe(1);
    expect(state.turnLog).toEqual([{ wordA: 'voiture', wordB: 'roue', score: 0.9, resolution: 'auto', verdict: true }]);
  });

  it('sends a low score to voting instead of rejecting outright', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'nuage' });
    const state = gameReducer(submitted, { type: 'ML_SCORE_RECEIVED', score: 0.2 });
    expect(state.phase).toBe('voting');
    expect(state.pendingScore).toBe(0.2);
    expect(state.voteContext).toBe('pending_submission');
  });
});

describe('ML_UNAVAILABLE', () => {
  it('falls back to voting with a null score', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    const state = gameReducer(submitted, { type: 'ML_UNAVAILABLE' });
    expect(state.phase).toBe('voting');
    expect(state.pendingScore).toBeNull();
  });
});

describe('VOTE_RESOLVED after a low-score submission', () => {
  function votingState(): GameState {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'nuage' });
    return gameReducer(submitted, { type: 'ML_SCORE_RECEIVED', score: 0.2 });
  }

  it('accepts the word and advances turn on a positive vote', () => {
    const state = gameReducer(votingState(), { type: 'VOTE_RESOLVED', accepted: true });
    expect(state.phase).toBe('awaiting_word');
    expect(state.currentWord).toBe('nuage');
    expect(state.currentPlayerIndex).toBe(1);
    expect(state.turnLog[0].resolution).toBe('vote');
  });

  it('loses the turn for the submitter on a negative vote', () => {
    const state = gameReducer(votingState(), { type: 'VOTE_RESOLVED', accepted: false });
    expect(state.phase).toBe('turn_lost');
    expect(state.lossReason).toBe('vote_rejected');
    expect(state.losingPlayer).toBe('Alice');
  });
});

describe('CONTEST_CURRENT_WORD', () => {
  it('opens a vote blaming the previous player, not the current one', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    const accepted = gameReducer(submitted, { type: 'ML_SCORE_RECEIVED', score: 0.9 });
    // currentPlayerIndex is now 1 (Bob); the contested word 'roue' was submitted by Alice (index 0).
    const state = gameReducer(accepted, { type: 'CONTEST_CURRENT_WORD' });
    expect(state.phase).toBe('voting');
    expect(state.voteContext).toBe('contest');
    expect(state.pendingWord).toBe('roue');
    expect(state.pendingSubmitterIndex).toBe(0);
  });

  it('on a rejected contest, blames the original submitter and leaves the next player untouched', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    const accepted = gameReducer(submitted, { type: 'ML_SCORE_RECEIVED', score: 0.9 });
    const contested = gameReducer(accepted, { type: 'CONTEST_CURRENT_WORD' });
    const state = gameReducer(contested, { type: 'VOTE_RESOLVED', accepted: false });
    expect(state.phase).toBe('turn_lost');
    expect(state.losingPlayer).toBe('Alice');
    expect(state.lossCounts.Alice).toBe(1);
  });

  it('on a confirmed contest, returns to play without changing word history', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    const accepted = gameReducer(submitted, { type: 'ML_SCORE_RECEIVED', score: 0.9 });
    const contested = gameReducer(accepted, { type: 'CONTEST_CURRENT_WORD' });
    const state = gameReducer(contested, { type: 'VOTE_RESOLVED', accepted: true });
    expect(state.phase).toBe('awaiting_word');
    expect(state.wordHistory).toEqual(['voiture', 'roue']);
    expect(state.currentPlayerIndex).toBe(1);
  });
});

describe('TIMER_EXPIRED', () => {
  it('loses the turn for the current player', () => {
    const state = gameReducer(freshGame(), { type: 'TIMER_EXPIRED' });
    expect(state.phase).toBe('turn_lost');
    expect(state.lossReason).toBe('timer_expired');
    expect(state.losingPlayer).toBe('Alice');
  });

  it('is ignored outside awaiting_word', () => {
    const submitted = gameReducer(freshGame(), { type: 'SUBMIT_WORD', word: 'roue' });
    const state = gameReducer(submitted, { type: 'TIMER_EXPIRED' });
    expect(state.phase).toBe('awaiting_ml_score');
  });
});

describe('START_NEXT_ROUND', () => {
  it('adds the loser\'s new word and advances turn to the player after the loser', () => {
    const lost = gameReducer(freshGame(), { type: 'TIMER_EXPIRED' }); // Alice (index 0) loses
    const state = gameReducer(lost, { type: 'START_NEXT_ROUND', word: 'plage' });
    expect(state.phase).toBe('awaiting_word');
    expect(state.wordHistory).toEqual(['voiture', 'plage']);
    expect(state.currentWord).toBe('plage');
    expect(state.currentPlayerIndex).toBe(1); // Bob must respond to Alice's new word
    expect(state.losingPlayer).toBeNull();
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- gameEngine.test.ts`
Expected: FAIL — `Cannot find module './gameEngine'`

- [ ] **Step 3: Write the implementation**

`app/src/game/gameEngine.ts`:
```typescript
import { SIMILARITY_AUTO_ACCEPT_THRESHOLD } from '../config';
import { isValidSubmission } from './rules';
import { GameAction, GameState, LossReason } from './types';

export function createGame(players: string[], theme: string | null, firstWord: string): GameState {
  if (players.length < 3) {
    throw new Error('Il faut au moins 3 joueurs.');
  }
  const trimmedFirstWord = firstWord.trim();
  return {
    players,
    currentPlayerIndex: 0,
    theme,
    wordHistory: [trimmedFirstWord],
    currentWord: trimmedFirstWord,
    pendingWord: null,
    pendingSubmitterIndex: null,
    phase: 'awaiting_word',
    pendingScore: null,
    voteContext: null,
    lossReason: null,
    losingPlayer: null,
    lossCounts: Object.fromEntries(players.map((p) => [p, 0])),
    turnLog: [],
  };
}

function previousPlayerIndex(state: GameState): number {
  return (state.currentPlayerIndex - 1 + state.players.length) % state.players.length;
}

function nextPlayerIndex(state: GameState): number {
  return (state.currentPlayerIndex + 1) % state.players.length;
}

function loseTurn(state: GameState, reason: LossReason, loserIndex: number): GameState {
  const loser = state.players[loserIndex];
  return {
    ...state,
    phase: 'turn_lost',
    lossReason: reason,
    losingPlayer: loser,
    pendingWord: null,
    pendingSubmitterIndex: null,
    pendingScore: null,
    voteContext: null,
    lossCounts: { ...state.lossCounts, [loser]: state.lossCounts[loser] + 1 },
  };
}

function acceptPendingWord(state: GameState, score: number | null, resolution: 'auto' | 'vote'): GameState {
  const word = state.pendingWord as string;
  return {
    ...state,
    phase: 'awaiting_word',
    wordHistory: [...state.wordHistory, word],
    currentWord: word,
    pendingWord: null,
    pendingSubmitterIndex: null,
    pendingScore: null,
    voteContext: null,
    currentPlayerIndex: nextPlayerIndex(state),
    turnLog: [...state.turnLog, { wordA: state.currentWord as string, wordB: word, score, resolution, verdict: true }],
  };
}

export function gameReducer(state: GameState, action: GameAction): GameState {
  switch (action.type) {
    case 'SUBMIT_WORD': {
      if (state.phase !== 'awaiting_word') return state;
      const validation = isValidSubmission(action.word, state.wordHistory);
      if (!validation.valid) {
        return loseTurn(state, validation.reason as LossReason, state.currentPlayerIndex);
      }
      return {
        ...state,
        phase: 'awaiting_ml_score',
        pendingWord: action.word.trim(),
        pendingSubmitterIndex: state.currentPlayerIndex,
      };
    }

    case 'ML_SCORE_RECEIVED': {
      if (state.phase !== 'awaiting_ml_score' || state.pendingWord === null) return state;
      if (action.score >= SIMILARITY_AUTO_ACCEPT_THRESHOLD) {
        return acceptPendingWord(state, action.score, 'auto');
      }
      return { ...state, phase: 'voting', pendingScore: action.score, voteContext: 'pending_submission' };
    }

    case 'ML_UNAVAILABLE': {
      if (state.phase !== 'awaiting_ml_score' || state.pendingWord === null) return state;
      return { ...state, phase: 'voting', pendingScore: null, voteContext: 'pending_submission' };
    }

    case 'CONTEST_CURRENT_WORD': {
      if (state.phase !== 'awaiting_word' || state.currentWord === null) return state;
      return {
        ...state,
        phase: 'voting',
        pendingWord: state.currentWord,
        pendingSubmitterIndex: previousPlayerIndex(state),
        pendingScore: null,
        voteContext: 'contest',
      };
    }

    case 'VOTE_RESOLVED': {
      if (state.phase !== 'voting' || state.pendingWord === null || state.pendingSubmitterIndex === null) {
        return state;
      }
      if (!action.accepted) {
        return loseTurn(state, 'vote_rejected', state.pendingSubmitterIndex);
      }
      if (state.voteContext === 'contest') {
        return {
          ...state,
          phase: 'awaiting_word',
          pendingWord: null,
          pendingSubmitterIndex: null,
          pendingScore: null,
          voteContext: null,
          turnLog: [
            ...state.turnLog,
            {
              wordA: state.wordHistory[state.wordHistory.length - 2] ?? '',
              wordB: state.pendingWord,
              score: null,
              resolution: 'contestation',
              verdict: true,
            },
          ],
        };
      }
      return acceptPendingWord(state, state.pendingScore, 'vote');
    }

    case 'TIMER_EXPIRED': {
      if (state.phase !== 'awaiting_word') return state;
      return loseTurn(state, 'timer_expired', state.currentPlayerIndex);
    }

    case 'START_NEXT_ROUND': {
      if (state.phase !== 'turn_lost') return state;
      return {
        ...state,
        phase: 'awaiting_word',
        wordHistory: [...state.wordHistory, action.word.trim()],
        currentWord: action.word.trim(),
        currentPlayerIndex: nextPlayerIndex(state),
        lossReason: null,
        losingPlayer: null,
      };
    }

    default:
      return state;
  }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- gameEngine.test.ts`
Expected: all passed (15 tests)

- [ ] **Step 5: Commit**

```bash
git add app/src/game/gameEngine.ts app/src/game/gameEngine.test.ts
git commit -m "feat(app): add the core game state machine (gameReducer)"
```

---

### Task 5: `storage/gameLogStore.ts` — local turn history

**Files:**
- Create: `app/src/storage/gameLogStore.ts`
- Create: `app/src/storage/gameLogStore.test.ts`
- Create: `app/src/storage/sqliteAdapter.ts`

**Interfaces:**
- Consumes: `TurnLogEntry` from `game/types.ts` (Task 2).
- Produces: `SqliteExecutor` interface, `createGameLogStore(db: SqliteExecutor) -> GameLogStore` (with `init`, `recordTurn`, `getSessionHistory`), and `openSqliteExecutor()` (the real adapter), consumed by `GameScreen.tsx` (Task 14).

`gameLogStore.ts` takes its database dependency as a plain interface instead of importing `expo-sqlite` directly, so its logic is unit-testable with an in-memory fake — no native module mocking needed. `sqliteAdapter.ts` is the thin, untested wiring to the real `expo-sqlite` module.

- [ ] **Step 1: Write the failing tests**

`app/src/storage/gameLogStore.test.ts`:
```typescript
import { createGameLogStore, SqliteExecutor } from './gameLogStore';

function createFakeExecutor(): SqliteExecutor {
  const rows: Record<string, unknown>[] = [];
  return {
    async execAsync() {},
    async runAsync(_sql: string, params: unknown[]) {
      const [wordA, wordB, score, resolution, verdict] = params as [string, string, number | null, string, number];
      rows.push({ word_a: wordA, word_b: wordB, score, resolution, verdict });
    },
    async getAllAsync<T>() {
      return rows as unknown as T[];
    },
  };
}

describe('gameLogStore', () => {
  it('starts with an empty history', async () => {
    const store = createGameLogStore(createFakeExecutor());
    await store.init();
    expect(await store.getSessionHistory()).toEqual([]);
  });

  it('records a turn and returns it in history', async () => {
    const store = createGameLogStore(createFakeExecutor());
    await store.init();
    await store.recordTurn({ wordA: 'voiture', wordB: 'roue', score: 0.82, resolution: 'auto', verdict: true });

    expect(await store.getSessionHistory()).toEqual([
      { wordA: 'voiture', wordB: 'roue', score: 0.82, resolution: 'auto', verdict: true },
    ]);
  });

  it('records multiple turns in order', async () => {
    const store = createGameLogStore(createFakeExecutor());
    await store.init();
    await store.recordTurn({ wordA: 'chat', wordB: 'chien', score: 0.7, resolution: 'auto', verdict: true });
    await store.recordTurn({ wordA: 'chien', wordB: 'os', score: null, resolution: 'vote', verdict: false });

    const history = await store.getSessionHistory();
    expect(history.map((h) => h.wordB)).toEqual(['chien', 'os']);
    expect(history[1].score).toBeNull();
    expect(history[1].verdict).toBe(false);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run (from `app/`): `npm test -- gameLogStore.test.ts`
Expected: FAIL — `Cannot find module './gameLogStore'`

- [ ] **Step 3: Write the implementation**

`app/src/storage/gameLogStore.ts`:
```typescript
import { TurnLogEntry, TurnResolution } from '../game/types';

export interface SqliteExecutor {
  execAsync(sql: string): Promise<void>;
  runAsync(sql: string, params: unknown[]): Promise<void>;
  getAllAsync<T>(sql: string): Promise<T[]>;
}

export interface GameLogStore {
  init(): Promise<void>;
  recordTurn(entry: TurnLogEntry): Promise<void>;
  getSessionHistory(): Promise<TurnLogEntry[]>;
}

interface TurnRow {
  word_a: string;
  word_b: string;
  score: number | null;
  resolution: string;
  verdict: number;
}

export function createGameLogStore(db: SqliteExecutor): GameLogStore {
  return {
    async init() {
      await db.execAsync(`
        CREATE TABLE IF NOT EXISTS turn_log (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          word_a TEXT NOT NULL,
          word_b TEXT NOT NULL,
          score REAL,
          resolution TEXT NOT NULL,
          verdict INTEGER NOT NULL
        );
      `);
    },

    async recordTurn(entry: TurnLogEntry) {
      await db.runAsync(
        'INSERT INTO turn_log (word_a, word_b, score, resolution, verdict) VALUES (?, ?, ?, ?, ?)',
        [entry.wordA, entry.wordB, entry.score, entry.resolution, entry.verdict ? 1 : 0],
      );
    },

    async getSessionHistory() {
      const rows = await db.getAllAsync<TurnRow>(
        'SELECT word_a, word_b, score, resolution, verdict FROM turn_log ORDER BY id ASC',
      );
      return rows.map((row) => ({
        wordA: row.word_a,
        wordB: row.word_b,
        score: row.score,
        resolution: row.resolution as TurnResolution,
        verdict: row.verdict === 1,
      }));
    },
  };
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- gameLogStore.test.ts`
Expected: 3 passed

- [ ] **Step 5: Install expo-sqlite and write the real adapter (untested — thin native wiring)**

Run (from `app/`): `npx expo install expo-sqlite`

`app/src/storage/sqliteAdapter.ts`:
```typescript
import * as SQLite from 'expo-sqlite';

import { SqliteExecutor } from './gameLogStore';

export async function openSqliteExecutor(dbName = 'medejo.db'): Promise<SqliteExecutor> {
  const db = await SQLite.openDatabaseAsync(dbName);
  return {
    execAsync: (sql) => db.execAsync(sql),
    runAsync: async (sql, params) => {
      await db.runAsync(sql, params as SQLite.SQLiteBindParams);
    },
    getAllAsync: (sql) => db.getAllAsync(sql),
  };
}
```

- [ ] **Step 6: Commit**

```bash
git add app/src/storage/ app/package.json app/package-lock.json
git commit -m "feat(app): add local turn history storage (SQLite-backed)"
```

---

### Task 6: `ml/similarityClient.ts` — HTTP client to ml-service

**Files:**
- Create: `app/src/ml/similarityClient.ts`
- Create: `app/src/ml/similarityClient.test.ts`

**Interfaces:**
- Consumes: `ML_SERVICE_BASE_URL` from `config.ts` (Task 2), `TurnLogEntry` from `game/types.ts` (Task 2).
- Produces: `createSimilarityClient(baseUrl?) -> SimilarityClient` with `scoreWords(wordA, wordB) -> Promise<number | null>` (`null` signals "unreachable/timeout/error" — the caller must treat that as `ML_UNAVAILABLE`) and `logTurn(entry) -> Promise<void>` (best-effort, never throws — feeds the ml-service's anonymous Phase 2 dataset), both consumed by `GameScreen.tsx` (Task 14).

- [ ] **Step 1: Write the failing tests**

`app/src/ml/similarityClient.test.ts`:
```typescript
import { createSimilarityClient } from './similarityClient';

describe('similarityClient', () => {
  afterEach(() => {
    jest.restoreAllMocks();
  });

  it('returns the score when the request succeeds', async () => {
    global.fetch = jest.fn().mockResolvedValue({
      ok: true,
      json: async () => ({ score: 0.82 }),
    }) as unknown as typeof fetch;

    const client = createSimilarityClient('http://test.local');
    const score = await client.scoreWords('voiture', 'roue');

    expect(score).toBe(0.82);
    expect(global.fetch).toHaveBeenCalledWith(
      'http://test.local/similarity',
      expect.objectContaining({
        method: 'POST',
        body: JSON.stringify({ word_a: 'voiture', word_b: 'roue' }),
      }),
    );
  });

  it('returns null when the response is not ok', async () => {
    global.fetch = jest.fn().mockResolvedValue({ ok: false, json: async () => ({}) }) as unknown as typeof fetch;
    const client = createSimilarityClient('http://test.local');
    expect(await client.scoreWords('a', 'b')).toBeNull();
  });

  it('returns null when the request throws (network error or timeout)', async () => {
    global.fetch = jest.fn().mockRejectedValue(new Error('network error')) as unknown as typeof fetch;
    const client = createSimilarityClient('http://test.local');
    expect(await client.scoreWords('a', 'b')).toBeNull();
  });

  it('posts a resolved turn to /log-turn', async () => {
    global.fetch = jest.fn().mockResolvedValue({ ok: true, json: async () => ({}) }) as unknown as typeof fetch;
    const client = createSimilarityClient('http://test.local');

    await client.logTurn({ wordA: 'voiture', wordB: 'roue', score: 0.82, resolution: 'auto', verdict: true });

    expect(global.fetch).toHaveBeenCalledWith(
      'http://test.local/log-turn',
      expect.objectContaining({
        method: 'POST',
        body: JSON.stringify({ word_a: 'voiture', word_b: 'roue', score: 0.82, resolution: 'auto', verdict: true }),
      }),
    );
  });

  it('does not throw when logging a turn fails (best-effort)', async () => {
    global.fetch = jest.fn().mockRejectedValue(new Error('network error')) as unknown as typeof fetch;
    const client = createSimilarityClient('http://test.local');

    await expect(
      client.logTurn({ wordA: 'a', wordB: 'b', score: null, resolution: 'vote', verdict: false }),
    ).resolves.toBeUndefined();
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- similarityClient.test.ts`
Expected: FAIL — `Cannot find module './similarityClient'`

- [ ] **Step 3: Write the implementation**

`app/src/ml/similarityClient.ts`:
```typescript
import { ML_SERVICE_BASE_URL } from '../config';
import { TurnLogEntry } from '../game/types';

export interface SimilarityClient {
  scoreWords(wordA: string, wordB: string): Promise<number | null>;
  logTurn(entry: TurnLogEntry): Promise<void>;
}

const REQUEST_TIMEOUT_MS = 3000;

export function createSimilarityClient(baseUrl: string = ML_SERVICE_BASE_URL): SimilarityClient {
  return {
    async scoreWords(wordA: string, wordB: string): Promise<number | null> {
      const controller = new AbortController();
      const timeout = setTimeout(() => controller.abort(), REQUEST_TIMEOUT_MS);
      try {
        const response = await fetch(`${baseUrl}/similarity`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ word_a: wordA, word_b: wordB }),
          signal: controller.signal,
        });
        if (!response.ok) return null;
        const data = (await response.json()) as { score: number };
        return data.score;
      } catch {
        return null;
      } finally {
        clearTimeout(timeout);
      }
    },

    async logTurn(entry: TurnLogEntry): Promise<void> {
      try {
        await fetch(`${baseUrl}/log-turn`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            word_a: entry.wordA,
            word_b: entry.wordB,
            score: entry.score,
            resolution: entry.resolution,
            verdict: entry.verdict,
          }),
        });
      } catch {
        // Best-effort remote logging for the Phase 2 dataset — never blocks or breaks gameplay.
      }
    },
  };
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- similarityClient.test.ts`
Expected: 5 passed

- [ ] **Step 5: Commit**

```bash
git add app/src/ml/similarityClient.ts app/src/ml/similarityClient.test.ts
git commit -m "feat(app): add HTTP client for the ml-service similarity endpoint"
```

---

### Task 7: `voice/speechRecognition.ts` — retry/fallback logic

**Files:**
- Create: `app/src/voice/speechRecognition.ts`
- Create: `app/src/voice/speechRecognition.test.ts`
- Create: `app/src/voice/expoSpeechRecognizer.ts`

**Interfaces:**
- Consumes: `VOICE_MAX_RETRIES`, `VOICE_CONFIDENCE_THRESHOLD` from `config.ts` (Task 2).
- Produces: `evaluateRecognitionAttempt(result, attempt, maxRetries, confidenceThreshold) -> VoiceOutcome` (pure, tested) and `SpeechRecognizer` interface + `createExpoSpeechRecognizer()` (real adapter, untested — verified manually on-device), consumed by `WordInput.tsx` (Task 9).

The retry/fallback decision is pure and fully testable; the actual native speech call is not (it requires a real device/simulator with microphone access). This task isolates the two so the decision logic still gets real test coverage.

- [ ] **Step 1: Write the failing tests**

`app/src/voice/speechRecognition.test.ts`:
```typescript
import { evaluateRecognitionAttempt } from './speechRecognition';

describe('evaluateRecognitionAttempt', () => {
  it('confirms when confidence meets the threshold', () => {
    const outcome = evaluateRecognitionAttempt({ transcript: 'voiture', confidence: 0.9 }, 0, 2, 0.6);
    expect(outcome).toEqual({ status: 'confirmed', transcript: 'voiture' });
  });

  it('asks for a retry when confidence is low and retries remain', () => {
    const outcome = evaluateRecognitionAttempt({ transcript: 'voitire', confidence: 0.3 }, 0, 2, 0.6);
    expect(outcome).toEqual({ status: 'needs_retry', attempt: 1 });
  });

  it('keeps retrying up to the limit', () => {
    const outcome = evaluateRecognitionAttempt({ transcript: 'voitire', confidence: 0.3 }, 1, 2, 0.6);
    expect(outcome).toEqual({ status: 'needs_retry', attempt: 2 });
  });

  it('falls back to keyboard once max retries are exhausted', () => {
    const outcome = evaluateRecognitionAttempt({ transcript: 'voitire', confidence: 0.3 }, 2, 2, 0.6);
    expect(outcome).toEqual({ status: 'fallback_to_keyboard' });
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- speechRecognition.test.ts`
Expected: FAIL — `Cannot find module './speechRecognition'`

- [ ] **Step 3: Write the implementation**

`app/src/voice/speechRecognition.ts`:
```typescript
export interface RecognitionResult {
  transcript: string;
  confidence: number;
}

export interface SpeechRecognizer {
  recognizeOnce(): Promise<RecognitionResult>;
}

export type VoiceOutcome =
  | { status: 'confirmed'; transcript: string }
  | { status: 'needs_retry'; attempt: number }
  | { status: 'fallback_to_keyboard' };

export function evaluateRecognitionAttempt(
  result: RecognitionResult,
  attempt: number,
  maxRetries: number,
  confidenceThreshold: number,
): VoiceOutcome {
  if (result.confidence >= confidenceThreshold) {
    return { status: 'confirmed', transcript: result.transcript };
  }
  if (attempt < maxRetries) {
    return { status: 'needs_retry', attempt: attempt + 1 };
  }
  return { status: 'fallback_to_keyboard' };
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- speechRecognition.test.ts`
Expected: 4 passed

- [ ] **Step 5: Install expo-speech-recognition and write the real adapter (untested — verify manually on a physical device)**

Run (from `app/`): `npx expo install expo-speech-recognition`

Before writing the adapter, check the installed package's README for its current event/result shape (`npx expo install` will report the resolved version; native module APIs like this one change between releases, so treat the shape below as a starting point to confirm, not a guarantee):

`app/src/voice/expoSpeechRecognizer.ts`:
```typescript
import { ExpoSpeechRecognitionModule } from 'expo-speech-recognition';

import { RecognitionResult, SpeechRecognizer } from './speechRecognition';

export function createExpoSpeechRecognizer(): SpeechRecognizer {
  return {
    recognizeOnce(): Promise<RecognitionResult> {
      return new Promise((resolve, reject) => {
        const resultSub = ExpoSpeechRecognitionModule.addListener('result', (event) => {
          resultSub.remove();
          errorSub.remove();
          const best = event.results[0];
          resolve({ transcript: best?.transcript ?? '', confidence: best?.confidence ?? 0 });
        });
        const errorSub = ExpoSpeechRecognitionModule.addListener('error', (event) => {
          resultSub.remove();
          errorSub.remove();
          reject(new Error(event.message));
        });
        ExpoSpeechRecognitionModule.start({ lang: 'fr-FR', interimResults: false });
      });
    },
  };
}
```

- [ ] **Step 6: Commit**

```bash
git add app/src/voice/ app/package.json app/package-lock.json
git commit -m "feat(app): add voice recognition retry/fallback logic and native adapter"
```

---

### Task 8: `components/Timer.tsx`

**Files:**
- Create: `app/src/components/Timer.tsx`
- Create: `app/src/components/Timer.test.tsx`

**Interfaces:**
- Consumes: nothing from earlier tasks (takes `seconds`/`isPaused`/`onExpire`/`resetKey` as props).
- Produces: `<Timer />`, consumed by `GameScreen.tsx` (Task 14).

- [ ] **Step 1: Write the failing tests**

`app/src/components/Timer.test.tsx`:
```tsx
import { render, screen } from '@testing-library/react-native';

import { Timer } from './Timer';

describe('Timer', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  it('renders the initial seconds', () => {
    render(<Timer seconds={10} isPaused={false} onExpire={jest.fn()} resetKey={0} />);
    expect(screen.getByTestId('timer-remaining').props.children).toBe(10);
  });

  it('counts down each second', () => {
    render(<Timer seconds={3} isPaused={false} onExpire={jest.fn()} resetKey={0} />);
    jest.advanceTimersByTime(1000);
    expect(screen.getByTestId('timer-remaining').props.children).toBe(2);
  });

  it('calls onExpire exactly once when it reaches zero', () => {
    const onExpire = jest.fn();
    render(<Timer seconds={1} isPaused={false} onExpire={onExpire} resetKey={0} />);
    jest.advanceTimersByTime(1000);
    expect(onExpire).toHaveBeenCalledTimes(1);
  });

  it('does not count down while paused', () => {
    render(<Timer seconds={5} isPaused={true} onExpire={jest.fn()} resetKey={0} />);
    jest.advanceTimersByTime(3000);
    expect(screen.getByTestId('timer-remaining').props.children).toBe(5);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run (from `app/`): `npm test -- Timer.test.tsx`
Expected: FAIL — `Cannot find module './Timer'`

- [ ] **Step 3: Write the implementation**

`app/src/components/Timer.tsx`:
```tsx
import { useEffect, useRef, useState } from 'react';
import { Text } from 'react-native';

interface TimerProps {
  seconds: number;
  isPaused: boolean;
  onExpire: () => void;
  /** Change this value to force the countdown to restart even if `seconds` is unchanged (e.g. a new turn). */
  resetKey: unknown;
}

export function Timer({ seconds, isPaused, onExpire, resetKey }: TimerProps) {
  const [remaining, setRemaining] = useState(seconds);
  const onExpireRef = useRef(onExpire);
  onExpireRef.current = onExpire;

  useEffect(() => {
    setRemaining(seconds);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [seconds, resetKey]);

  useEffect(() => {
    if (isPaused) return;
    if (remaining <= 0) {
      onExpireRef.current();
      return;
    }
    const id = setTimeout(() => setRemaining((r) => r - 1), 1000);
    return () => clearTimeout(id);
  }, [remaining, isPaused]);

  return <Text testID="timer-remaining">{remaining}</Text>;
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- Timer.test.tsx`
Expected: 4 passed

- [ ] **Step 5: Commit**

```bash
git add app/src/components/Timer.tsx app/src/components/Timer.test.tsx
git commit -m "feat(app): add countdown Timer component"
```

---

### Task 9: `components/WordInput.tsx`

**Files:**
- Create: `app/src/components/WordInput.tsx`
- Create: `app/src/components/WordInput.test.tsx`

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces: `<WordInput />`, consumed by `GameScreen.tsx` (Task 14). Deliberately does not know about voice recognition itself — `onVoicePress` is a plain callback so `GameScreen` owns the actual `speechRecognition.ts` flow.

- [ ] **Step 1: Write the failing tests**

`app/src/components/WordInput.test.tsx`:
```tsx
import { fireEvent, render, screen } from '@testing-library/react-native';

import { WordInput } from './WordInput';

describe('WordInput', () => {
  it('submits the typed word and clears the field', () => {
    const onSubmit = jest.fn();
    render(<WordInput onSubmit={onSubmit} />);

    fireEvent.changeText(screen.getByTestId('word-input'), 'voiture');
    fireEvent.press(screen.getByTestId('word-submit'));

    expect(onSubmit).toHaveBeenCalledWith('voiture');
    expect(screen.getByTestId('word-input').props.value).toBe('');
  });

  it('does not submit an empty word', () => {
    const onSubmit = jest.fn();
    render(<WordInput onSubmit={onSubmit} />);

    fireEvent.press(screen.getByTestId('word-submit'));

    expect(onSubmit).not.toHaveBeenCalled();
  });

  it('does not render the voice button when onVoicePress is not provided', () => {
    render(<WordInput onSubmit={jest.fn()} />);
    expect(screen.queryByTestId('word-voice')).toBeNull();
  });

  it('calls onVoicePress when the voice button is pressed', () => {
    const onVoicePress = jest.fn();
    render(<WordInput onSubmit={jest.fn()} onVoicePress={onVoicePress} />);

    fireEvent.press(screen.getByTestId('word-voice'));

    expect(onVoicePress).toHaveBeenCalledTimes(1);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- WordInput.test.tsx`
Expected: FAIL — `Cannot find module './WordInput'`

- [ ] **Step 3: Write the implementation**

`app/src/components/WordInput.tsx`:
```tsx
import { useState } from 'react';
import { Pressable, Text, TextInput, View } from 'react-native';

interface WordInputProps {
  onSubmit: (word: string) => void;
  onVoicePress?: () => void;
  voiceActive?: boolean;
}

export function WordInput({ onSubmit, onVoicePress, voiceActive = false }: WordInputProps) {
  const [value, setValue] = useState('');

  function handleSubmit() {
    if (value.trim().length === 0) return;
    onSubmit(value);
    setValue('');
  }

  return (
    <View>
      <TextInput
        testID="word-input"
        value={value}
        onChangeText={setValue}
        onSubmitEditing={handleSubmit}
        placeholder="Ton mot..."
      />
      <Pressable testID="word-submit" onPress={handleSubmit}>
        <Text>Valider</Text>
      </Pressable>
      {onVoicePress && (
        <Pressable testID="word-voice" onPress={onVoicePress}>
          <Text>{voiceActive ? 'Écoute...' : '🎤'}</Text>
        </Pressable>
      )}
    </View>
  );
}
```

`WordInput` is only ever rendered while `GameScreen` is in the `awaiting_word` phase (see Task 14), so a `disabled` prop would be unused dead code — the conditional render already handles that.

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- WordInput.test.tsx`
Expected: 4 passed

- [ ] **Step 5: Commit**

```bash
git add app/src/components/WordInput.tsx app/src/components/WordInput.test.tsx
git commit -m "feat(app): add WordInput component (text + optional voice trigger)"
```

---

### Task 10: `components/VotePanel.tsx`

**Files:**
- Create: `app/src/components/VotePanel.tsx`
- Create: `app/src/components/VotePanel.test.tsx`

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces: `<VotePanel />`, consumed by `GameScreen.tsx` (Task 14) when `state.phase === 'voting'`.

Tie-break rule (not specified in the original game rules, made explicit here): if votes split exactly evenly, the word is rejected — an unresolved group disagreement means the link isn't obvious enough, consistent with the game's own "tant que les membres du groupe comprennent" standard.

- [ ] **Step 1: Write the failing tests**

`app/src/components/VotePanel.test.tsx`:
```tsx
import { fireEvent, render, screen } from '@testing-library/react-native';

import { VotePanel } from './VotePanel';

describe('VotePanel', () => {
  it('walks through each player in order', () => {
    render(
      <VotePanel players={['Alice', 'Bob', 'Chloe']} wordA="voiture" wordB="nuage" score={0.2} onResolved={jest.fn()} />,
    );
    expect(screen.getByText(/Alice/)).toBeTruthy();
    fireEvent.press(screen.getByTestId('vote-yes'));
    expect(screen.getByText(/Bob/)).toBeTruthy();
  });

  it('resolves accepted when a strict majority votes yes', () => {
    const onResolved = jest.fn();
    render(
      <VotePanel players={['Alice', 'Bob', 'Chloe']} wordA="voiture" wordB="nuage" score={0.2} onResolved={onResolved} />,
    );
    fireEvent.press(screen.getByTestId('vote-yes'));
    fireEvent.press(screen.getByTestId('vote-yes'));
    fireEvent.press(screen.getByTestId('vote-no'));
    expect(onResolved).toHaveBeenCalledWith(true);
  });

  it('resolves rejected on a tie', () => {
    const onResolved = jest.fn();
    render(
      <VotePanel
        players={['Alice', 'Bob', 'Chloe', 'Dan']}
        wordA="voiture"
        wordB="nuage"
        score={null}
        onResolved={onResolved}
      />,
    );
    fireEvent.press(screen.getByTestId('vote-yes'));
    fireEvent.press(screen.getByTestId('vote-yes'));
    fireEvent.press(screen.getByTestId('vote-no'));
    fireEvent.press(screen.getByTestId('vote-no'));
    expect(onResolved).toHaveBeenCalledWith(false);
  });

  it('does not render the score line when score is null', () => {
    render(
      <VotePanel players={['Alice', 'Bob', 'Chloe']} wordA="voiture" wordB="nuage" score={null} onResolved={jest.fn()} />,
    );
    expect(screen.queryByText(/Score ML/)).toBeNull();
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- VotePanel.test.tsx`
Expected: FAIL — `Cannot find module './VotePanel'`

- [ ] **Step 3: Write the implementation**

`app/src/components/VotePanel.tsx`:
```tsx
import { useState } from 'react';
import { Pressable, Text, View } from 'react-native';

interface VotePanelProps {
  players: string[];
  wordA: string;
  wordB: string;
  score: number | null;
  onResolved: (accepted: boolean) => void;
}

export function VotePanel({ players, wordA, wordB, score, onResolved }: VotePanelProps) {
  const [votes, setVotes] = useState<boolean[]>([]);

  function castVote(vote: boolean) {
    const next = [...votes, vote];
    setVotes(next);
    if (next.length === players.length) {
      const yesCount = next.filter(Boolean).length;
      onResolved(yesCount > players.length / 2);
    }
  }

  if (votes.length >= players.length) return null;

  const currentVoter = players[votes.length];

  return (
    <View>
      <Text>
        {wordA} → {wordB} ?
      </Text>
      {score !== null && <Text>Score ML : {Math.round(score * 100)}%</Text>}
      <Text>Au tour de {currentVoter} de voter</Text>
      <Pressable testID="vote-yes" onPress={() => castVote(true)}>
        <Text>Oui</Text>
      </Pressable>
      <Pressable testID="vote-no" onPress={() => castVote(false)}>
        <Text>Non</Text>
      </Pressable>
    </View>
  );
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- VotePanel.test.tsx`
Expected: 4 passed

- [ ] **Step 5: Commit**

```bash
git add app/src/components/VotePanel.tsx app/src/components/VotePanel.test.tsx
git commit -m "feat(app): add collective VotePanel component"
```

---

### Task 11: `components/ResultPanel.tsx`

**Files:**
- Create: `app/src/components/ResultPanel.tsx`
- Create: `app/src/components/ResultPanel.test.tsx`

**Interfaces:**
- Consumes: `LossReason` from `game/types.ts` (Task 2).
- Produces: `<ResultPanel />`, consumed by `GameScreen.tsx` (Task 14) when `state.phase === 'turn_lost'`.

- [ ] **Step 1: Write the failing tests**

`app/src/components/ResultPanel.test.tsx`:
```tsx
import { fireEvent, render, screen } from '@testing-library/react-native';

import { ResultPanel } from './ResultPanel';

describe('ResultPanel', () => {
  it('shows the losing player', () => {
    render(<ResultPanel losingPlayer="Alice" lossReason="timer_expired" onNextRound={jest.fn()} />);
    expect(screen.getByText(/Alice/)).toBeTruthy();
  });

  it('starts the next round with the typed word', () => {
    const onNextRound = jest.fn();
    render(<ResultPanel losingPlayer="Alice" lossReason="timer_expired" onNextRound={onNextRound} />);

    fireEvent.changeText(screen.getByTestId('result-word-input'), 'plage');
    fireEvent.press(screen.getByTestId('result-start'));

    expect(onNextRound).toHaveBeenCalledWith('plage');
  });

  it('does not start a round with an empty word', () => {
    const onNextRound = jest.fn();
    render(<ResultPanel losingPlayer="Alice" lossReason="timer_expired" onNextRound={onNextRound} />);

    fireEvent.press(screen.getByTestId('result-start'));

    expect(onNextRound).not.toHaveBeenCalled();
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- ResultPanel.test.tsx`
Expected: FAIL — `Cannot find module './ResultPanel'`

- [ ] **Step 3: Write the implementation**

`app/src/components/ResultPanel.tsx`:
```tsx
import { useState } from 'react';
import { Pressable, Text, TextInput, View } from 'react-native';

import { LossReason } from '../game/types';

const REASON_LABELS: Record<LossReason, string> = {
  repeated_word: 'a répété un mot déjà dit',
  invalid_input: 'a donné un mot invalide (phrase ou prénom)',
  timer_expired: "n'a pas trouvé de mot à temps",
  vote_rejected: 'a proposé un mot jugé sans rapport par le groupe',
};

interface ResultPanelProps {
  losingPlayer: string;
  lossReason: LossReason;
  onNextRound: (word: string) => void;
}

export function ResultPanel({ losingPlayer, lossReason, onNextRound }: ResultPanelProps) {
  const [word, setWord] = useState('');

  function handleStart() {
    if (word.trim().length === 0) return;
    onNextRound(word);
    setWord('');
  }

  return (
    <View>
      <Text testID="result-message">
        {losingPlayer} {REASON_LABELS[lossReason]}. Gage !
      </Text>
      <Text>{losingPlayer}, donne un nouveau mot pour relancer :</Text>
      <TextInput testID="result-word-input" value={word} onChangeText={setWord} placeholder="Nouveau mot..." />
      <Pressable testID="result-start" onPress={handleStart}>
        <Text>Relancer</Text>
      </Pressable>
    </View>
  );
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- ResultPanel.test.tsx`
Expected: 3 passed

- [ ] **Step 5: Commit**

```bash
git add app/src/components/ResultPanel.tsx app/src/components/ResultPanel.test.tsx
git commit -m "feat(app): add ResultPanel component (loss message + relaunch word)"
```

---

### Task 12: Navigation types + `screens/SetupScreen.tsx`

**Files:**
- Create: `app/src/navigation/types.ts`
- Create: `app/src/screens/SetupScreen.tsx`
- Create: `app/src/screens/SetupScreen.test.tsx`

**Interfaces:**
- Produces: `RootStackParamList` (used by every screen and by `App.tsx`, Task 15), and `<SetupScreen />` (the navigator's initial route).

- [ ] **Step 1: Install React Navigation**

Run (from `app/`):
```bash
npm install @react-navigation/native @react-navigation/native-stack
npx expo install react-native-screens react-native-safe-area-context
```

- [ ] **Step 2: Create the navigation param types**

`app/src/navigation/types.ts`:
```typescript
export type RootStackParamList = {
  Setup: undefined;
  PlayerEntry: { theme: string | null };
  Game: { players: string[]; theme: string | null; firstWord: string };
};
```

- [ ] **Step 3: Write the failing tests**

`app/src/screens/SetupScreen.test.tsx`:
```tsx
import { fireEvent, render, screen } from '@testing-library/react-native';

import { SetupScreen } from './SetupScreen';

function renderSetupScreen() {
  const navigate = jest.fn();
  const navigation = { navigate } as any;
  const route = { key: 'setup', name: 'Setup' } as any;
  render(<SetupScreen navigation={navigation} route={route} />);
  return { navigate };
}

describe('SetupScreen', () => {
  it('navigates to PlayerEntry with theme=null when left empty', () => {
    const { navigate } = renderSetupScreen();
    fireEvent.press(screen.getByTestId('setup-next'));
    expect(navigate).toHaveBeenCalledWith('PlayerEntry', { theme: null });
  });

  it('navigates to PlayerEntry with the trimmed theme when provided', () => {
    const { navigate } = renderSetupScreen();
    fireEvent.changeText(screen.getByTestId('setup-theme-input'), '  marques de voitures  ');
    fireEvent.press(screen.getByTestId('setup-next'));
    expect(navigate).toHaveBeenCalledWith('PlayerEntry', { theme: 'marques de voitures' });
  });
});
```

- [ ] **Step 4: Run tests to verify they fail**

Run (from `app/`): `npm test -- SetupScreen.test.tsx`
Expected: FAIL — `Cannot find module './SetupScreen'`

- [ ] **Step 5: Write the implementation**

`app/src/screens/SetupScreen.tsx`:
```tsx
import { useState } from 'react';
import { Pressable, Text, TextInput, View } from 'react-native';
import type { NativeStackScreenProps } from '@react-navigation/native-stack';

import { RootStackParamList } from '../navigation/types';

type Props = NativeStackScreenProps<RootStackParamList, 'Setup'>;

export function SetupScreen({ navigation }: Props) {
  const [theme, setTheme] = useState('');

  function handleNext() {
    navigation.navigate('PlayerEntry', { theme: theme.trim().length > 0 ? theme.trim() : null });
  }

  return (
    <View>
      <Text>Thème (optionnel)</Text>
      <TextInput
        testID="setup-theme-input"
        value={theme}
        onChangeText={setTheme}
        placeholder="ex: marques de voitures"
      />
      <Pressable testID="setup-next" onPress={handleNext}>
        <Text>Suivant</Text>
      </Pressable>
    </View>
  );
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `npm test -- SetupScreen.test.tsx`
Expected: 2 passed

- [ ] **Step 7: Commit**

```bash
git add app/src/navigation/types.ts app/src/screens/SetupScreen.tsx app/src/screens/SetupScreen.test.tsx app/package.json app/package-lock.json
git commit -m "feat(app): add navigation types and SetupScreen"
```

---

### Task 13: `screens/PlayerEntryScreen.tsx`

**Files:**
- Create: `app/src/screens/PlayerEntryScreen.tsx`
- Create: `app/src/screens/PlayerEntryScreen.test.tsx`

**Interfaces:**
- Consumes: `RootStackParamList` from `navigation/types.ts` (Task 12).
- Produces: `<PlayerEntryScreen />`, consumed by `App.tsx` (Task 15).

- [ ] **Step 1: Write the failing tests**

`app/src/screens/PlayerEntryScreen.test.tsx`:
```tsx
import { fireEvent, render, screen } from '@testing-library/react-native';

import { PlayerEntryScreen } from './PlayerEntryScreen';

function renderScreen(theme: string | null = null) {
  const navigate = jest.fn();
  const navigation = { navigate } as any;
  const route = { params: { theme } } as any;
  render(<PlayerEntryScreen navigation={navigation} route={route} />);
  return { navigate };
}

function addPlayer(name: string) {
  fireEvent.changeText(screen.getByTestId('player-name-input'), name);
  fireEvent.press(screen.getByTestId('player-add'));
}

describe('PlayerEntryScreen', () => {
  it('does not start with fewer than 3 players', () => {
    const { navigate } = renderScreen();
    addPlayer('Alice');
    addPlayer('Bob');
    fireEvent.changeText(screen.getByTestId('first-word-input'), 'voiture');
    fireEvent.press(screen.getByTestId('player-entry-start'));
    expect(navigate).not.toHaveBeenCalled();
  });

  it('starts the game once 3+ players and a first word are set', () => {
    const { navigate } = renderScreen('marques de voitures');
    addPlayer('Alice');
    addPlayer('Bob');
    addPlayer('Chloe');
    fireEvent.changeText(screen.getByTestId('first-word-input'), 'voiture');
    fireEvent.press(screen.getByTestId('player-entry-start'));

    expect(navigate).toHaveBeenCalledWith('Game', {
      players: ['Alice', 'Bob', 'Chloe'],
      theme: 'marques de voitures',
      firstWord: 'voiture',
    });
  });

  it('ignores an empty player name', () => {
    renderScreen();
    fireEvent.press(screen.getByTestId('player-add'));
    expect(screen.queryByText(/^1\./)).toBeNull();
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run (from `app/`): `npm test -- PlayerEntryScreen.test.tsx`
Expected: FAIL — `Cannot find module './PlayerEntryScreen'`

- [ ] **Step 3: Write the implementation**

`app/src/screens/PlayerEntryScreen.tsx`:
```tsx
import { useState } from 'react';
import { FlatList, Pressable, Text, TextInput, View } from 'react-native';
import type { NativeStackScreenProps } from '@react-navigation/native-stack';

import { RootStackParamList } from '../navigation/types';

type Props = NativeStackScreenProps<RootStackParamList, 'PlayerEntry'>;

const MIN_PLAYERS = 3;

export function PlayerEntryScreen({ navigation, route }: Props) {
  const { theme } = route.params;
  const [players, setPlayers] = useState<string[]>([]);
  const [nameInput, setNameInput] = useState('');
  const [firstWord, setFirstWord] = useState('');

  function addPlayer() {
    const name = nameInput.trim();
    if (name.length === 0) return;
    setPlayers([...players, name]);
    setNameInput('');
  }

  function handleStart() {
    if (players.length < MIN_PLAYERS || firstWord.trim().length === 0) return;
    navigation.navigate('Game', { players, theme, firstWord: firstWord.trim() });
  }

  const canStart = players.length >= MIN_PLAYERS && firstWord.trim().length > 0;

  return (
    <View>
      <Text>
        Joueurs (dans l'ordre de passage, {MIN_PLAYERS} minimum)
      </Text>
      <FlatList
        data={players}
        keyExtractor={(item, index) => `${item}-${index}`}
        renderItem={({ item, index }) => (
          <Text>
            {index + 1}. {item}
          </Text>
        )}
      />
      <TextInput testID="player-name-input" value={nameInput} onChangeText={setNameInput} placeholder="Prénom" />
      <Pressable testID="player-add" onPress={addPlayer}>
        <Text>Ajouter</Text>
      </Pressable>
      <TextInput testID="first-word-input" value={firstWord} onChangeText={setFirstWord} placeholder="Premier mot" />
      <Pressable testID="player-entry-start" onPress={handleStart} disabled={!canStart}>
        <Text>Commencer</Text>
      </Pressable>
    </View>
  );
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- PlayerEntryScreen.test.tsx`
Expected: 3 passed

- [ ] **Step 5: Commit**

```bash
git add app/src/screens/PlayerEntryScreen.tsx app/src/screens/PlayerEntryScreen.test.tsx
git commit -m "feat(app): add PlayerEntryScreen"
```

---

### Task 14: `screens/GameScreen.tsx` — wiring everything together

**Files:**
- Create: `app/src/screens/GameScreen.tsx`
- Create: `app/src/screens/GameScreen.test.tsx`

**Interfaces:**
- Consumes: `gameReducer`/`createGame` (Task 4), `Timer` (Task 8), `WordInput` (Task 9), `VotePanel` (Task 10), `ResultPanel` (Task 11), `SimilarityClient`/`createSimilarityClient` (Task 6), `GameLogStore`/`createGameLogStore` + `openSqliteExecutor` (Task 5), `SpeechRecognizer`/`evaluateRecognitionAttempt` (Task 7), `RootStackParamList` (Task 12).
- Produces: `<GameScreen />`, consumed by `App.tsx` (Task 15). Accepts `similarityClient`, `gameLogStore`, and `speechRecognizer` as optional props — when omitted it wires the real adapters itself, when provided (as in tests) it uses the given fakes instead. This is the same injection pattern as `gameLogStore.ts`, applied one level up.

Local turn logging is intentionally best-effort: if the SQLite store fails to open (including inside the Jest/JSDOM test environment, which has no real SQLite), the game must keep working — logging is a Phase 2 bootstrap concern, never a gameplay blocker.

- [ ] **Step 1: Write the failing tests**

`app/src/screens/GameScreen.test.tsx`:
```tsx
import { fireEvent, render, screen, waitFor } from '@testing-library/react-native';

import { GameScreen } from './GameScreen';

const players = ['Alice', 'Bob', 'Chloe'];

function renderGameScreen(scoreWords: jest.Mock, logTurn: jest.Mock = jest.fn()) {
  const route = { params: { players, theme: null, firstWord: 'voiture' } } as any;
  const navigation = {} as any;
  render(<GameScreen route={route} navigation={navigation} similarityClient={{ scoreWords, logTurn }} />);
  return { logTurn };
}

describe('GameScreen', () => {
  it('shows the first player and starting word', () => {
    renderGameScreen(jest.fn());
    expect(screen.getByTestId('game-current-player').props.children).toBe('Alice');
    expect(screen.getByTestId('game-current-word').props.children).toBe('voiture');
  });

  it('auto-accepts a high-scoring word and advances to the next player', async () => {
    const scoreWords = jest.fn().mockResolvedValue(0.9);
    const { logTurn } = renderGameScreen(scoreWords);

    fireEvent.changeText(screen.getByTestId('word-input'), 'roue');
    fireEvent.press(screen.getByTestId('word-submit'));

    await waitFor(() => {
      expect(screen.getByTestId('game-current-player').props.children).toBe('Bob');
    });
    expect(screen.getByTestId('game-current-word').props.children).toBe('roue');
    expect(scoreWords).toHaveBeenCalledWith('voiture', 'roue');
    expect(logTurn).toHaveBeenCalledWith({ wordA: 'voiture', wordB: 'roue', score: 0.9, resolution: 'auto', verdict: true });
  });

  it('opens a vote when the score is low', async () => {
    const scoreWords = jest.fn().mockResolvedValue(0.2);
    renderGameScreen(scoreWords);

    fireEvent.changeText(screen.getByTestId('word-input'), 'nuage');
    fireEvent.press(screen.getByTestId('word-submit'));

    expect(await screen.findByTestId('vote-yes')).toBeTruthy();
  });

  it('shows the ResultPanel immediately after a repeated word (no ML call needed)', async () => {
    renderGameScreen(jest.fn());

    fireEvent.changeText(screen.getByTestId('word-input'), 'voiture');
    fireEvent.press(screen.getByTestId('word-submit'));

    expect(await screen.findByTestId('result-message')).toBeTruthy();
  });

  it('starting the next round after a loss returns to awaiting_word', async () => {
    renderGameScreen(jest.fn());
    fireEvent.changeText(screen.getByTestId('word-input'), 'voiture'); // repeated -> immediate loss
    fireEvent.press(screen.getByTestId('word-submit'));
    await screen.findByTestId('result-message');

    fireEvent.changeText(screen.getByTestId('result-word-input'), 'plage');
    fireEvent.press(screen.getByTestId('result-start'));

    await waitFor(() => {
      expect(screen.getByTestId('game-current-word').props.children).toBe('plage');
    });
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run (from `app/`): `npm test -- GameScreen.test.tsx`
Expected: FAIL — `Cannot find module './GameScreen'`

- [ ] **Step 3: Write the implementation**

`app/src/screens/GameScreen.tsx`:
```tsx
import { useEffect, useReducer, useState } from 'react';
import { Text, View } from 'react-native';
import type { NativeStackScreenProps } from '@react-navigation/native-stack';

import { ResultPanel } from '../components/ResultPanel';
import { Timer } from '../components/Timer';
import { VotePanel } from '../components/VotePanel';
import { WordInput } from '../components/WordInput';
import { TURN_TIMER_SECONDS, VOICE_CONFIDENCE_THRESHOLD, VOICE_MAX_RETRIES } from '../config';
import { createGame, gameReducer } from '../game/gameEngine';
import { createSimilarityClient, SimilarityClient } from '../ml/similarityClient';
import { RootStackParamList } from '../navigation/types';
import { createGameLogStore, GameLogStore } from '../storage/gameLogStore';
import { openSqliteExecutor } from '../storage/sqliteAdapter';
import { evaluateRecognitionAttempt, SpeechRecognizer } from '../voice/speechRecognition';

type Props = NativeStackScreenProps<RootStackParamList, 'Game'> & {
  similarityClient?: SimilarityClient;
  gameLogStore?: GameLogStore;
  speechRecognizer?: SpeechRecognizer;
};

export function GameScreen({ route, similarityClient, gameLogStore, speechRecognizer }: Props) {
  const { players, theme, firstWord } = route.params;
  const [state, dispatch] = useReducer(gameReducer, undefined, () => createGame(players, theme, firstWord));
  const [voiceAttempt, setVoiceAttempt] = useState(0);
  const [voiceActive, setVoiceActive] = useState(false);
  const [autoLogStore, setAutoLogStore] = useState<GameLogStore | null>(null);

  const client = similarityClient ?? createSimilarityClient();
  const logStore = gameLogStore ?? autoLogStore;

  useEffect(() => {
    if (gameLogStore) return; // caller supplied one (tests) — don't also open a real one.
    let cancelled = false;
    openSqliteExecutor()
      .then((executor) => {
        if (cancelled) return null;
        const store = createGameLogStore(executor);
        return store.init().then(() => store);
      })
      .then((store) => {
        if (!cancelled && store) setAutoLogStore(store);
      })
      .catch(() => {
        // Local logging is a Phase 2 bootstrap concern, never a gameplay blocker
        // (also keeps this effect safe to run under Jest, which has no real SQLite).
      });
    return () => {
      cancelled = true;
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  useEffect(() => {
    if (state.phase !== 'awaiting_ml_score' || state.pendingWord === null || state.currentWord === null) return;
    let cancelled = false;
    client.scoreWords(state.currentWord, state.pendingWord).then((score) => {
      if (cancelled) return;
      if (score === null) {
        dispatch({ type: 'ML_UNAVAILABLE' });
      } else {
        dispatch({ type: 'ML_SCORE_RECEIVED', score });
      }
    });
    return () => {
      cancelled = true;
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [state.phase, state.pendingWord]);

  useEffect(() => {
    const lastEntry = state.turnLog[state.turnLog.length - 1];
    if (!lastEntry) return;
    if (logStore) logStore.recordTurn(lastEntry);
    client.logTurn(lastEntry);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [state.turnLog.length, logStore]);

  async function handleVoicePress() {
    if (!speechRecognizer) return;
    setVoiceActive(true);
    try {
      const result = await speechRecognizer.recognizeOnce();
      const outcome = evaluateRecognitionAttempt(result, voiceAttempt, VOICE_MAX_RETRIES, VOICE_CONFIDENCE_THRESHOLD);
      if (outcome.status === 'confirmed') {
        setVoiceAttempt(0);
        dispatch({ type: 'SUBMIT_WORD', word: outcome.transcript });
      } else if (outcome.status === 'needs_retry') {
        setVoiceAttempt(outcome.attempt);
      } else {
        setVoiceAttempt(0);
      }
    } finally {
      setVoiceActive(false);
    }
  }

  return (
    <View>
      <Text testID="game-current-player">{state.players[state.currentPlayerIndex]}</Text>
      <Text testID="game-current-word">{state.currentWord}</Text>

      {state.phase === 'awaiting_word' && (
        <>
          <Timer
            seconds={TURN_TIMER_SECONDS}
            isPaused={false}
            onExpire={() => dispatch({ type: 'TIMER_EXPIRED' })}
            resetKey={state.wordHistory.length}
          />
          <WordInput
            onSubmit={(word) => dispatch({ type: 'SUBMIT_WORD', word })}
            onVoicePress={speechRecognizer ? handleVoicePress : undefined}
            voiceActive={voiceActive}
          />
        </>
      )}

      {state.phase === 'awaiting_ml_score' && <Text testID="game-status">Vérification...</Text>}

      {state.phase === 'voting' && state.pendingWord !== null && (
        <VotePanel
          players={state.players}
          wordA={state.currentWord ?? ''}
          wordB={state.pendingWord}
          score={state.pendingScore}
          onResolved={(accepted) => dispatch({ type: 'VOTE_RESOLVED', accepted })}
        />
      )}

      {state.phase === 'turn_lost' && state.losingPlayer !== null && state.lossReason !== null && (
        <ResultPanel
          losingPlayer={state.losingPlayer}
          lossReason={state.lossReason}
          onNextRound={(word) => dispatch({ type: 'START_NEXT_ROUND', word })}
        />
      )}
    </View>
  );
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- GameScreen.test.tsx`
Expected: 5 passed

- [ ] **Step 5: Run the full app test suite**

Run: `npm test`
Expected: all suites passed (this confirms Tasks 1-14 are all still consistent together).

- [ ] **Step 6: Commit**

```bash
git add app/src/screens/GameScreen.tsx app/src/screens/GameScreen.test.tsx
git commit -m "feat(app): add GameScreen wiring engine, ML client, voice, and logging"
```

---

### Task 15: `App.tsx` — navigator wiring

**Files:**
- Modify: `app/App.tsx`
- Modify: `app/App.test.tsx`

**Interfaces:**
- Consumes: `SetupScreen` (Task 12), `PlayerEntryScreen` (Task 13), `GameScreen` (Task 14), `RootStackParamList` (Task 12).
- Produces: the app's root component — nothing further consumes this.

- [ ] **Step 1: Update the smoke test to match the real root component**

`app/App.test.tsx` (replaces the Task 1 placeholder):
```tsx
import { render, screen } from '@testing-library/react-native';

import App from './App';

test('renders the Setup screen first', () => {
  render(<App />);
  expect(screen.getByTestId('setup-next')).toBeTruthy();
});
```

- [ ] **Step 2: Run the test to verify it fails**

Run (from `app/`): `npm test -- App.test.tsx`
Expected: FAIL (the current `App.tsx` from `create-expo-app` doesn't render a `setup-next` test ID).

- [ ] **Step 3: Write the navigator**

`app/App.tsx`:
```tsx
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

import { RootStackParamList } from './src/navigation/types';
import { GameScreen } from './src/screens/GameScreen';
import { PlayerEntryScreen } from './src/screens/PlayerEntryScreen';
import { SetupScreen } from './src/screens/SetupScreen';

const Stack = createNativeStackNavigator<RootStackParamList>();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Setup">
        <Stack.Screen name="Setup" component={SetupScreen} options={{ title: 'Medéjo' }} />
        <Stack.Screen name="PlayerEntry" component={PlayerEntryScreen} options={{ title: 'Joueurs' }} />
        <Stack.Screen name="Game" component={GameScreen} options={{ title: 'Partie en cours', headerBackVisible: false }} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

`GameScreen` is registered directly (no inline wrapper needed) because it already defaults `similarityClient`/`speechRecognizer`/`gameLogStore` internally when the navigator doesn't pass them — exactly the injection pattern built in Task 14.

- [ ] **Step 4: Run the test to verify it passes**

Run: `npm test -- App.test.tsx`
Expected: 1 passed

- [ ] **Step 5: Run the full suite one more time**

Run: `npm test`
Expected: all suites passed.

- [ ] **Step 6: Commit**

```bash
git add app/App.tsx app/App.test.tsx
git commit -m "feat(app): wire up navigation (Setup -> PlayerEntry -> Game)"
```

---

### Task 16: Manual playtest checklist

**Files:**
- Create: `app/PLAYTEST_CHECKLIST.md`

**Interfaces:** none — this is documentation, not code.

Per the Phase 1 spec's own testing section, "fun/fluide" is validated by real playtests, not automated tests. This checklist turns the original game rules (see `prompt.md` and the roadmap) into a concrete pass/fail script to run with friends before considering Phase 1 done.

- [ ] **Step 1: Write the checklist**

`app/PLAYTEST_CHECKLIST.md`:
```markdown
# Medéjo — checklist de playtest (Phase 1)

À faire avec au moins 3 amis, `ml-service` lancé en local (`uvicorn app:app --reload`) et
`EXPO_PUBLIC_ML_SERVICE_URL` pointé dessus (IP locale, pas `localhost`, si testé sur un vrai
téléphone).

## Golden path

- [ ] Créer une partie sans thème, 3+ joueurs, premier mot valide -> la partie démarre.
- [ ] Un mot clairement lié (ex. "voiture" -> "roue") est validé automatiquement, sans vote.
- [ ] Un mot au rapport ambigu déclenche un vote, tous les joueurs peuvent voter oui/non.
- [ ] Un vote majoritaire "oui" fait avancer la partie normalement.
- [ ] Un vote majoritaire "non" fait perdre le joueur qui a proposé le mot (pas un autre).
- [ ] Contester un mot déjà validé fait perdre le *bon* joueur (celui qui l'a proposé) en cas de rejet.
- [ ] Le chrono de 10s expire sans mot -> le joueur courant perd son tour.
- [ ] Après une perte, le message affiche le bon joueur perdant.
- [ ] Le perdant relance avec un nouveau mot -> le joueur suivant doit y répondre.
- [ ] Répéter un mot déjà dit dans la partie fait perdre immédiatement, sans vote ni appel réseau.
- [ ] Écrire une phrase (plusieurs mots) est refusé, sans consommer tout le chrono.
- [ ] Le mode vocal (bouton micro) reconnaît un mot dit clairement.
- [ ] Une reconnaissance vocale peu fiable redemande, puis bascule sur le clavier après 2 essais.
- [ ] Couper `ml-service` en cours de partie -> le jeu ne se bloque pas, bascule sur le vote.

## Thème

- [ ] Choisir un thème (ex. "marques de voitures") au setup.
- [ ] Le mot de départ et les mots suivants restent dans l'esprit du thème (jugement humain via vote si besoin).

## Ressenti

- [ ] La partie reste fluide, sans temps mort perceptible entre deux joueurs sur les cas évidents.
- [ ] Noter tout mot que le score ML a mal jugé (accepté à tort ou envoyé en vote à tort) —
  ces cas nourrissent la Phase 2 (voir `docs/superpowers/specs/2026-07-17-medejo-roadmap.md`).
```

- [ ] **Step 2: Commit**

```bash
git add app/PLAYTEST_CHECKLIST.md
git commit -m "docs(app): add manual playtest checklist for Phase 1"
```
