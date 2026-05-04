# Design Document

## Cat Clicker App

---

## Overview

The Cat Clicker App is a single-page web application (SPA) delivered as a single HTML file. It presents a cute cat character that users can click to trigger a meow sound and a visual bounce animation, while a click counter tracks total interactions. The app is built with HTML5, Tailwind CSS (via CDN), and Vanilla JavaScript — no build step, no dependencies to install.

The design prioritizes simplicity: all logic lives in one file, state is held in memory (no persistence needed), and the Web Audio API handles sound with a graceful fallback to `<audio>`.

---

## Architecture

The app is a single HTML file with three logical layers:

```
┌─────────────────────────────────────────────┐
│                  index.html                  │
│                                              │
│  ┌──────────────┐   ┌──────────────────────┐ │
│  │  HTML/CSS    │   │   JavaScript Module  │ │
│  │  (Structure  │   │   (State + Logic)    │ │
│  │  + Tailwind) │   │                      │ │
│  └──────────────┘   │  ┌────────────────┐  │ │
│                     │  │  AudioManager  │  │ │
│                     │  ├────────────────┤  │ │
│                     │  │ AnimationCtrl  │  │ │
│                     │  ├────────────────┤  │ │
│                     │  │ ClickCounter   │  │ │
│                     │  └────────────────┘  │ │
│                     └──────────────────────┘ │
└─────────────────────────────────────────────┘
```

**Key architectural decisions:**

- **Single file**: Eliminates build tooling and hosting complexity. Tailwind is loaded via CDN Play CDN script.
- **Vanilla JS**: No framework overhead for a UI this simple. DOM manipulation is minimal and direct.
- **Web Audio API with `<audio>` fallback**: Gives precise restart-from-zero control (required by Req 2.2) while remaining compatible with older browsers.
- **CSS animation via class toggle**: Adding/removing a CSS class drives the bounce animation, making restart (Req 3.3) trivial — remove the class, force a reflow, re-add it.

---

## Components and Interfaces

### 1. HTML Structure

```
<body>                          ← pink background (Tailwind)
  <main>                        ← centered flex container
    <h1>                        ← app title
    <div id="cat-container">    ← clickable hit area
      <div id="cat">            ← SVG/emoji cat character
    </div>
    <p id="counter-display">    ← click counter label + value
  </main>
  <audio id="meow-audio">       ← fallback audio element (hidden)
```

### 2. AudioManager

Responsible for playing the meow sound. Encapsulates the Web Audio API / `<audio>` fallback decision.

```javascript
const AudioManager = {
  context: null,       // AudioContext | null
  buffer: null,        // AudioBuffer | null (decoded meow PCM)
  useAudioAPI: true,   // boolean — false if Web Audio API unavailable

  init(),              // called on first click; creates AudioContext, decodes buffer
  play(),              // plays meow from t=0; restarts if already playing
}
```

**Sound source**: The meow is synthesized at runtime using the Web Audio API (oscillator + gain envelope) rather than loading an external audio file. This keeps the app fully self-contained in one HTML file and avoids network requests.

Fallback: if `window.AudioContext` and `window.webkitAudioContext` are both absent, `AudioManager.useAudioAPI` is set to `false` and a base64-encoded `<audio>` element is used instead.

### 3. AnimationController

Drives the bounce animation on the cat element.

```javascript
const AnimationController = {
  catEl: null,         // reference to #cat DOM element

  init(el),            // stores element reference
  trigger(),           // removes 'bounce' class → reflow → adds 'bounce' class
}
```

The CSS class `bounce` is defined in a `<style>` block:

```css
@keyframes bounce {
  0%   { transform: scale(1); }
  40%  { transform: scale(1.35); }
  70%  { transform: scale(0.9); }
  100% { transform: scale(1); }
}

.bounce {
  animation: bounce 300ms ease-out forwards;
}
```

Restarting is achieved by:
1. Removing the `bounce` class
2. Forcing a reflow (`void el.offsetWidth`)
3. Re-adding the `bounce` class

### 4. ClickCounter

Manages the click count state and DOM update.

```javascript
const ClickCounter = {
  count: 0,            // integer ≥ 0

  init(),              // resets count to 0, updates display
  increment(),         // count += 1, updates display
  getCount(),          // returns current count
}
```

### 5. Event Wiring

A single `click` event listener on `#cat-container` calls:

```javascript
function handleCatClick() {
  AudioManager.play();
  AnimationController.trigger();
  ClickCounter.increment();
}
```

---

## Data Models

The app has no persistent data. All state is in-memory and resets on page reload.

### AppState (in-memory)

| Field | Type | Initial Value | Description |
|---|---|---|---|
| `ClickCounter.count` | `number` (integer) | `0` | Total click events since page load |
| `AudioManager.context` | `AudioContext \| null` | `null` | Web Audio context; created on first click |
| `AudioManager.buffer` | `AudioBuffer \| null` | `null` | Decoded meow PCM data |
| `AudioManager.useAudioAPI` | `boolean` | `true` | Whether Web Audio API is available |

### DOM State

| Element ID | Relevant State |
|---|---|
| `#cat` | Has/lacks `bounce` CSS class |
| `#counter-display` | Text content reflects `ClickCounter.count` |

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Click counter increments by exactly 1 per click

*For any* non-negative integer as the initial click count, after one call to `increment()`, the click counter SHALL equal the previous count plus exactly 1.

**Validates: Requirements 4.2**

### Property 2: Click counter sequence invariant

*For any* sequence of N click events (N ≥ 0) starting from count 0, the click counter SHALL equal exactly N and SHALL always be greater than or equal to zero after every step in the sequence.

**Validates: Requirements 4.1, 4.2**

### Property 3: Counter display always reflects internal count

*For any* non-negative integer count value passed to the display-update function, the text content of the counter display element SHALL contain the string representation of that count.

**Validates: Requirements 4.1, 4.3**

### Property 4: Animation restart idempotence

*For any* number of rapid successive trigger calls (N ≥ 1) on the AnimationController, the `bounce` class SHALL be present on the cat element immediately after each trigger call completes.

**Validates: Requirements 3.3**

### Property 5: Audio fallback consistency

*For any* environment where `AudioContext` and `webkitAudioContext` are both unavailable, `AudioManager.init()` SHALL set `useAudioAPI` to `false` and all subsequent `play()` calls SHALL use the `<audio>` element fallback path rather than the Web Audio API path.

**Validates: Requirements 2.4**

---

## Error Handling

| Scenario | Handling Strategy |
|---|---|
| Web Audio API not supported | `AudioManager.useAudioAPI = false`; fall back to `<audio>` element |
| `AudioContext` creation fails (e.g., browser policy) | Catch exception; disable sound silently; app remains functional |
| Audio synthesis error | Catch exception; log to console; skip sound for that click |
| Animation class already present | Force reflow before re-adding class ensures animation restarts cleanly |
| Rapid clicks (stress) | Each click is handled synchronously; no debouncing needed for this app |

The app degrades gracefully: if sound fails entirely, the visual animation and counter still work. If animation fails, sound and counter still work.

---

## Testing Strategy

### Unit Tests

Unit tests cover the pure logic components using a standard JS test runner (e.g., Vitest or Jest).

**ClickCounter**
- Counter initializes to 0
- `increment()` increases count by exactly 1
- Multiple increments accumulate correctly
- `getCount()` returns the current count

**AnimationController**
- `trigger()` adds the `bounce` class to the element
- `trigger()` called while `bounce` is already present removes then re-adds the class (restart behavior)

**AudioManager**
- `init()` sets `useAudioAPI = false` when `AudioContext` is unavailable
- `play()` calls the correct playback method based on `useAudioAPI` flag

### Property-Based Tests

Property-based testing is applicable here for the ClickCounter logic and animation restart behavior, as these involve pure functions with clear input/output behavior and universal properties that hold across all inputs.

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript PBT library)

**Configuration**: Minimum 100 iterations per property test.

**Property 1 — Counter increments by exactly 1**
- Generate: arbitrary non-negative integer as initial count
- Action: call `ClickCounter.increment()`
- Assert: new count equals initial count + 1
- Tag: `Feature: cat-clicker-app, Property 1: click counter increments by exactly 1 per click`

**Property 2 — Counter sequence invariant**
- Generate: arbitrary N ≥ 0 (number of clicks)
- Action: apply N increments starting from 0
- Assert: final count equals N and count ≥ 0 at every step
- Tag: `Feature: cat-clicker-app, Property 2: click counter sequence invariant`

**Property 3 — Display reflects internal count**
- Generate: arbitrary non-negative integer count
- Action: call the display-update function with that count
- Assert: counter display element's text content contains the count as a string
- Tag: `Feature: cat-clicker-app, Property 3: counter display always reflects internal count`

**Property 4 — Animation restart idempotence**
- Generate: arbitrary number of rapid trigger calls (N ≥ 1)
- Action: call `AnimationController.trigger()` N times on a mock DOM element
- Assert: after each call, the `bounce` class is present on the element
- Tag: `Feature: cat-clicker-app, Property 4: animation restart idempotence`

**Property 5 — Audio fallback consistency**
- Generate: environments with/without `AudioContext` available (boolean flag)
- Action: call `AudioManager.init()` in each environment
- Assert: `useAudioAPI` is `false` when `AudioContext` is unavailable; all `play()` calls route to the correct path
- Tag: `Feature: cat-clicker-app, Property 5: audio fallback consistency`

### Integration / Smoke Tests

- Load the HTML file in a headless browser (e.g., Playwright)
- Verify the cat element is visible and centered
- Verify the counter starts at 0
- Simulate a click and verify counter becomes 1
- Verify the `bounce` class is applied after a click
- Verify the app renders correctly at 320px and 1280px viewport widths
