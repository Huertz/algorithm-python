# Homepage Design Spec — algorithm-python

**Date:** 2026-04-07
**Scope:** Homepage (`index.html`) and global design system (first page of the multi-page educational site)

---

## Decisions

| Question | Decision |
|----------|----------|
| Site type | Multi-page (each topic = its own HTML page) |
| Tech stack | Plain HTML + CSS + JS (no build step) |
| Theme | Light |
| Starting point | Homepage first |
| Structure | Separated files (`index.html`, `style.css`, `main.js`) |

---

## File Structure

```
algorithm-python/
├── index.html          # Homepage
├── style.css           # Global styles and CSS variable design system
├── main.js             # Minimal JS (mobile nav toggle only for now)
└── topics/             # Future topic pages
    └── binary-search.html  (placeholder — built later)
```

`style.css` defines CSS variables for the full design system including algorithm visual colors (`--color-active`, `--color-compared`, `--color-sorted`, `--color-edge`). All future topic pages inherit from it.

---

## Homepage Layout

Four sections, top to bottom:

### 1. Header / Nav
- Site name: **"Python Algorithms"**
- Top nav: anchor links to `#foundations`, `#intermediate`, `#advanced`
- No hamburger menu for now — keep it simple

### 2. Hero
- Headline + 1–2 sentence pitch
- Example copy: *"Learn algorithms and data structures in Python — from the very basics to advanced, with visuals and honest guidance on what's worth your time."*
- No animation — clean typography only

### 3. Curriculum Cards
- 3 cards: **Foundations**, **Intermediate**, **Advanced**
- Each card contains:
  - Level name + short description of who it's for
  - Topic list (links to future pages; greyed out until built)
  - Colored level badge (see palette below)
- Card IDs: `#foundations`, `#intermediate`, `#advanced`

### 4. Footer
- Site name + GitHub link
- Minimal — single line

---

## Visual Style

### Typography
- **UI font:** `Inter` (Google Fonts)
- **Code font:** `JetBrains Mono` (Google Fonts)
- Line height: `1.7` for body text
- Max content width: `800px`, centered

### Color Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#FAFAFA` | Page background |
| `--text` | `#1A1A1A` | Body text |
| `--accent` | `#2563EB` | Links, hover states, badges |
| `--card-bg` | `#FFFFFF` | Card background |
| `--card-border` | `#E5E7EB` | 1px card border |
| `--badge-foundations` | `#16A34A` | Green — Level 1 badge |
| `--badge-intermediate` | `#2563EB` | Blue — Level 2 badge |
| `--badge-advanced` | `#7C3AED` | Purple — Level 3 badge |

### Algorithm Visual System (for future topic pages)

| Token | Purpose |
|-------|---------|
| `--color-active` | Currently active element |
| `--color-compared` | Elements being compared |
| `--color-sorted` | Confirmed sorted/visited |
| `--color-edge` | Graph edges / pointers |

### Design Rules
- No gradients
- No heavy shadows (subtle card lift only: `box-shadow: 0 1px 3px rgba(0,0,0,0.08)`)
- No clichéd fonts or purple hero gradients
- Accessible contrast throughout

---

## Curriculum Content (for cards)

### Level 1 — Foundations
*For absolute beginners. High priority — start here.*
- Time/space complexity (Big O)
- Linear vs binary search
- Two pointers, sliding window
- Basic recursion and stacks
- Sorting: bubble/insertion, merge/quick sort
- Structures: lists, stacks, queues, deque, hash map

### Level 2 — Intermediate
*Very useful in interviews and daily coding.*
- Graphs: BFS, DFS, adjacency list
- Binary trees, BST, traversals
- Heap / priority queue (`heapq`)
- Dynamic programming (Fibonacci, knapsack, LCS)
- Union-Find (DSU)
- Greedy: when it works and when it fails

### Level 3 — Advanced
*Learn with a purpose — not required for most roles.*
- Segment trees, Fenwick (BIT)
- Network flows, bipartite matching
- String algorithms (KMP, rolling hash, suffix)
- Basic computational geometry

---

## Out of Scope (this spec)

- Individual topic pages (built separately, each as its own spec)
- `curriculum.json` data layer (deferred — add when 3+ topic pages exist)
- Search or index feature (deferred)
- Dark mode / `prefers-color-scheme` (light only for now)
- Mobile hamburger nav (deferred)
