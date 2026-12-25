---
paths:
  - "data.js"
---

# Food Database Schema

Each item in `DB`:
```js
{ id, name, prep, p, c, f, fib, cal, tags[], unitG?, unitLabel?, plural?, maxDay?, maxMeal?, isEgg?, halfLabel? }
```

`p` = protein g/100g, `c` = carbs g/100g, `f` = fat g/100g, `fib` = fiber g/100g, `cal` = kcal/100g.
All numeric fields (`p`, `c`, `f`, `fib`, `cal`) are **per 100g** — never per serving.
`fib` values are approximate (USDA-based). `mkItem()` reads `f.fib || 0`, so a missing `fib` is treated as 0.

## Product Images

Each generic food has an image at `images/<id>.jpg`. The path is **derived from `id` automatically** in `renderMenu()` (`it.f.img || 'images/'+id+'.jpg'`) — generic items do NOT carry an `img` field. A missing file is hidden at runtime via the `<img onerror>` handler, so absence is safe.

Images were sourced from Wikimedia Commons (CC-licensed) via the fetch pipeline; `images/manifest.json` records `{ term, sourceTitle, license, artist }` per id for attribution. Search terms are English; ids 98/100 are copies of 97/45.

## Future Schema (prepared, not yet populated)

Optional fields reserved for the sponsorship layer. Absent = generic item; code treats absence as the default:

| Field | Type | Meaning |
|-------|------|---------|
| `img` | string | **Override** for the derived path. Generic items omit it (path comes from id). Branded items set it to a real product photo supplied by the company — never scraped |
| `brand` | string | Company name; absent = generic |
| `tier` | number | Sponsorship priority weight (0/absent = none). Used by the future swap layer as a **tie-breaker only** — never overrides allergy/diet/macro constraints |

The menu algorithm stays brand-agnostic; sponsorship will be a presentation/substitution layer applied after `buildMenu()`.

## Tags

All filtering logic is tag-driven:

| Tag | Meaning |
|-----|---------|
| `meat` | Chicken, beef, turkey |
| `fish` | All fish including tuna |
| `tuna` | Canned tuna — also has `fish`; `maxDay:160` |
| `egg` | Eggs (M/L/XL) — also has `isEgg:true`; `maxDay` varies by size |
| `dairy` | Cottage, yogurt, cheese, milk |
| `grain` | Grains (rice, pasta, oats, quinoa…) |
| `hot_carb` | Carbs served hot — grain or starch |
| `starch` | Starchy vegetables (sweet potato, potato, corn) |
| `bread` | Bread and pita |
| `cracker` | Rice/corn cakes — portion logic via `crackerPortion(g, unitG)`; `unitG` varies (4g or 9g) |
| `breakfast` | Oatmeal — breakfast-only carb |
| `salad` | Can appear standalone OR in composite salad |
| `salad_only` | **Only** inside composite salad — never standalone (lettuce, cabbage, onion) |
| `hot_veg` | Cooked vegetables (broccoli, zucchini…) |
| `veg` | All vegetables |
| `legume` | Lentils, chickpeas, beans, tofu, edamame |
| `fruit` | All fruits |
| `fat` | Healthy fats (avocado, nuts, oil) |
| `oil` | Olive oil (id:86) — added to every salad at **5g (כפית)** |
| `nuts` / `peanuts` / `sesame` / `soy` | Allergen sub-tags |
| `gluten` | Contains gluten (wheat/rye/oats-by-cross-contamination) — excluded for `gluten_free`. Set on: 35,36 (pasta), 37,38 (bread/rye), 39,40 (pita), 44 (bulgur), 41,106 (oats), 107 (granola), 108 (cornflakes), 101 (energy bar). **Not** on rice/quinoa/buckwheat/rice-corn-cakes/starch |
| `supplement` | Protein powder, bars, energy bars — only shown when `supplements` diet selected |

## Key Constraints

- `maxDay` — caps total grams per day (tracked in `used` Map in `buildMenu`)
- `maxMeal` — caps grams per single meal
- `unitG` — snaps serving to nearest multiple; also the minimum serving. For crackers this is the weight per piece (4g or 9g)
- `unitLabel` — human-readable portion description shown in menu (for ONE unit)
- `plural` — Hebrew plural unit label ("תפוחי אדמה בינוניים", "תמרים", "פרוסות"). When present with `unitG`, `mkItem()` snaps the portion to whole units and shows "N {plural}" — **labels never lie about quantity**. Set on breads/pitas (37–40, 109), yogurts (22–24), yellow cheese (26 — unitG now 15 = one slice, `maxMeal:60` = ≤4 slices/meal), unit fruits (75–79, 81, 102–105), starches (47–49). White cheese (25) has no unitLabel anymore — shows real grams
- `multi` — plural for **display only** ("כפיות", "מנות"), for unit foods without `plural` whose portion can be 2 units: `unitAmountLabel()` shows "2 כפיות (20g)". Unlike `plural` it adds no snapping and no `reconcile` lever, so menus do not change. Without `multi`, a portion that is not one unit is shown in grams.
- `isEgg:true` — triggers `eggDisplay(g, unitG, size)` in `mkItem()`; displayed as "חביתה מביצה אחת (L)" etc.
- `halfLabel` — used for cottage cheese half-container display (ids 20–21 only)
- `vegOnly:true` — only allowed for vegan/vegetarian diets (tofu id 56, seitan id 58 — note seitan also carries `gluten`, so GF vegans don't get it). Checked in `allowed()`
- `containsMilk:true` — excluded for vegan/lactose_free (oatmeal-with-milk 106; **whey 96 + casein 98** — milk-derived supplements, so a vegan/lactose user gets plant protein 97 instead; **protein bar 99**). Checked in `allowed()`
- **Hidden-allergen fields** (`containsNuts` / `containsEgg`) — for composite/processed foods whose allergen isn't a food-role tag, so they can't use the bare tag (e.g. `nuts` would route granola into nut slots / `reNuts`). `allowed()` excludes them for the matching allergy alongside the explicit tag: `containsNuts` on **granola 107, energy bar 101, protein bar 99**; `containsEgg` on **schnitzel 3** (breading); `sesame` **tag** is side-effect-free so hummus-spread 52 (contains tahini) just adds it directly. Explicit allergen foods stay tag-based: `nuts` (88/89/90), `sesame` (tahini 91), `peanuts` (PB 92), `soy` (tofu 56/edamame 57).
- `condiment:true` — olive oil (86), tahini (91), peanut butter (92); never standalone, only via `makeSpread` on bread/cracker
- `drink:true` — milk (27); only the cornflakes `milk` slot, never a protein
- `complete:true` — self-contained meal (oatmeal-with-milk 106); its template has no protein slot
- `dip:true` — hummus-spread (52), tahini (91); side dip in hot meals, excluded from legume main/side
- `pita:true` — pitas (39, 40); only used as the carb with a fillable protein (egg/tuna). Dairy/cheese & salad meals use sliced bread only (`_sliced` matcher in `app.js`)
- `gfOnly:true` — gluten-free-only items shown **only when `gluten_free` selected** (mirrors `vegOnly`): GF bread (109), GF pasta (110). Checked in `allowed()`
- `optIn:true` — niche foods that appear **only if the user marked them liked** (`allowed()` excludes them otherwise). Set on: 6,7,8,11,12,13,14 (ground beef, sirloin, salmon, cod, bori, sea bass, tilapia), 57 (edamame), 63 (chard), 80 (watermelon), 83 (grapefruit)

## ID Ranges

| Range | Category |
|-------|----------|
| 2–14 | חלבון מן החי — meat (2–7), fish (8–14) |
| 15–17 | ביצים — M (id:15, 53g), L (id:16, 63g), XL (id:17, 73g) |
| 20–27 | מוצרי חלב |
| 33–46, 106–110 | דגנים — grains/bread/crackers; 41 oatmeal (water), 106 oatmeal (milk), 107 granola, 108 cornflakes, 109 GF bread, 110 GF pasta |
| 47–49 | ירקות עמילניים |
| 50–58 | קטניות (58 = סייטן, vegOnly + gluten) |
| 60–74 | ירקות |
| 75–83, 102–105 | פירות |
| 86–93 | שומנים |
| 96–101 | תוספים |
| 100 | פריכיות אורז קטנות (4g/piece) — in דגנים |

## TREATS (ids 200+)

Separate `TREATS` array (not in `DB` — never shown in the like/avoid grids). Same per-100g schema + `unitG`/`unitLabel`, tag `treat`. Used by the planned-treat picker and the "ate something else" picker. 200 קפה הפוך, 201 קולה זירו, 202 קולה, 203 בירה, 204 חטיף שוקולד, 205 גלידה, 206 משולש פיצה, 207 המבורגר, 208 שווארמה בפיתה, 209 פלאפל בפיתה, 210 קפה הפוך גדול, 211 קפה הפוך (סויה), 212 שוקולד (פס קטן ~70 קל'), 213 קפה שחור (cal:0), 214 נס קפה. **`meal: true`** (207 המבורגר, 208 שווארמה, 209 פלאפל) = a meal-sized treat that replaces a meal (see algorithm.md → Meal-like treats); **`meatTreat: true`** (207, 208) puts it under the kosher 6-hour rule. **`dairyTreat: true`** (206/215/216 פיצה) triggers the kosher note in the slot picker. **`hidden: true`** (215 פיצה 2 משולשים, 216 פיצה 3 משולשים) = not listed as a row; reached via "כמה משולשים?" after picking pizza; same per-100g values as 206, unitG ×2/×3. **`defName` / `around`** (every treat, 13/11/2026) = the name with the definite article and the gendered "around" word ("השווארמה"/"סביבה", "ההמבורגר"/"סביבו") — used only by the treat-day warning (algorithm.md); **a new treat must carry both**. Manual ("ידני") entries use pseudo-id **-1** and serialize by value. (`cal` per-100g; displayed treat kcal = `cal × unitG/100`; treat unitLabels carry volume/weight in parens.)

## Sweet toppings (דבש 111, סילן 112)
DB foods with tag `sweet_topping` + `topping:true` — appear only via the optional sweet-topping slot in breakfast templates (yogurt_bowl/porridge/oats_water), independently (none/honey/silan). Honey (111) is **not vegan** (excluded in `allowed()`); silan (112) is. Olives (93) are now per-unit (`unitG:5`, `plural:"זיתים"`); `recalcSalad`'s `fmtPart` snaps plural foods to "N זיתים".

## Next available IDs: 18–19, 28–32, 59, 113+ (treats: 217+)
