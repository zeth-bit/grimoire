# ✨ Grimorio Simulativo

> A browser-based spellbook manager for a custom tabletop/online roleplaying game. Built as a personal tool to simulate spell memorization, sphere harmonization, reagent planning, and grimoire presets, all without a backend.

**Created:** November 2, 2025  
**Tech stack:** Vanilla HTML · CSS · JavaScript (ES6+) · JSON · localStorage  
**Live at:** [zeth.altervista.org/grimorio](https://zeth.altervista.org/grimorio)

---

## Overview

This project solves a very concrete problem: managing a wizard's spellbook in a game with rigid, rule-enforced constraints. The game defines:

- A hard cap of **120 memory points** (each spell consumes a fixed cost)
- A **power level** (8 / 10 / 12) derived from which magical spheres are combined
- An **opposition system** between spheres (e.g. Fire ↔ Water) that penalizes incompatible combinations
- Per-spell **reagent requirements** that must be stocked before a session

Rather than tracking all of this manually, this tool automates every calculation in real time, displays the current state of the grimoire, and lets the user save, load, rename, import, and export spellbook configurations (presets).

---

## Architecture

The entire application lives in a single `index.html` file. This is a deliberate constraint given the hosting environment (a shared static host), and it demonstrates the ability to produce a clean, maintainable product without the scaffolding of a framework.

```
index.html
├── <style>          All CSS (custom properties, layout, animations, responsive)
├── <body>           HTML structure (two-column layout, modals, notification toast)
└── <script>         All application logic
    ├── Constants    OPPOSITIONS, SPHERE_COLORS, MUST_HAVE, OFFENSIVE_SPELLS, MAX_MEMORY
    ├── State        DATA[], spells[], selected[], presets{}
    ├── Bootstrap    caricaIncantesimi() → fetches JSON → init()
    ├── Rendering    renderSpellList(), renderSelectedList(), renderPresetsList(), renderSphereCount(), renderReagentSummary()
    ├── Logic        addSpellToGrimoire(), removeSpellFromGrimoire(), computePowerLevel(), calcolaLivelloPotere()
    ├── Persistence  savePresetsToStorage(), loadPresets(), savePreset(), loadPreset()
    ├── I/O          exportPresetsToFile(), importPresetsFromFile(), exportSinglePreset()
    └── UI helpers   showNotification(), showConfirm(), showMessage(), showPromptCustom(), escapeHtml()

incantesimi.json     Spell database (array of objects with nome, sfera, memorizzazione, studia, reagenti)
```

The data flow is strictly unidirectional:

```
JSON fetch → DATA[] → spells[] (working copy)
                           ↓
              user interaction → selected[] mutated
                           ↓
                        updateUI() → re-renders all dependent components
```

`selected[]` is the single source of truth. Every panel (grimoire list, memory bar, power level, sphere distribution, reagent summary) is derived from it on each `updateUI()` call, no caching, no partial updates.

---

## Key Design Decisions

### 1. Single-file, zero-dependency architecture
No build step, no npm, no framework. The hosting is a simple static server with no Node.js. The tradeoff is that the file is long (~1480 lines), but it is fully auditable and portable. Any developer can open it and understand the entire system without a repository clone.

### 2. Spell data externalized to JSON
`incantesimi.json` is fetched at runtime rather than hardcoded into the script. This means the spell database can be updated independently of the application logic. The fetch is wrapped in a proper `try/catch/finally`, critically, `init()` runs in the `finally` block so the UI always initializes even if the network call fails (graceful degradation with an empty spell list).

### 3. Power level as a derived computation, not stored state
`computePowerLevel()` is called on every `updateUI()`. The power level is never stored in `selected[]`, it is always recalculated from the active sphere set. This eliminates an entire class of stale-state bugs. The `calcolaLivelloPotere()` function encodes all the game rules explicitly:
- 0 spheres → `"—"`
- 1 sphere, or 2 spheres where one is Arcana → `12` (+20% effect)
- 2+ spheres with any opposing pair → `8` (−20% effect)
- Everything else → `10` (baseline)

### 4. Reagent priority via weighted accumulation
Reagents are aggregated across all selected spells into a flat map `{ reagentName: { qty, offensive } }`. Offensive spells apply a `×3` multiplier to their reagent quantities to reflect combat-session priorities. The resulting map is then sorted by total quantity descending and bucketed into priority labels:
- `qty >= 7` → High 🔴
- `qty >= 4` → Medium 🟠
- `< 4` → Low ⚪
- `offensive === true` → Maximum 🔷 (overrides all other labels)

The `OFFENSIVE_SPELLS` array is a hardcoded allowlist, a deliberate choice over a JSON field, since offensive status is a game-rule concern, not a spell property.

### 5. Reagent format polymorphism
The JSON reagent field supports three formats:
- A string with quantity prefix: `"2 Dragon Scale"`
- A plain string (quantity defaults to 1): `"Eye of Newt"`
- An object: `{ "nome": "Dragon Scale", "quantita": 2 }`

The parser handles all three with a single block. This was a defensive design decision to accommodate real-world data inconsistencies in the JSON without needing to normalize the source file.

### 6. localStorage for offline persistence
All presets are stored under the key `grimorio_presets` in `localStorage`. Presets store only spell **names** (not full spell objects), so if the JSON is updated, loading a preset re-hydrates spells from the current data. This prevents stale preset data while keeping the storage footprint minimal.

### 7. Reused modal for three distinct UX patterns
A single `<div id="modal">` handles confirm dialogs, info messages, and custom prompt inputs. The modal is reconfigured at runtime by `showConfirm()`, `showMessage()`, and `showPromptCustom()`. This avoids duplicating DOM structure, but requires careful state cleanup (e.g. resetting `okBtn.textContent` and `cancelBtn.style.display` after an info message).

---

## Code Walkthrough

For a developer approaching this codebase for the first time:

1. **Start at `caricaIncantesimi()`**, this is the application entry point (`window.onload`). It fetches the JSON, calls `buildSphereFilter()` and `attachListeners()`, then falls through to `init()`.

2. **Understand the state model**, three mutable variables drive everything:
   - `DATA[]`, immutable after load; the full spell catalogue
   - `selected[]`, the current grimoire contents; mutated by add/remove/load
   - `presets{}`, persisted configurations; mirrored to localStorage on every write

3. **Follow `updateUI()`**, called after every state change, it orchestrates all renders in order: selected list → reagent summary → memory bar → power level → save button state → sphere distribution.

4. **Read `calcolaLivelloPotere()`**, the most rule-dense function. The opposition matrix `OPPOSITIONS` is an adjacency-list representation. For `n >= 3` spheres, the function does an O(n²) pairwise check, acceptable given that a wizard can realistically hold at most 10–15 distinct spheres.

5. **Inspect `renderReagentSummary()`**, the most complex render function. Pay attention to how the `isOffensive` flag short-circuits the priority bucketing.

---

## Modification Guide

### Adding new spells
Edit `incantesimi.json`. Each entry must follow this schema:

```json
{
  "nome": "Fireball",
  "sfera": "Fuoco",
  "memorizzazione": 10,
  "studia": "Launches a ball of fire at the target.",
  "reagenti": ["2 Sulfur", "1 Bat Wing"]
}
```

### Adding a new magical sphere
1. Add the sphere and its oppositions to the `OPPOSITIONS` object.
2. Add a hex color to `SPHERE_COLORS`.
3. The `buildSphereFilter()` function will pick it up automatically from the JSON data.

### Changing the memory cap
Change the `MAX_MEMORY` constant at the top of the script. The UI is driven entirely by this value.

### Marking a spell as offensive
Add its `nome` to the `OFFENSIVE_SPELLS` array. This triggers the ×3 reagent multiplier and the "Massima" priority label.

### Adding a "Most Used" curated list entry
Add the spell's `nome` to the `MUST_HAVE` array. It will then appear under the "⭐ Più utilizzati" filter.

---

## Debugging & Problem Solving

### "Spells not loading" on first open
The JSON is fetched from an absolute URL (`zeth.altervista.org`). If running locally, this will fail due to CORS. Fix: serve `incantesimi.json` locally and update the fetch URL, or use a relative path if served from the same origin.

### Preset loads with fewer spells than saved
`loadPreset()` resolves spell names against the current `spells[]`. If a spell was renamed or removed from the JSON after the preset was saved, the lookup silently skips it. This is acceptable data-migration behaviour, but there is no warning to the user when spells are missing from a loaded preset. A future fix could compare `p.incantesimi.length` against `newSelected.length` and notify the user.

### Memory bar shows overflow (> 120) but save is still blocked
The save button is disabled whenever `totalMemoryUsed() > MAX_MEMORY`. The bar can visually exceed 100% (it uses `Math.min(100, pct)` for the visual width, so it caps at full), but turns red to signal the overflow state. Spells cannot be added once the cap is reached, the check in `addSpellToGrimoire()` prevents it.

### Modal state leak
If `showMessage()` is called and the user closes it, `cancelBtn.style.display` is reset in a `setTimeout` callback. If a second modal is opened before the 300ms transition completes, the cancel button may remain hidden. A more robust fix would reset all modal state unconditionally at the start of each `show*` function rather than in the close callback.

### XSS surface in `showMessage()`
`showMessage()` sets `innerHTML` directly with `sp.studia` content from the JSON. If the JSON were tampered with, this could execute arbitrary HTML. `showConfirm()` uses `textContent` and is safe. The attack surface is low (self-hosted JSON), but a sanitizer pass on `studia` fields would be the proper fix.

---

## Limitations & Future Improvements

| Area | Current State | Improvement |
|---|---|---|
| **Data source** | Single remote JSON, no versioning | Add a version field to the JSON; warn on preset/data version mismatch |
| **Spell duplicates** | Blocked by name lookup | The current model assumes spell names are unique keys, a UUID field would be more robust |
| **Mobile UX** | Responsive but not optimized for touch | Swipe-to-remove on selected items; larger tap targets |
| **Missing spell warning** | Silent skip on preset load | Show a diff of missing spells when loading an outdated preset |
| **Modal state** | Shared single modal with manual cleanup | A proper modal stack or a lightweight dialog component |
| **Reagent format** | Polymorphic parser handles 3 formats | Normalize the JSON to one format to reduce parser complexity |
| **No spell sorting** | List order mirrors JSON order | Allow sorting by name, sphere, or memory cost |
| **localStorage quota** | No handling of `QuotaExceededError` | Wrap `localStorage.setItem` in try/catch with a user-facing message |
| **Offline support** | Fails silently if JSON fetch fails | Bundle JSON inline or use a Service Worker for true offline support |

---

*Built with care for a game world. November 2, 2025.*
