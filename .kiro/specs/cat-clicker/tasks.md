# Implementation Tasks — Cat Clicker

## Tasks

- [ ] 1. Set up project structure and scaffolding
  - [-] 1.1 Create folder structure: `src/`, `src/assets/sounds/`, `src/assets/sprites/`, `src/styles/`, `src/modules/`
    _Requirements: 1.1_
  - [~] 1.2 Create `index.html` with semantic layout: header (fish balance, CPS, mute), main (cat area), upgrade panel, bottom nav tabs
    _Requirements: 1.4, 2.2_
  - [~] 1.3 Create `src/styles/main.css` with CSS variables for pastel color palette, base typography, and responsive breakpoints (mobile < 600px)
    _Requirements: 5.4_
  - [~] 1.4 Create `src/main.js` as ES module entry point that initializes all managers and starts the game loop
    _Requirements: 2.1_

- [ ] 2. Implement core game state and GameManager
  - [~] 2.1 Define `GameState` data structure with all fields: `fish`, `totalFishEarned`, `totalClicks`, `clickPower`, `cps`, `catLevel`, `upgrades`, `milestones`, `displayName`, `muted`, `lastSaveTime`, `version`
    _Requirements: 1.1, 2.1, 4.1_
  - [~] 2.2 Implement `recalculateDerivedStats()` to compute `cps` from all owned upgrades and `clickPower` from base × level multiplier × milestone multiplier
    _Requirements: 2.2, 3.4, 4.4, 9.4_
  - [~] 2.3 Implement `handleClick()`: increment `fish` and `totalFishEarned` by `clickPower`, increment `totalClicks`, then call `checkLevelUp()` and milestone check
    _Requirements: 1.1, 4.1_
  - [~] 2.4 Implement `tick()` via `setInterval(1000)`: add `cps` to `fish` and `totalFishEarned`, update UI balance display
    _Requirements: 2.1_
  - [~] 2.5 Implement `checkLevelUp()`: compare `totalFishEarned` against level threshold table, increment `catLevel` if threshold crossed, recalculate stats, trigger level-up events
    _Requirements: 4.2, 4.4_
  - [~] 2.6 Implement `purchaseUpgrade(id)`: validate `fish >= currentCost`, deduct cost, increment `owned`, update `currentCost = baseCost × 1.15^owned`, call `recalculateDerivedStats()`
    _Requirements: 3.3, 3.4, 3.5_

- [ ] 3. Implement static data definitions
  - [~] 3.1 Create `src/modules/upgrades.js` with 8 `UpgradeDefinition` objects (yarn, fish_can, cat_nap, milk_bar, scratching_post, catnip_farm, fish_factory, cat_wizard)
    _Requirements: 3.1_
  - [~] 3.2 Create level threshold table (10 levels) with `totalFishRequired` and `clickMultiplier` for each level
    _Requirements: 4.3, 4.4_
  - [~] 3.3 Create `src/modules/milestones.js` with 10 `MilestoneDefinition` objects including `condition` functions and `bonus` payloads
    _Requirements: 9.1, 9.4_

- [ ] 4. Implement SaveManager
  - [~] 4.1 Implement `save(state)`: serialize `GameState` to JSON, write to `localStorage['catclicker_save']`, catch `QuotaExceededError` and display warning toast
    _Requirements: 8.1_
  - [~] 4.2 Implement `load()`: read and parse `localStorage['catclicker_save']`, return `null` if missing or corrupt, catch JSON parse errors, clear corrupt save, notify user
    _Requirements: 8.3_
  - [~] 4.3 Implement `reset()`: remove `localStorage['catclicker_save']` after user confirms via browser `confirm()` dialog
    _Requirements: 8.4_
  - [~] 4.4 Register `setInterval(save, 30000)` auto-save and `window.addEventListener('beforeunload', save)` on-exit save
    _Requirements: 8.1, 8.2_
  - [~] 4.5 Implement `applyOfflineEarnings(state)` in GameManager: on load, calculate `Math.min(elapsed, 8h) × cps`, add to `fish` and `totalFishEarned`
    _Requirements: 2.3_

- [ ] 5. Implement AudioManager
  - [~] 5.1 Create `src/modules/audio.js` using Web Audio API: load four sound files (`click.mp3`, `purchase.mp3`, `levelup.mp3`, `milestone.mp3`) from `/assets/sounds/` on init
    _Requirements: 6.1, 6.2, 6.3_
  - [~] 5.2 Implement `play(soundId)` that skips playback when `state.muted === true`
    _Requirements: 6.4_
  - [~] 5.3 Implement mute toggle button handler: flip `state.muted`, update button icon (🔊/🔇), persist to `state`
    _Requirements: 6.4_
  - [~] 5.4 Add placeholder royalty-free sound files for all four effects
    _Requirements: 6.1, 6.2, 6.3_

- [ ] 6. Implement AnimationManager
  - [~] 6.1 Add CSS `@keyframes` for idle animation (subtle scale breathe + blink overlay) applied as class `cat--idle` on the cat sprite
    _Requirements: 5.1_
  - [~] 6.2 Implement `playClickAnim()`: add class `cat--clicked` (squish transform), remove after 300ms
    _Requirements: 5.2_
  - [~] 6.3 Implement `spawnFloatingText(x, y, amount)`: create absolutely positioned `<span>`, animate upward + fade via CSS keyframes, remove from DOM after 1s
    _Requirements: 1.2_
  - [~] 6.4 Implement `playCelebration()`: draw confetti particles on a temporary `<canvas>` overlay using `requestAnimationFrame`, auto-remove after 2s
    _Requirements: 5.3_
  - [~] 6.5 Create or source 10 cat sprite images (SVG or PNG) in Disney-inspired cartoon style, one per level
    _Requirements: 4.3, 5.4_

- [ ] 7. Implement MilestoneManager
  - [~] 7.1 Implement `checkAll(state)`: iterate unlocked=false milestones, evaluate `condition(state)`, unlock matching ones and apply bonus via `GameManager.applyMilestoneBonus()`
    _Requirements: 9.1, 9.2_
  - [~] 7.2 Implement toast notification UI: create `<div class="toast">` element, animate slide-in + fade-out over 3s, stack multiple toasts vertically
    _Requirements: 9.2_
  - [~] 7.3 Build Milestones panel UI (modal/overlay): grid of milestone cards, unlocked ones show name + description + bonus, locked ones show silhouette + "???"
    _Requirements: 9.3_

- [ ] 8. Build UI components
  - [~] 8.1 Implement fish balance display: large `<h1>` in header, update innerText on every fish change, format numbers with `toLocaleString()`
    _Requirements: 1.4_
  - [~] 8.2 Implement CPS display: `<span>` in header, update on every `recalculateDerivedStats()` call
    _Requirements: 2.2_
  - [~] 8.3 Implement cat level badge and progress bar: `<div>` below cat sprite showing current level and progress toward next level as `<progress>` element
    _Requirements: 4.5_
  - [~] 8.4 Implement upgrade panel: render one card per upgrade definition showing icon, name, owned count, current cost, CPS contribution; enable/disable purchase button based on `fish >= currentCost`
    _Requirements: 3.2, 3.3, 3.6_
  - [~] 8.5 Implement level-up notification: overlay banner with cat costume reveal, dismisses after 3s or on click
    _Requirements: 4.2_
  - [~] 8.6 Wire click event on cat sprite to `GameManager.handleClick()`, passing click coordinates for floating text spawn
    _Requirements: 1.1, 1.2_

- [ ] 9. Implement LeaderboardManager
  - [~] 9.1 Set up Supabase project, create `leaderboard` table with schema (`id`, `display_name`, `total_fish`, `created_at`), enable Row Level Security with public insert and select policies
    _Requirements: 7.1, 7.4_
  - [~] 9.2 Implement `fetch()`: GET top 10 rows ordered by `total_fish` desc from Supabase REST API, cache result in `sessionStorage`
    _Requirements: 7.2_
  - [~] 9.3 Implement `submit(displayName, totalFish)`: POST to Supabase REST API, show error toast on failure without blocking gameplay
    _Requirements: 7.4_
  - [~] 9.4 Build leaderboard modal UI: table of rank, display name, total fish; show loading spinner while fetching; show cached data + error message on network failure
    _Requirements: 7.1, 7.5_
  - [~] 9.5 Implement display name prompt: show input modal on first score submit if `state.displayName` is null, save name to state
    _Requirements: 7.3_

- [ ] 10. Write unit tests
  - [~] 10.1 Test `recalculateDerivedStats()`: verify CPS equals sum of `baseCps × owned` across all upgrades times active milestone multipliers
    _Requirements: 2.1, 2.2, 3.4_
  - [~] 10.2 Test `purchaseUpgrade()` cost scaling: verify `currentCost === baseCost × 1.15^n` for n = 0 to 10
    _Requirements: 3.5_
  - [~] 10.3 Test `handleClick()` and `tick()`: verify `totalFishEarned` only ever increases and never decreases after purchase
    _Requirements: 4.1, 7.4_
  - [~] 10.4 Test `checkLevelUp()`: verify `clickPower === base × levelMultiplier × milestoneMultiplier` after each level transition
    _Requirements: 4.4, 9.4_
  - [~] 10.5 Test `applyOfflineEarnings()`: verify earnings capped at 8 hours, correct fish added for given elapsed time and CPS
    _Requirements: 2.3_
  - [~] 10.6 Test `SaveManager.load()`: verify corrupt JSON returns null and does not throw, verify round-trip save/load preserves all state fields
    _Requirements: 8.3_
  - [~] 10.7 Test `MilestoneManager.checkAll()`: verify each milestone condition triggers at correct threshold, bonus applied exactly once
    _Requirements: 9.1, 9.4_

- [ ] 11. Final integration and polish
  - [~] 11.1 Connect all managers in `main.js` initialization: load save → apply offline earnings → restore UI → start tick loop → start auto-save
    _Requirements: 8.3, 2.3_
  - [~] 11.2 Verify responsive layout at 320px, 600px, and 1280px viewport widths; fix upgrade panel reflow for mobile
    _Requirements: 5.4_
  - [~] 11.3 Add CSS transitions and hover effects on upgrade cards for purchase feedback
    _Requirements: 3.2_
  - [~] 11.4 Add keyboard shortcut (Spacebar) to trigger click for accessibility
    _Requirements: 1.1_

## Notes

- Tugas 11.3 dan 11.4 adalah polish opsional, dapat dikerjakan setelah semua fitur inti selesai.
- Supabase gratis tier mencukupi untuk leaderboard skala kecil-menengah (hingga 500MB database, 2GB transfer/bulan).
- Untuk sound files (tugas 5.4), gunakan sumber royalty-free seperti freesound.org atau buat procedurally dengan OscillatorNode dari Web Audio API.
- Format angka fish menggunakan `toLocaleString('id-ID')` untuk tampilan lokal Indonesia, atau `Intl.NumberFormat` untuk fleksibilitas.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2", "1.3", "1.4"] },
    { "id": 1, "tasks": ["2.1", "3.1", "3.2", "3.3"] },
    { "id": 2, "tasks": ["2.2", "2.3", "2.4", "2.5", "2.6"] },
    { "id": 3, "tasks": ["4.1", "4.2", "4.3", "4.4", "4.5", "5.1", "5.2", "5.3", "5.4", "6.1", "6.2", "6.3", "6.4", "6.5", "7.1", "7.2", "7.3"] },
    { "id": 4, "tasks": ["8.1", "8.2", "8.3", "8.4", "8.5", "8.6", "9.1", "9.2", "9.3", "9.4", "9.5"] },
    { "id": 5, "tasks": ["10.1", "10.2", "10.3", "10.4", "10.5", "10.6", "10.7"] },
    { "id": 6, "tasks": ["11.1", "11.2", "11.3", "11.4"] }
  ]
}
```
