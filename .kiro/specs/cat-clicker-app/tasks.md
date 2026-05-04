# Tasks

## Task List

- [ ] 1. Project scaffold and HTML structure
  - [~] 1.1 Create `index.html` with the base HTML5 boilerplate, Tailwind CDN Play script tag, and pink-themed body/container layout
  - [~] 1.2 Add the cat character element (`#cat`) using an SVG or emoji illustration inside a clickable `#cat-container` div
  - [~] 1.3 Add the click counter display element (`#counter-display`) below the cat, initialized to "0"
  - [~] 1.4 Add a hidden `<audio id="meow-audio">` element for the fallback sound path

- [ ] 2. ClickCounter module
  - [~] 2.1 Implement the `ClickCounter` object with `count`, `init()`, `increment()`, and `getCount()` methods
  - [~] 2.2 Wire `init()` to set `count = 0` and update the `#counter-display` text on page load
  - [~] 2.3 Wire `increment()` to add 1 to `count` and update the `#counter-display` text

- [ ] 3. AnimationController module
  - [~] 3.1 Define the `bounce` CSS keyframe animation (scale 1 → 1.35 → 0.9 → 1, 300ms ease-out) in a `<style>` block
  - [~] 3.2 Implement the `AnimationController` object with `init(el)` and `trigger()` methods
  - [~] 3.3 Implement `trigger()` to remove the `bounce` class, force a reflow (`void el.offsetWidth`), then re-add the `bounce` class to restart the animation

- [ ] 4. AudioManager module
  - [~] 4.1 Implement the `AudioManager` object with `context`, `buffer`, `useAudioAPI`, `init()`, and `play()` methods
  - [~] 4.2 Implement `init()` to detect Web Audio API support; if unavailable set `useAudioAPI = false`
  - [~] 4.3 Implement the synthesized meow sound using an `OscillatorNode` and `GainNode` envelope (no external audio file)
  - [~] 4.4 Implement `play()` to stop any currently playing source and start a new one from t=0 (Web Audio path)
  - [~] 4.5 Implement the `<audio>` fallback path in `play()`: reset `currentTime = 0` and call `audio.play()`

- [ ] 5. Event wiring and initialization
  - [~] 5.1 Add a `click` event listener on `#cat-container` that calls `AudioManager.play()`, `AnimationController.trigger()`, and `ClickCounter.increment()` in sequence
  - [~] 5.2 Call `AudioManager.init()` on the first click event (lazy initialization to comply with browser autoplay policy)
  - [~] 5.3 Call `ClickCounter.init()` and `AnimationController.init(catEl)` on `DOMContentLoaded`

- [ ] 6. Responsive layout
  - [~] 6.1 Apply Tailwind utility classes to center the cat and counter on all screen sizes (flex, items-center, justify-center)
  - [~] 6.2 Apply responsive sizing classes to the cat element so it scales down on viewports narrower than 640px (e.g., `w-48 sm:w-64`)
  - [~] 6.3 Verify no horizontal scrollbar appears at 320px viewport width

- [ ] 7. Unit and property-based tests
  - [~] 7.1 Set up a test environment (Vitest) with fast-check for property-based testing
  - [~] 7.2 Write unit tests for `ClickCounter`: initializes to 0, `increment()` adds 1, multiple increments accumulate, `getCount()` returns current count
  - [~] 7.3 Write property test for Property 1: for any non-negative integer initial count, `increment()` produces initial + 1 (min 100 iterations)
  - [~] 7.4 Write property test for Property 2: for any N ≥ 0 clicks, final count equals N and is always ≥ 0 (min 100 iterations)
  - [~] 7.5 Write property test for Property 3: for any non-negative integer count, the display update function produces text containing that count as a string (min 100 iterations)
  - [~] 7.6 Write unit tests for `AnimationController`: `trigger()` adds `bounce` class; calling `trigger()` while `bounce` is present removes then re-adds it
  - [~] 7.7 Write property test for Property 4: for any N ≥ 1 rapid trigger calls, `bounce` class is present after each call (min 100 iterations)
  - [ ] 7.8 Write unit tests for `AudioManager`: `init()` sets `useAudioAPI = false` when `AudioContext` is unavailable; `play()` routes to correct path based on flag
  - [ ] 7.9 Write property test for Property 5: for any environment configuration (with/without AudioContext), `useAudioAPI` flag and `play()` routing are consistent (min 100 iterations)

- [ ] 8. Integration and smoke tests
  - [ ] 8.1 Write a Playwright smoke test: load `index.html`, verify cat element is visible and counter shows "0"
  - [ ] 8.2 Write a Playwright integration test: simulate a click, verify counter becomes "1" and `bounce` class is applied
  - [ ] 8.3 Write Playwright viewport tests at 320px and 1280px widths verifying no horizontal scroll and all elements visible
