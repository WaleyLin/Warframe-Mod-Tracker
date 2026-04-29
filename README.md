# Tenno Mod Codex — Warframe Mod Tracker

A browser-based mod acquisition planner for Warframe. Add your builds, paste or screenshot your required mod lists, mark what you already own, and get a ranked priority list showing exactly what to farm first.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Tesseract.js](https://img.shields.io/badge/Tesseract.js-OCR-4A90D9?style=flat)
![No Backend](https://img.shields.io/badge/backend-none-brightgreen?style=flat)

---

## How It Works

1. Enter an item name — Warframe, weapon, companion, Archwing, whatever you're building
2. Add its required mods by **pasting text** (one per line, comma, or semicolon separated) or **dropping a screenshot** — OCR extracts the mod names automatically
3. Repeat for every item in your build list
4. Open the **Arsenal** panel and mark every mod you already own — they disappear from the priority list entirely
5. The **Acquisition Priority** list ranks all remaining mods by how many builds need them — the top entry is what to farm first
6. Hit **✓ I Have This** on any row the moment you acquire a mod and it vanishes from the list

---

## Features

- **Frequency-ranked priority list** — mods needed by more builds rank higher; ties broken alphabetically
- **"I Have This" button** — one click on any priority row marks the mod as owned, pulses a scanner-green confirmation, and removes it from the list
- **Arsenal panel** — dedicated section to manage your full owned-mod collection; owned mods show as crossed-out green chips in each item's build card
- **Dual input modes** — paste a mod list as plain text, or drop a screenshot and let OCR read it
- **OCR with editable preview** — extracted text is shown in an editable field before committing, so you can fix any misreads before they enter the list
- **Ignore system** — mark a mod as unimportant to dim it without removing it; useful for flex slots you don't care about
- **Item ignore** — ignore an entire build (e.g. a weapon you shelved) and all its mods are excluded from priority calculations
- **Merge on re-add** — adding an item that already exists unions the new mods in rather than duplicating the entry
- **Live search** — filter the priority list by mod name in real time
- **Show Owned / Show Ignored toggles** — hidden by default to keep the list clean; reveal them anytime
- **Persistent state** — `localStorage` saves all items, owned mods, and ignored sets across sessions
- **Fully offline** — single HTML file, zero build step, works without internet after initial font and Tesseract.js CDN load
- **Warframe UI aesthetic** — Orokin hex-mesh background, angled `clip-path` panel corners, gold plating accents, scanner-green owned state, Orbitron + Exo 2 typefaces

---

## Usage

```bash
# No install needed — just open the file
open index.html
```

Or drag the file into any browser window. No server, no npm, no setup.

---

## Workflow Example

```
1. Item:  Saryn Prime
   Mods:  Intensify, Continuity, Stretch, Overextended,
          Natural Talent, Blind Rage, Fleeting Expertise, Transient Fortitude

2. Item:  Braton Prime
   Mods:  Serration, Split Chamber, Point Strike, Vital Sense,
          Hellfire, Stormbringer, Rime Rounds, High Voltage

3. Item:  Arca Plasmor
   Mods:  Serration, Split Chamber, Point Strike, Vital Sense,
          Charged Shell, Thermite Rounds, Blaze, Chilling Grasp

→ Arsenal: mark Serration, Split Chamber, Point Strike as owned

→ Priority list now shows:
   #1  Vital Sense        2× (Braton, Arca)
   #2  Hellfire           1×
   #3  Stormbringer       1×
   ... (Serration, Split Chamber, Point Strike gone — already owned)
```

---

## OCR Notes

Screenshot OCR is powered by [Tesseract.js](https://github.com/naptha/tesseract.js) running entirely in the browser — no image is ever uploaded to a server.

**For best results:**
- Use in-game mod selection or Arsenal screenshots with high contrast text
- Detected text appears in an editable box before you confirm — review and clean up misreads there
- If OCR struggles with a particular screenshot, switch to the paste-text tab and type the mod names manually

---

## Tech

| Tech | Usage |
|---|---|
| Vanilla JS | All application logic — no frameworks, no build tools |
| Tesseract.js (CDN) | In-browser OCR via WebAssembly — reads mod names from dropped screenshots |
| CSS custom properties + `clip-path` | Full Orokin-themed design system with angled panel corners |
| `localStorage` | Persisting items, owned mods, and ignored sets across sessions |
| FileReader API | Reading dropped or selected image files for OCR |
| Drag and Drop API | Native drag-and-drop image upload |

---

## Project Structure

```
index.html    # Everything — HTML, CSS, and JS in one file
README.md     # This file
```

Single-file by design. Drop it in a repo, host it on GitHub Pages, or just keep it local. It works anywhere.

---

## What I Built

- **Frequency aggregation engine** — scans all tracked builds, counts per-mod occurrences, produces a live-ranked priority list with tier classification (top 1 / top 25% / top 60% / rest), all recalculated on every state change
- **Owned-mod exclusion system** — two separate sets (`ownedMods`, `ignoredMods`) that independently filter the priority display; owned mods are removed from ranking entirely while ignored mods are dimmed but preserved
- **Animated acquisition flow** — "I Have This" triggers a scanner-green pulse animation on the row before it disappears, giving clear visual feedback without a jarring instant removal
- **In-browser OCR pipeline** — Tesseract.js integration with live progress bar, post-processing to strip noise (pure numbers, non-alpha strings, length outliers), and an editable preview step before data commits
- **Merge-aware item management** — re-adding an existing item by name unions the mod sets rather than duplicating, keeping the dataset clean across multiple input sessions
- **Zero-dependency UI** — Orokin hex-mesh background, angled clip-path geometry on every panel and button, gold gradient accents, and scanner-green owned states using only CSS custom properties and vanilla JS

---

## Known Limitations

- **Single-device only** — `localStorage` does not sync across browsers or devices
- **OCR accuracy depends on image quality** — the editable preview step exists specifically to catch and fix misreads before they enter the list
- **Tesseract.js requires internet on first load** — cached by the browser afterward; paste-text mode works fully offline
- **No Warframe API integration** — mod names are entered manually; the app does not auto-populate from an external database

---

## Possible Future Work

- Integration with [Warframe Market](https://warframe.market/) API to show platinum prices alongside each mod in the priority list
- Import from [Overframe.gg](https://overframe.gg/) build URLs to auto-populate mod lists without manual entry
- Export priority list to CSV or shareable link
- Mod category tags (Damage, Utility, Aura, Stance, etc.) for additional filtering

---

*Built with no frameworks — just HTML, CSS, JavaScript, and Tesseract.js for OCR.*
