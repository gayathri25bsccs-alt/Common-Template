# ShopSense — Implementation Plan

## 1. Goal

**App name:** ShopSense (`shopsense` / `com.example.shopsense`)  
**Working folder:** `Source-Code/` (Flutter project root)

**Statement:** An in-store navigation assistant for blind and low-vision shoppers. It guides users to the right aisle and shelf with audio cues and distance beeps, keeps a spoken shopping list that checks off items as they are picked up, and remembers store layouts for next time. **Does not read product labels.**

**Outcome:** Blind and low-vision shoppers navigate stores independently with audio cues and distance beeps. A spoken shopping list checks off items, and remembered layouts speed up repeat visits.

**Explicit Non-Goal:** ShopSense does **not** scan barcodes, run OCR, or read product labels.

---

## 2. Screens & Bottom Navigation

Bottom navigation bar (4 destinations, large touch targets, full `Semantics` labels):

1. **Navigate** — Guides the shopper to the next item's aisle and shelf with large distance readout, sonar beep indicator, spoken directional cues, step simulation/nudge controls, and a **Picked Up** button that checks off the item and advances.
2. **List** — Spoken shopping list to add items (voice-input hook or quick text/suggestion input), hear full list readback, filter Pending / Picked Up, auto-match items to remembered aisles/shelves, and check off picked-up items.
3. **Stores** — Remembered store layouts library to switch the active store, add or delete stores, see visit count and last-visited timestamp, and open a store's layout editor.
4. **Settings** — Accessibility & audio tuning (speech rate/pitch, distance beep volume and toggle, haptic feedback, light/dark/system theme, high-contrast toggle, explicit "Does not read product labels" notice, and sample data reset).

Secondary pushed screen:

- **Store Layout Detail / Editor** (from **Stores**) — Add, edit, reorder, or remove aisles, aisle sides (`Left` / `Right` / `Center`), shelf levels (`Bottom` / `Middle` / `Top`), and category keywords for faster repeat visits, plus preview the aisle-ordered route for the active list.

---

## 3. Data Model & Offline-First Persistence

All data stays on-device with zero network requirements. Pre-seeded on first launch with two sample store layouts (**FreshMart Neighborhood** and **GreenValley Market**) and a starter shopping list so navigation works immediately.

| Model | Fields |
| :--- | :--- |
| `StoreLayout` | `id`, `name`, `addressHint`, `aisles` (`List<Aisle>`), `visitCount`, `lastVisitedAt`, `isDefault` |
| `Aisle` | `id`, `number`, `label`, `side` (`left` / `right` / `center`), `shelves` (`List<ShelfLevel>`), `keywords` (`List<String>`), `orderIndex` |
| `ShelfLevel` | Enum: `bottom`, `middle`, `top` (with display labels & audio descriptions) |
| `ShoppingItem` | `id`, `name`, `aisleId?`, `aisleLabel`, `shelf` (`ShelfLevel`), `quantity`, `isPickedUp`, `notes?`, `createdAt`, `pickedUpAt?` |
| `NavigationState` | `activeStoreId`, `activeItemId?`, `distanceMeters`, `headingCue`, `isArrived`, `beepingActive` |
| `AppSettings` | `speechRate`, `speechPitch`, `beepVolume`, `beepsEnabled`, `hapticsEnabled`, `highContrast`, `themeMode` (`system` / `light` / `dark`) |

**Persistence approach:**
- `shared_preferences` storing JSON-encoded strings under versioned keys (`shopsense_stores_v1`, `shopsense_list_v1`, `shopsense_settings_v1`).
- Clean `StorageService` interface backed by `SharedPrefsStorage` (and an in-memory implementation for unit/widget tests).
- Works identically on Android and Chrome web.

---

## 4. Theme & Folder Structure

### Material 3 Theme (Light + Dark + High Contrast)
- **Primary:** Deep Teal (`#00695C` light / `#4DB6AC` dark) for strong contrast and calm wayfinding.
- **Accent / Alert:** Warm Amber (`#D97706` light / `#FBBF24` dark) for arrival and proximity beacon pulses.
- **Surfaces:** Clean tinted off-white (`#F4F8F7`) light; deep charcoal-teal (`#0C1413`) dark.
- **High-Contrast Mode:** Optional toggle in Settings boosting outline weights, button borders, and foreground/background contrast ratios.
- **Accessibility Standards:** Minimum 56dp primary action buttons, readable large type scale, explicit `Semantics` labels, live region announcements for distance/cue updates, and logical focus traversal.

### Planned `Source-Code/lib/` Structure

```text
Source-Code/lib/
  main.dart
  app.dart
  core/
    constants/
      app_constants.dart
    theme/
      app_theme.dart
    utils/
      route_optimizer.dart
      cue_formatter.dart
  models/
    aisle.dart
    app_settings.dart
    navigation_state.dart
    shelf_level.dart
    shopping_item.dart
    store_layout.dart
  services/
    audio_cue_service.dart
    beep_engine.dart
    seed_data.dart
    storage_service.dart
    voice_input_service.dart
  state/
    navigation_controller.dart
    settings_controller.dart
    shopping_list_controller.dart
    store_controller.dart
  screens/
    home_shell.dart
    navigate_screen.dart
    settings_screen.dart
    shopping_list_screen.dart
    store_detail_screen.dart
    stores_screen.dart
  widgets/
    aisle_badge.dart
    distance_pulse_ring.dart
    empty_state_view.dart
    item_tile.dart
    quick_add_bar.dart
    store_card.dart
```

---

## 5. Milestones (M1 – M6)

| Milestone | Scope / Deliverable | Screenshot |
| :--- | :--- | :--- |
| **M1** | App shell, Material 3 light/dark theme, 4-tab bottom navigation, data models, `StorageService` with seeded offline data, and baseline unit tests | `assets/screenshots/01-app-shell-home.png` |
| **M2** | Spoken Shopping List screen: add/edit/delete items, filter Pending vs Picked Up, voice-input hook + quick-add bar, auto-match to aisles/shelves, and spoken list readback | `assets/screenshots/02-shopping-list.png` |
| **M3** | Remembered Store Layouts: store list, active store switcher, repeat-visit stats, and Store Layout Detail/Editor for aisles, sides, shelves, and keywords | `assets/screenshots/03-store-layouts.png` |
| **M4** | Guided Navigation screen: active item queue, spoken directional cues, live distance readout, sonar beep cadence & pitch modulation, step simulator controls, and Picked Up → next item loop | `assets/screenshots/04-guided-navigation.png` |
| **M5** | Accessibility Settings & Audio Services: speech rate/pitch, beep volume/toggle, haptics toggle, light/dark/system theme, high-contrast mode, label-reading scope notice, and persisted settings | `assets/screenshots/05-accessibility-settings.png` |
| **M6** | Route optimization across remembered aisles, full `Semantics` & keyboard/focus accessibility pass, empty/error states, light & dark polish, and expanded unit/widget tests | `assets/screenshots/06-final-polished-app.png` |

---

## 6. Verification at Each Milestone

For every milestone M1–M6 (once Flutter SDK is available):
1. Run `flutter analyze` inside `Source-Code/` → require **0 errors**.
2. Run `flutter test` inside `Source-Code/` → require **all tests passing**.
3. Run `flutter run -d chrome --web-port=8080`, keep Chrome focused & maximized, and capture the milestone screenshot to `assets/screenshots/NN-short-name.png` (or record `"screenshot not captured"` if capture fails).
4. List changed files and stop at the commit checkpoint (`Commit these files?`).
5. Commit via `commit-progression-changelog-builder`: primary commit + separate `docs(changelog): record progression for <hash>` commit + push to `origin`.

---

## 7. Risks & Open Questions

1. **Missing Local Tools (Blocker for Steps 3–5):**
   - `flutter`, `python`, and `adb` are currently **not installed / not in `PATH`** on this machine.
   - Until Flutter SDK is installed, `flutter create`, `flutter analyze`, `flutter test`, Chrome screenshots, and APK/AAB builds cannot execute.
   - Without `python`, `update_changelog.py` cannot run directly (changelog entries can be prepended manually following `SKILL.md` format).
2. **Git Repository Nesting:**
   - The workspace root `mobile-appication2/` contains an empty `.git` repo (`master`, no commits, no remote), while the actual template repo is `test-application/` (`main`, remote `origin` = `https://github.com/gayathri25bsccs-alt/Common-Template.git`).
   - **Question:** Confirm we should run all git operations strictly inside `test-application/` (and confirm whether to push to `Common-Template.git` or a new ShopSense remote URL).
3. **`Template:` Placeholder:**
   - The pasted prompt left `Template:` unfilled; this plan assumes `test-application/` is the template root.
4. **Indoor Positioning Hardware:**
   - Standard phones lack infrastructure-free centimeter-level indoor positioning inside arbitrary stores. ShopSense computes aisle/shelf routes from remembered store layouts and provides manual/simulated step distance controls plus modular interfaces so BLE/UWB beacon feeds can be plugged in later.
5. **Browser Audio / Speech Policies:**
   - On Chrome web, Web Audio / Speech Synthesis require a user interaction before playing audio; `AudioCueService` and `BeepEngine` will also render a live spoken-cue caption banner and visual pulse so guidance remains verifiable even when audio is muted or unavailable.
6. **Commit Count Target:**
   - Step 1 was already a clean baseline (`a1d9dba`), so no empty/no-op commits will be added; real checkpoints will be Plan + Structure + M1–M6 + Final (split into smaller commits only when a milestone genuinely warrants it).
