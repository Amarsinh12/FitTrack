# Food Counter Page — Design

## Purpose

The site currently has a single page (`index.html`): a 7-day bodyweight workout
plan with a fixed diet plan, where checking off pre-set meals tallies calories
eaten and protein toward daily targets shown in a bottom tracker bar.

This adds a second page for free-form food logging — for meals/snacks outside
the fixed plan — with a calorie counter, protein counter, and full macro
breakdown (carbs, fat, fiber) available behind a "view more" toggle. The
original plan page becomes the "Home" page; the new page is "Food Counter".
The two pages are independent: nothing entered on the Counter page affects
Home's meal-plan tracker, and vice versa.

## Architecture

- **`css/styles.css`** (new): the existing `<style>` block currently inline in
  `index.html` is moved here verbatim — no visual changes to Home. Both pages
  link to it.
- **`index.html`** (existing, minor edit): drop the inline `<style>` block in
  favor of the extracted stylesheet; add a small top nav (`Home | Food
  Counter`) near the dark header. All existing markup, tracker logic, and
  meal-plan data are untouched.
- **`counter.html`** (new): self-contained page (its own inline food-database
  array and `<script>` tracker logic, same pattern as Home's script), linking
  the shared stylesheet. Same top nav, pointing back to Home.

No build step, no frameworks — matches the site's existing plain
HTML/CSS/JS, zero-dependency style.

## Counter page components

**Header** — dark hero block matching Home's style: eyebrow + "Food Counter"
title + today's date as subtitle.

**Add food** — two entry paths feeding the same log:
- *Quick-add*: a `<select>`/searchable dropdown of ~40 common foods (the
  plan's own staples — chapati, bhakri, dal, sabzi, curd, buttermilk, roasted
  chana, whey, sprouts usal, brown bread, banana chips, toned milk — plus
  generic staples: rice, roti, egg, chicken breast, banana, oats, paneer,
  peanut butter, apple, almonds) with a quantity multiplier input (default 1)
  and an Add button. Each entry has per-serving calories/protein/carbs/fat/fiber.
- *Custom entry*: a small inline form — name, calories, protein, carbs, fat,
  fiber (all per serving, numeric, blank/NaN treated as 0) — plus quantity,
  and an Add button.

**Today's log** — list of entries added today (persisted, see below), each
row showing the food name (× quantity if >1) and its calorie/protein figures,
with a small "×" remove button per row.

**Summary bar** — fixed bottom bar, visually matching Home's `.bar`:
- Big numbers up front for **Calories** (`x / 2,023 kcal`) and **Protein**
  (`x / 100 g`), with the same fill-meter treatment as Home.
- A **"View more ▾"** toggle that expands a row showing **Carbs (g)**, **Fat
  (g)**, and **Fiber (g)** totals for the day (no fixed targets for these
  three — running totals only).
- **Reset** button clears today's log (mirrors Home's Reset behavior).

## Data flow & persistence

- State: `{entries: [{name, kcal, p, c, f, fiber, qty}, ...]}`.
- Key: `wsbp-counter-<YYYY-MM-DD>` in `localStorage` — separate from Home's
  `wsbp-<date>` key, so the two trackers never mix. Same date-keyed pattern
  Home already uses, so state naturally resets each new day.
- On load: restore today's entries from `localStorage`, render the log list,
  recompute and render all five running totals.
- Add (quick or custom): compute `value * qty` per macro, push entry, re-save,
  re-render log + totals.
- Remove: splice entry out by index, re-save, re-render.
- Reset: clear the array (and the stored key), re-render.

## Error handling

- Numeric inputs (custom entry, quantity) that are blank or non-numeric are
  treated as `0` (quantity defaults to `1` instead), matching the tolerant
  `parseFloat(...)||0` pattern already used in Home's script — no blocking
  validation, no alerts.
- Corrupt/missing `localStorage` data is treated as an empty log (same
  try/catch-and-ignore pattern Home already uses).

## Testing (manual — no test framework in this project)

- Quick-add a few foods with quantity 1 and >1; confirm log rows and all five
  totals (including the hidden "view more" ones) are correct.
- Add a custom food; confirm it behaves identically to a quick-add entry.
- Remove an entry; confirm totals recompute correctly.
- Reload the page; confirm the log and totals persist for the same day.
- Reset; confirm the log empties and totals zero out.
- Click "View more"; confirm carbs/fat/fiber row expands/collapses.
- Navigate Home → Counter → Home; confirm nav works both ways and Home's own
  meal-plan tracker/localStorage is unaffected.
- Load `index.html` after the CSS extraction and confirm it is visually
  identical to before (same fonts, colors, layout, bottom bar).
