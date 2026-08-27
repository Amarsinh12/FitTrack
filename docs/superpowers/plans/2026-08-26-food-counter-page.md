# Food Counter Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the current single-page site into two pages — `index.html` as
"Home" (unchanged 7-day workout/meal plan) and a new `counter.html` ("Food
Counter") for free-form logging of calories, protein, carbs, fat, and fiber,
independent of Home's fixed meal-plan tracker.

**Architecture:** Plain static HTML/CSS/JS, no build step, no frameworks —
matches the existing site exactly. The CSS currently inline in `index.html`
is extracted verbatim into `css/styles.css` so both pages share one
stylesheet without duplicating ~230 lines of design tokens. `counter.html` is
a new self-contained page (own inline food-database array + tracker script,
same pattern as Home's existing script) linking that shared stylesheet. A
small top nav (`Home | Food Counter`) is added to both pages.

**Tech Stack:** HTML5, CSS3 (custom properties), vanilla ES5-style JS
(matches the existing code style — `var`, `function`, no arrow functions/
`let`/`const`, IIFE-wrapped), `localStorage` for persistence. No test
runner in this project — verification is manual, in-browser.

## Global Constraints

- No build tools, no npm packages, no frameworks — everything is static
  files opened directly in a browser.
- Match the existing code style in `index.html`: ES5 function syntax
  (`function(){}`, `var`), no template literals, no arrow functions.
- Match the existing visual design system exactly: reuse the CSS custom
  properties (`--paper`, `--card`, `--ink`, `--ink2`, `--mute`, `--line`,
  `--yellow`, `--cobalt`, `--disp`, `--body`) and existing component classes
  (`.top`, `.wrap`, `.sec`, `.bar`, `.rs`, `.tag`) wherever a new component
  overlaps with an existing one, rather than inventing parallel styles.
- Counter page's daily totals must use `localStorage` key
  `wsbp-counter-<YYYY-MM-DD>` (date via `new Date().toISOString().slice(0,10)`)
  — distinct from Home's existing `wsbp-<YYYY-MM-DD>` key — so the two
  trackers never interact.
- Numeric parsing anywhere in new code follows the existing tolerant pattern
  already used in Home's script: `parseFloat(x)||0` — never throw or alert
  on bad input.
- `index.html`'s existing markup, meal-plan data, and tracker `<script>`
  logic must not change in behavior — only the `<style>` block is removed
  (replaced by a `<link>`) and a small nav is added.

---

### Task 1: Extract shared stylesheet

**Files:**
- Create: `css/styles.css`
- Modify: `index.html:15-244` (replace inline `<style>...</style>` block)

**Interfaces:**
- Produces: `css/styles.css`, a stylesheet containing every CSS rule
  currently inline in `index.html`, verbatim, in the same order. Later tasks
  append new rules to the end of this file.

- [ ] **Step 1: Copy the inline stylesheet out verbatim**

Run this to extract exactly the current `<style>` block's contents (lines
16–243, i.e. everything between the `<style>` and `</style>` tags) into the
new file:

```bash
mkdir -p css
sed -n '16,243p' index.html > css/styles.css
```

- [ ] **Step 2: Verify the extracted file**

Run: `wc -l css/styles.css`
Expected: `228 css/styles.css` (228 lines — matches lines 16–243 inclusive).

Spot check the first and last lines:

Run: `head -3 css/styles.css && echo --- && tail -3 css/styles.css`
Expected first line: `:root{`
Expected last non-blank line before EOF: the `#d7:focus-visible ~ .wrap label[for="d7"]{outline:3px solid var(--cobalt);outline-offset:2px}` rule.

- [ ] **Step 3: Replace the inline block in `index.html` with a link tag**

Open `index.html`. Delete everything from the `<style>` line through the
matching `</style>` line (inclusive) and replace it with:

```html
<link rel="stylesheet" href="css/styles.css">
```

This single line goes in the exact position the old `<style>` block
occupied (right after the Google Fonts `<link>` and before `</head>`).

- [ ] **Step 4: Verify visual parity**

Open `index.html` directly in a browser (double-click the file, or run a
local static server if you have one). Confirm:
- The dark header, yellow accents, day-rail, meal cards, and bottom tracker
  bar all look identical to before the change.
- No unstyled/plain-HTML flash — if the page looks unstyled, the `href`
  path is wrong (it must be relative to `index.html`, i.e. `css/styles.css`
  since the file lives in a `css/` subfolder next to `index.html`).
- Open the browser console (F12) and confirm there are no 404s for
  `styles.css`.

- [ ] **Step 5: Commit**

```bash
git add css/styles.css index.html
git commit -m "Extract inline stylesheet to css/styles.css"
```

---

### Task 2: Add site navigation to Home

**Files:**
- Modify: `index.html` (add nav markup inside the `.top` header block)
- Modify: `css/styles.css` (append nav styles)

**Interfaces:**
- Consumes: `css/styles.css` from Task 1.
- Produces: a reusable `.sitenav` component (markup pattern + CSS class)
  that Task 3 copies into `counter.html` with the `active` link swapped.

- [ ] **Step 1: Add the nav styles**

Append to the end of `css/styles.css`:

```css
.sitenav{display:flex;gap:16px;margin-bottom:14px}
.sitenav a{font-family:var(--disp);font-size:12px;letter-spacing:.14em;
           text-transform:uppercase;font-weight:600;color:#9AA5B1;
           text-decoration:none;padding:4px 0;border-bottom:2px solid transparent}
.sitenav a:hover{color:#fff}
.sitenav a.active{color:var(--yellow);border-color:var(--yellow)}
```

- [ ] **Step 2: Add the nav markup to `index.html`**

Find this block near the top of `<body>`:

```html
  <div class="top"><div class="wrap">
    <p class="eyebrow">Full body &middot; 7-day cycle</p>
```

Insert a `<nav>` line immediately after `<div class="top"><div class="wrap">`
and before the `<p class="eyebrow">` line, so it reads:

```html
  <div class="top"><div class="wrap">
    <nav class="sitenav"><a href="index.html" class="active">Home</a><a href="counter.html">Food Counter</a></nav>
    <p class="eyebrow">Full body &middot; 7-day cycle</p>
```

- [ ] **Step 3: Verify**

Open `index.html` in a browser. Confirm a small "HOME | FOOD COUNTER" nav
row appears at the top of the dark header, above "Full body · 7-day cycle",
with "Home" underlined in yellow. Clicking "Food Counter" will 404 until
Task 3 — that's expected at this point.

- [ ] **Step 4: Commit**

```bash
git add index.html css/styles.css
git commit -m "Add site nav to Home page"
```

---

### Task 3: Create the Counter page skeleton

**Files:**
- Create: `counter.html`
- Modify: `css/styles.css` (append counter-page component styles)

**Interfaces:**
- Consumes: `css/styles.css` (Tasks 1–2), `.sitenav` pattern (Task 2).
- Produces: `counter.html` with element IDs that Task 4/5/6 scripts bind to:
  `#cdate`, `#qfood`, `#qqty`, `#qadd`, `#cname`, `#ckcal`, `#cprot`,
  `#ccarb`, `#cfat`, `#cfiber`, `#cqty`, `#cadd`, `#logl`, `#logempty`,
  `#tk`, `#tp`, `#tc`, `#tf`, `#tfib`, `#tfill`, `#more`, `#morerow`,
  `#reset`. No `<script>` behavior yet — this task is markup + CSS only.

- [ ] **Step 1: Append counter-page component styles**

Append to the end of `css/styles.css`:

```css
.addrow{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.addrow select{flex:1;min-width:180px}
.addrow input[type=number]{width:70px}
.customgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:8px}
select,input[type=text],input[type=number]{
  font-family:var(--body);font-size:14px;padding:9px 10px;border:1px solid var(--line);
  border-radius:3px;background:var(--card);color:var(--ink);width:100%
}
.rs.dark{background:var(--ink);color:#fff;border-color:var(--ink)}
.rs.dark:hover{border-color:var(--yellow);color:var(--yellow)}
.logl{list-style:none;margin-top:4px}
.logl li{display:flex;align-items:center;background:var(--card);border:1px solid var(--line);
         border-radius:3px;padding:9px 12px;margin-bottom:6px;font-size:13px}
.logl li .ln{flex:1;font-weight:600}
.logl li .lm{color:var(--mute);font-size:11.5px;margin-left:8px;white-space:nowrap}
.logl li .lx{margin-left:10px;background:none;border:none;color:var(--mute);
              font-size:16px;cursor:pointer;line-height:1;padding:2px 6px}
.logl li .lx:hover{color:#c0392b}
.mute{font-size:12.5px;color:var(--mute)}
.more-row{margin-top:8px;padding-top:8px;border-top:1px dashed #333C48}
```

- [ ] **Step 2: Create `counter.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#131820">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Food Counter">
<meta name="description" content="Daily calorie, protein, carb, fat and fiber counter.">
<title>Food Counter</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700&amp;family=Inter:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/styles.css">
</head>
<body>

<div class="top"><div class="wrap">
  <nav class="sitenav"><a href="index.html">Home</a><a href="counter.html" class="active">Food Counter</a></nav>
  <p class="eyebrow">Daily intake &middot; free logging</p>
  <h1>Food<br><em>Counter</em></h1>
  <div class="meta"><span class="tag" id="cdate">Today</span></div>
</div></div>

<div class="wrap">
  <div class="sec">
    <p class="h">Quick add</p>
    <div class="addrow">
      <select id="qfood"></select>
      <input type="number" id="qqty" value="1" min="0" step="0.5" aria-label="Quantity">
      <button type="button" class="rs dark" id="qadd">Add</button>
    </div>
  </div>

  <div class="sec">
    <p class="h">Custom food</p>
    <div class="customgrid">
      <input type="text" id="cname" placeholder="Food name">
      <input type="number" id="ckcal" placeholder="kcal">
      <input type="number" id="cprot" placeholder="Protein g">
      <input type="number" id="ccarb" placeholder="Carbs g">
      <input type="number" id="cfat" placeholder="Fat g">
      <input type="number" id="cfiber" placeholder="Fiber g">
      <input type="number" id="cqty" placeholder="Qty" value="1" min="0" step="0.5">
      <button type="button" class="rs dark" id="cadd">Add</button>
    </div>
  </div>

  <div class="sec">
    <p class="h">Today's log</p>
    <ul class="logl" id="logl"></ul>
    <p class="mute" id="logempty">Nothing logged yet today.</p>
  </div>
</div>

<div class="bar">
  <div class="in">
    <div><p class="big" id="tk">0<small> / 2,023 kcal</small></p><p class="lbl">Eaten</p></div>
    <div class="col"><p class="v" id="tp">0<small> / 100 g</small></p><p class="lbl">Protein</p></div>
    <div class="meter"><i id="tfill"></i></div>
    <button type="button" class="rs" id="more">View more &#9662;</button>
    <button type="button" class="rs" id="reset">Reset</button>
  </div>
  <div class="in more-row" id="morerow" style="display:none">
    <div class="col"><p class="v" id="tc">0<small> g</small></p><p class="lbl">Carbs</p></div>
    <div class="col"><p class="v" id="tf">0<small> g</small></p><p class="lbl">Fat</p></div>
    <div class="col"><p class="v" id="tfib">0<small> g</small></p><p class="lbl">Fiber</p></div>
  </div>
</div>

<script>
</script>
</body>
</html>
```

- [ ] **Step 3: Verify the skeleton renders**

Open `counter.html` in a browser. Confirm:
- Dark header reads "FOOD COUNTER" nav with "Food Counter" underlined in
  yellow, "Home" clickable and takes you back to `index.html`.
- "Quick add" section shows an empty dropdown, a quantity box, and an Add
  button.
- "Custom food" section shows seven inputs in a grid and an Add button.
- "Today's log" shows just the "Nothing logged yet today." line.
- Bottom bar shows "0 / 2,023 kcal" and "0 / 100 g" with a "View more ▾"
  and "Reset" button. Buttons don't do anything yet — expected, no JS yet.

- [ ] **Step 4: Commit**

```bash
git add counter.html css/styles.css
git commit -m "Add Food Counter page skeleton"
```

---

### Task 4: Custom-food logging engine (state, persistence, log rendering, totals, reset)

**Files:**
- Modify: `counter.html` (fill in the empty `<script>` block)

**Interfaces:**
- Consumes: element IDs from Task 3 (`#cname`, `#ckcal`, `#cprot`,
  `#ccarb`, `#cfat`, `#cfiber`, `#cqty`, `#cadd`, `#logl`, `#logempty`,
  `#tk`, `#tp`, `#tc`, `#tf`, `#tfib`, `#tfill`, `#reset`, `#cdate`).
- Produces (for Task 5 to call): `addEntry(name, kcal, p, c, f, fi, qty)` —
  pushes one log entry (each macro multiplied by `qty`, defaulting to `1`),
  saves to `localStorage`, and re-renders the log + totals. Also produces
  the module-scope `state` object (`{entries:[...]}`, each entry
  `{name, qty, kcal, p, c, f, fi}`) and `render()`.

- [ ] **Step 1: Write the script**

Replace the empty `<script></script>` in `counter.html` with:

```html
<script>
(function(){
  function all(sel,ctx){return [].slice.call((ctx||document).querySelectorAll(sel));}
  function id(x){return document.getElementById(x);}
  function today(){return new Date().toISOString().slice(0,10);}
  var KEY="wsbp-counter-"+today();

  var state={entries:[]};

  function save(){try{localStorage.setItem(KEY,JSON.stringify(state));}catch(e){}}
  function restore(){
    var raw;try{raw=localStorage.getItem(KEY);}catch(e){}
    if(!raw)return;
    try{state=JSON.parse(raw)||{entries:[]};}catch(e){state={entries:[]};}
    if(!state.entries)state.entries=[];
  }

  function totals(){
    var t={k:0,p:0,c:0,f:0,fi:0};
    state.entries.forEach(function(en){
      t.k+=en.kcal;t.p+=en.p;t.c+=en.c;t.f+=en.f;t.fi+=en.fi;
    });
    return t;
  }

  function renderLog(){
    var ul=id('logl');
    ul.innerHTML='';
    state.entries.forEach(function(en,i){
      var li=document.createElement('li');
      var qtxt=(en.qty&&en.qty!==1)?(' ×'+en.qty):'';
      li.innerHTML='<span class="ln">'+en.name+qtxt+'</span>'+
        '<span class="lm">'+Math.round(en.kcal)+' kcal &middot; '+Math.round(en.p)+'g P</span>'+
        '<button type="button" class="lx" data-i="'+i+'">×</button>';
      ul.appendChild(li);
    });
    id('logempty').style.display=state.entries.length?'none':'block';
  }

  function renderTotals(){
    var t=totals();
    id('tk').firstChild.nodeValue=Math.round(t.k);
    id('tp').firstChild.nodeValue=Math.round(t.p);
    id('tc').firstChild.nodeValue=Math.round(t.c);
    id('tf').firstChild.nodeValue=Math.round(t.f);
    id('tfib').firstChild.nodeValue=Math.round(t.fi);
    id('tfill').style.width=Math.min(100,Math.round(t.k/2023*100))+'%';
  }

  function render(){renderLog();renderTotals();}

  function addEntry(name,kcal,p,c,f,fi,qty){
    qty=parseFloat(qty);
    if(isNaN(qty))qty=1;
    state.entries.push({
      name:name,qty:qty,
      kcal:(parseFloat(kcal)||0)*qty,
      p:(parseFloat(p)||0)*qty,
      c:(parseFloat(c)||0)*qty,
      f:(parseFloat(f)||0)*qty,
      fi:(parseFloat(fi)||0)*qty
    });
    save();render();
  }

  id('cadd').onclick=function(){
    var name=id('cname').value.trim();
    if(!name)return;
    addEntry(name,id('ckcal').value,id('cprot').value,id('ccarb').value,
              id('cfat').value,id('cfiber').value,id('cqty').value);
    id('cname').value='';id('ckcal').value='';id('cprot').value='';
    id('ccarb').value='';id('cfat').value='';id('cfiber').value='';
    id('cqty').value='1';
  };

  document.addEventListener('click',function(e){
    var t=e.target;
    if(t&&t.nodeType===1&&(' '+t.className+' ').indexOf(' lx ')>-1){
      var i=parseInt(t.getAttribute('data-i'),10);
      state.entries.splice(i,1);
      save();render();
    }
  },false);

  id('reset').onclick=function(){
    state={entries:[]};
    save();render();
  };

  var dt=new Date();
  id('cdate').textContent=dt.toLocaleDateString(undefined,{weekday:'long',month:'short',day:'numeric'});

  restore();
  render();
})();
</script>
```

- [ ] **Step 2: Manually verify custom-entry logging**

Open `counter.html` in a browser (hard refresh to clear cache).

1. In "Custom food", enter Name=`Test Snack`, kcal=`200`, Protein=`10`,
   Carbs=`20`, Fat=`5`, Fiber=`2`, Qty=`1`. Click Add.
   Expected: a log row "Test Snack — 200 kcal · 10g P" appears; the "Eaten"
   number becomes `200`, "Protein" becomes `10`; "Nothing logged yet
   today." disappears.
2. Add a second entry with Qty=`2` and kcal=`100`.
   Expected: log shows "× 2" next to the name, and totals add another 200
   kcal (total 400).
3. Click the "×" on the first entry.
   Expected: it disappears from the log and totals drop back down
   accordingly.
4. Reload the page.
   Expected: the remaining entry and totals are still there (persisted).
5. Click "Reset".
   Expected: log empties, totals return to 0, "Nothing logged yet today."
   reappears.
6. Open the browser console — confirm no errors during any of the above.

- [ ] **Step 3: Commit**

```bash
git add counter.html
git commit -m "Add custom-food logging engine to Counter page"
```

---

### Task 5: Quick-add food database

**Files:**
- Modify: `counter.html` (add `FOODS` array + dropdown population + wiring,
  inside the existing IIFE from Task 4)

**Interfaces:**
- Consumes: `addEntry(...)` and `id(...)` from Task 4 (same `<script>`
  block/IIFE — no new globals needed).
- Produces: populated `#qfood` `<select>`; no new IDs for later tasks.

- [ ] **Step 1: Add the food database and quick-add wiring**

Inside the same IIFE in `counter.html`'s `<script>`, add the `FOODS` array
right after the `var state={entries:[]};` line:

```js
  var FOODS=[
    {n:"Chapati, 1",k:104,p:3,c:18,f:2,fi:2},
    {n:"Bhakri (jowar), 1",k:150,p:4,c:27,f:2,fi:3},
    {n:"Roti (wheat), 1",k:104,p:3,c:18,f:2,fi:2},
    {n:"Dal, 1 katori",k:120,p:7,c:18,f:2,fi:4},
    {n:"Sabzi, 1 katori (low oil)",k:90,p:3,c:10,f:4,fi:3},
    {n:"Mixed vegetable curry, 1 katori",k:100,p:3,c:12,f:4,fi:3},
    {n:"Curd, 1 bowl (200 g)",k:120,p:7,c:9,f:6,fi:0},
    {n:"Greek yogurt, 100 g",k:60,p:10,c:4,f:0,fi:0},
    {n:"Buttermilk, 1 glass (300 ml)",k:45,p:3,c:4,f:1,fi:0},
    {n:"Milk, toned, 250 ml",k:125,p:8,c:11,f:6,fi:0},
    {n:"Amul Toned milk, 200 ml",k:100,p:6,c:9,f:5,fi:0},
    {n:"Roasted chana, 30 g",k:120,p:7,c:17,f:2,fi:5},
    {n:"Whey protein, 1 scoop (30 g)",k:120,p:24,c:3,f:1,fi:0},
    {n:"Sprouts usal, 1 bowl",k:130,p:8,c:18,f:3,fi:5},
    {n:"Sprouted moong, 1 bowl",k:105,p:8,c:16,f:1,fi:6},
    {n:"Brown bread, 1 slice",k:80,p:3,c:14,f:1,fi:2},
    {n:"Toast with butter, 2 slices",k:180,p:5,c:24,f:7,fi:2},
    {n:"Banana chips, 30 g",k:160,p:1,c:17,f:10,fi:2},
    {n:"Tea, 1 sugar",k:40,p:1,c:6,f:1,fi:0},
    {n:"Black coffee, no sugar",k:5,p:0,c:1,f:0,fi:0},
    {n:"Boiled rice, 1 katori",k:150,p:3,c:33,f:0,fi:1},
    {n:"Poha, 1 bowl",k:180,p:4,c:30,f:5,fi:2},
    {n:"Upma, 1 bowl",k:200,p:5,c:28,f:7,fi:2},
    {n:"Idli, 2 pcs",k:78,p:3,c:16,f:0,fi:1},
    {n:"Dosa, plain, 1",k:133,p:3,c:20,f:4,fi:1},
    {n:"Egg, whole, 1",k:78,p:6,c:1,f:5,fi:0},
    {n:"Egg white, 1",k:17,p:4,c:0,f:0,fi:0},
    {n:"Chicken breast, 100 g",k:165,p:31,c:0,f:4,fi:0},
    {n:"Paneer, 100 g",k:265,p:18,c:6,f:20,fi:0},
    {n:"Banana, 1 medium",k:105,p:1,c:27,f:0,fi:3},
    {n:"Apple, 1 medium",k:95,p:0,c:25,f:0,fi:4},
    {n:"Oats, 40 g dry",k:150,p:5,c:27,f:3,fi:4},
    {n:"Peanut butter, 1 tbsp",k:95,p:4,c:3,f:8,fi:1},
    {n:"Almonds, 10",k:70,p:3,c:2,f:6,fi:1},
    {n:"Walnuts, 5 halves",k:65,p:2,c:1,f:7,fi:1},
    {n:"Sweet potato, 100 g boiled",k:86,p:2,c:20,f:0,fi:3},
    {n:"Ghee, 1 tsp",k:45,p:0,c:0,f:5,fi:0},
    {n:"Salad: onion, cucumber, lemon",k:35,p:1,c:8,f:0,fi:2}
  ];
```

Then add a `populateSelect` function and its call, and the `#qadd` handler.
Add this right after the `addEntry` function definition:

```js
  function populateSelect(){
    var sel=id('qfood');
    FOODS.forEach(function(fd,i){
      var o=document.createElement('option');
      o.value=i;o.textContent=fd.n;
      sel.appendChild(o);
    });
  }

  id('qadd').onclick=function(){
    var fd=FOODS[id('qfood').value];
    if(!fd)return;
    addEntry(fd.n,fd.k,fd.p,fd.c,fd.f,fd.fi,id('qqty').value);
  };
```

Finally, add a call to `populateSelect();` right before the existing
`restore();` call at the bottom of the IIFE, so the load sequence reads:

```js
  populateSelect();
  restore();
  render();
```

- [ ] **Step 2: Manually verify quick-add**

Reload `counter.html`.

1. Confirm the "Quick add" dropdown now lists ~37 foods (Chapati, Dal,
   Chicken breast, Whey protein, etc.), alphabetically as authored.
2. Select "Chicken breast, 100 g", set Qty to `2`, click Add.
   Expected: log row "Chicken breast, 100 g × 2 — 330 kcal · 62g P" and
   totals update to include 330 kcal / 62 g protein.
3. Add a second quick item with Qty left at `1` (default).
   Expected: log row shows no "× 1" suffix (only appears when qty ≠ 1),
   totals accumulate correctly.
4. Remove one of the quick-added entries via "×" — confirm totals drop
   correctly.
5. Reload — confirm quick-added entries persisted same as custom ones.
6. No console errors.

- [ ] **Step 3: Commit**

```bash
git add counter.html
git commit -m "Add quick-add food database to Counter page"
```

---

### Task 6: "View more" macro breakdown + full end-to-end verification

**Files:**
- Modify: `counter.html` (add `#more` toggle handler)

**Interfaces:**
- Consumes: `#more`, `#morerow` from Task 3; `renderTotals()` from Task 4
  (already fills `#tc`/`#tf`/`#tfib` every render — this task only handles
  show/hide of the row that contains them).

- [ ] **Step 1: Add the toggle handler**

Add this right after the `id('reset').onclick=...` block in `counter.html`'s
script:

```js
  id('more').onclick=function(){
    var row=id('morerow');
    var open=row.style.display!=='none';
    row.style.display=open?'none':'flex';
    id('more').firstChild.nodeValue=open?'View more ▾':'View less ▴';
  };
```

- [ ] **Step 2: Verify the toggle**

Reload `counter.html` with a couple of items already logged (from Task 5's
testing, still persisted).

1. Click "View more ▾".
   Expected: a row appears below showing Carbs / Fat / Fiber totals (in
   grams) matching what's actually logged, and the button label flips to
   "View less ▲".
2. Click it again.
   Expected: the row hides and the label reverts to "View more ▾".
3. Add a new custom or quick food while the row is open — confirm the
   carb/fat/fiber numbers update live without needing to re-toggle.

- [ ] **Step 3: Full end-to-end verification (whole feature)**

Walk through the complete spec checklist:

1. Open `index.html`. Confirm it is visually identical to the original
   design (dark hero, day rail, meal cards, bottom bar) — the CSS
   extraction in Task 1 introduced no regressions.
2. Click "Food Counter" in Home's nav — confirm it navigates to
   `counter.html` and "Food Counter" is highlighted yellow in the nav there.
3. Click "Home" from Counter's nav — confirm it navigates back and "Home"
   is highlighted there.
4. On Home, check off a couple of meals/workout pips and confirm Home's own
   bottom-bar totals (Eaten/Protein/Workout) update as before — unaffected
   by anything on the Counter page.
5. Open the browser's Application/Storage panel (or run
   `Object.keys(localStorage)` in the console) and confirm there are two
   separate keys for today: `wsbp-<date>` (Home) and
   `wsbp-counter-<date>` (Counter) — never a shared or merged key.
6. On Counter, click "Reset" — confirm only Counter's log clears; go back
   to Home and confirm its checkboxes are untouched.

- [ ] **Step 4: Commit**

```bash
git add counter.html
git commit -m "Add view-more macro breakdown to Counter page"
```
