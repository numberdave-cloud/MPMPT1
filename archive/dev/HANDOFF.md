# Dinner Engine — handoff

## Session note - 3 Dec 2026 (Stored > Recipe Index tab)

App change (type B), esbuild rebuild + splice. Catalogue untouched at 327, r001 to r327; recipes.json and the
jsx CATALOGUE checked deep-equal before building. Committed archive/dev/dinner-engine.jsx,
archive/meal-planner/index.html and archive/dev/HANDOFF.md together.

### What and why
Dave wanted a browsable index of the whole catalogue. New fifth tab on the Stored page, after Preserves:
"Recipe Index". Four views picked by chips: Number (r001 up), Book, Name (A to Z with letter headers, leading
quote marks ignored) and Ingredient. A search box filters recipes by name, ID or book, or the ingredient list
in Ingredient view. Tapping a recipe expands its ref and full ingredient list (staples greyed), same look as a
preserve task. Read-only: no plan or shop actions from the index.

- Book view: the book is derived from ref by recipeSource(). Page numbers and "(page to confirm)" are stripped;
  web refs (URL or "Site (domain)") group by site through WEB_SOURCE_NAMES, so all RecipeTin Eats web recipes
  sit together, separate from the Tonight book. Books first, then Websites, each A to Z; recipes inside a book
  run by page. A new web domain not in WEB_SOURCE_NAMES shows as the bare domain: add it to the map.
- Ingredient view: every non-staple item name (585 at build). Tap one for its recipes, heaviest use first (Dave
  chose this reading of "sorted by weight"). g, kg, ml, l and litre are summed as grams (ml treated as g);
  other units (cup, can, clove, bare counts) sort after, grouped by unit, biggest count first; unquantified last.
  The amount shows on the right of each row.
- All derived once at module load in RECIPE_INDEX (from CATALOGUE). New state: indexMode, indexQuery, indexOpen,
  indexBook, indexIng (ephemeral, reset on reload).
- The Stored tab pill now scrolls sideways (class de-noscroll, scrollbar hidden) because five tabs overflow a
  phone width.

### Verify on the Galaxy
Fully close and reopen the PWA. Check the Stored tab row swipes sideways to reach Freezer and Recipe Index, and
that the long ingredient list scrolls smoothly.

## Session note - 1 Nov 2026 (Recipe add: r290 Pressure Cooker Pho Ga)

Recipe add (type A), no rebuild (pure data add). Added r290 Pressure Cooker Pho Ga from Serious Eats
(J. Kenji Lopez-Alt, 30-Minute Pressure Cooker Pho Ga); ref holds the seriouseats.com page URL. Dave sent a
share.google link and corrected the source to Serious Eats. Catalogue 289 to 290, r001 to r290; next free r291.
Three copies verified in sync before (289) and after (290), deep-checked.

Decisions:
- serves "4" taken from the "4 servings pho noodles" line; the page prints no explicit serves.
- cookMin 45, derived (page frames it as 30 minutes with multitasking; the full method was not fetchable so
  timings are estimated): char onion/ginger ~7, toast spices ~1, come to pressure ~10, 20 min high pressure,
  release/shred/season ~5. Noodles and garnish prep run concurrently and are not added.
- Ingredient list taken from two agreeing copies (justapinch, copymethat) of the Serious Eats recipe; method
  steps were not in the fetched text, so cook timings are estimates, not transcribed.
- Folds: canola/veg oil -> vegetable oil (staple); pho noodles -> rice noodles; Thai chillies -> bird's eye
  chilli; rock/raw sugar -> raw sugar. Broth + garnish onion summed to onion q3; cilantro (broth bunch +
  garnish) folded to one coriander line. Garnish herbs/chilli/hoisin/sriracha left unquantified (to taste).
- fish sauce 1/4 cup recorded 62.5 ml (metric cup rule). Water (broth) omitted: it is a suppressed staple and
  the exact amount was not in the fetched text, so not invented.
- New vocab item: raw sugar (no existing raw/rock sugar; palm sugar exists but is distinct).
- Seasonal tags use existing keys only (coriander, basil, mint, lime, chilli). No new produce keys; no open
  produce flags from this add.


## Session note - 22 Oct 2026 (Recipe add: r289 Beef Stroganoff Stew, Instant Pot)

Recipe add (type A), no rebuild (pure data add). Added r289 Beef Stroganoff Stew (Instant Pot) from the
RecipeTin Eats website (Slow Cooker Beef Stroganoff Stew, Nagi Maehashi); ref holds the page URL. Catalogue
288 to 289, r001 to r289; next free r290. Three copies verified in sync before (288) and after (289), deep-checked.

Decisions:
- Dave will cook the Instant Pot method, so the record follows the page's IP variant: plain flour dropped,
  3 tbsp cornflour slurry added at the end (page Note 3/5). Name changed from the slow cooker title to say so.
- serves "6-8" as printed. cookMin 75, derived for the IP method (page prints only slow cooker times):
  brown beef in batches ~15, onion/garlic 3, stock to simmer ~5, come to pressure ~10, 40 min high pressure,
  thicken on saute 5. Garlic butter mushrooms run concurrently and are not added.
- Combined across the stew and the mushrooms: salt 2 tsp, black pepper 2 tsp, butter 65 g, garlic 7 cloves.
  Sour cream 1.5 cups recorded as 375 ml. Chives unquantified. Egg noodles removed at Dave's request (serving starch left off).
- New item: beef chuck (no existing chuck name; not folded into gravy beef).

No new produce keys required. No open produce flags from this add.


## Session note - 19 Oct 2026 (Recipe add: r278-r288, 11 HelloFresh recipes)

Recipe add (type A), no rebuild (pure data add). Added 11 HelloFresh AU recipe cards (2018) from Dave's
photos: r278 Cheesy Pesto Hasselback Chicken, r279 Spiced Chicken & Roast Veggie Salad, r280 Chinese Salt
& Pepper Chicken, r281 Chermoula & Garlic Chicken, r282 Aussie Beef Rissoles & Rainbow Fries, r283 Mexican
Beef Enchiladas, r284 Easy Bacon & Mushroom Pie, r285 Pulled Mexican Chicken & Rice Bowl, r286 Greek-Style
Fetta & Oregano Steak, r287 Cheat's Beef Stroganoff, r288 Five-Spice Sesame Beef Tacos. Catalogue 277 to
288, r001 to r288; next free r289. All three copies verified in sync at start (277 each) and after the add
(288 each; id/name/cookMin/ings-count deep-checked identical across recipes.json / jsx CATALOGUE / index.html
ct, and the html ct array eval'd in node). Committed the four files together.

Decisions:
- serves "4" for all (Dave uses the 4-person column). cookMin = Ready-in upper bound from the card, per Dave's
  instruction for this batch (not derived from the steps). r280 and r288 are "quick" (30, 25); the rest "fresh".
- The original screenshot PDF was lost mid-task. Times and several amounts were recovered from HelloFresh's
  archived recipe cards online. The ref (cook book) field holds the HelloFresh recipe-page URL for each of
  r278-r288 (a web link, like the Gourmet Traveller and RecipeTin web refs).
- Quantities: grams where the card prints them, otherwise count plus container word. New units introduced:
  packet, sachet, bag, cube, head. "large/medium packet" recorded as "1 packet" since serves is fixed at 4.
- Name folds: brown onion to onion, mini flour tortillas to tortillas, basil pesto to pesto, garlic aioli to
  aioli, Greek yoghurt to Greek-style yoghurt, fetta to feta, Dijon to dijon mustard, diced bacon to bacon,
  sliced mushrooms to mushrooms, fine breadcrumbs to breadcrumbs, rice wine vinegar to rice vinegar, mixed
  salad leaves to leafy greens, roma tomato to roma tomatoes, chicken thigh to chicken thighs.
- New items (non-produce, no SEASONALITY impact): Aussie spice blend, Mexican Fiesta spice blend, chermoula
  spice blend, taco spice blend, five spice sesame blend, garlic & herb seasoning, pepitas, slaw mix, soffritto
  mix, enchilada sauce, sweetcorn, garlic sauce, light cooking cream, beef strips, slivered almonds, flaked almonds.
- Version notes: for r280, r282, r283 and r285 the archived online card is a later or different printing than
  Dave's 2018 card (swapped protein or veg), so Dave's card amounts were kept and only the time and link were
  taken from the archive. r279 gained a carrot present on the online card (Dave confirmed keep). r280 Ready-in
  was cut off on the photo (ends in 0); set to 30 from the HelloFresh site (Dave confirmed).

No new produce keys required (all produce used are existing SEASONALITY keys). No open produce flags from this add.


## Session note - 19 Oct 2026 (Recipe add: r277 Saganaki with Watermelon & Cucumber Salad)

Recipe add (type A), no rebuild (pure data add). Added r277 Saganaki with Watermelon & Cucumber Salad
from the Gourmet Traveller website (recipe by Jessica Brook). Catalogue 276 to 277, r001 to r277;
next free r278. All three copies verified in sync at session start (recipes.json / jsx CATALOGUE /
index.html ct all 276, identical id-sets). Spliced identical data into all three copies after the r276
object and cross-checked r277 deep-equal across all three. Committed archive/meal-planner/recipes.json,
archive/dev/dinner-engine.jsx, archive/meal-planner/index.html and archive/dev/HANDOFF.md together.

Decisions:
- serves "2" as given. cookMin 7 (quick): active sequential cook only, bake pita 3 min + fry cheese
  2 min each side = 4 min. Prep (10 min) and the site's 5-min "cook" ignored per our raw-cost convention.
- ref stored as "Gourmet Traveller (gourmettraveller.com.au)" (web source, matching r276 Tartiflette style).
- extra-virgin olive-oil kept as its own non-staple line "extra-virgin olive oil" (s:false), matching
  the live catalogue's established convention (41 existing recipes store EVOO separately, never folded
  to the "olive oil" staple), rather than the project doc's fold-to-olive-oil rule. Flag for Dave if he
  would rather fold it.
- baby cucumbers -> "cucumber" (sea:true), baby mint leaves -> "mint" (sea:true, 0.25 cup), red onion ->
  existing item "red onion" (onion is not a seasonal key, sea:false). pita bread, sherry vinegar, sumac,
  honey folded to existing/plain items. kefalograviera cheese stored as its own item (substitutes
  kefalotiri/haloumi noted on the page, not stored).

OPEN PRODUCE FLAG: "watermelon" is not a SEASONALITY key (the keys include "melon" but not watermelon),
so r277's watermelon is stored sea:false, p:"". Candidate to add to SEASONALITY (Victorian watermelon
season is summer, roughly Dec to Mar) in a future type-B chat; decide whether it is its own key or folds
into "melon".


## Session note - 1 Oct 2026 (Task rows: dot and title stay on one line)

UI fix only, no catalogue change (still 276, r001 to r276, all three copies checked in sync before the build).
In taskShell (task and upkeep rows) the dot and title sat in a wrapping flex row, so a long title such as
"Clean front of fridge and cabinets" pushed the dot onto its own line above the text. Now the row does not
wrap: the dot is pinned to the first line of the title (alignItems flex-start, small top margin), the title
wraps within its own column, and the right-hand button (Snooze) sits in a flexShrink:0 wrapper so it never
squeezes or drops. Check on the Galaxy: Upkeep due-now list and To-do rows with long titles.

## Session note - 28 Sep 2026 (r254 serves corrected to 8)

Pure data edit, no esbuild rebuild. r254 Massi's Ossobuco Ragu w/ Pappardelle (DJ's Recipe Book)
serves changed from "4" to "8" after Dave cooked it and confirmed it makes 8 serves. Changed in
archive/meal-planner/recipes.json, archive/dev/dinner-engine.jsx CATALOGUE and the minified catalogue in
archive/meal-planner/index.html, committed together with this note. Catalogue still 276, r001 to r276.

## Session note - 27 Sep 2026 (Home screen icon: knife and fork, installable PWA)

HTML shell only, no esbuild rebuild, catalogue untouched. Committed archive/meal-planner/index.html,
the new manifest and icon files, and this note together.

### What and why
The home screen shortcut showed Chrome's fallback letter "G" with a Chrome badge because the app had
no manifest or icons. Added:
- archive/meal-planner/manifest.webmanifest (name/short_name Kitchen, display standalone,
  start_url and scope "./", background and theme #171210).
- Icons: icon-any-192/512.png, icon-maskable-192/512.png (smaller art inside the safe zone),
  apple-touch-icon.png. Cream (#F3E8DF) knife and fork on #171210.
- Three lines in the index.html head after <title>: manifest link, icon link, apple-touch-icon.
The build splices only between <script> and </script>, so these head lines survive future builds.

### Paths
The app lives under archive/ (archive/meal-planner/, archive/dev/), not meal-planner/ and dev/ as the
project instructions say. Live URL: https://numberdave-cloud.github.io/MPMPT1/archive/meal-planner/

Galaxy: remove the old Kitchen shortcut, open the URL in Chrome, three-dot menu, Install app.

## Session note - 27 Sep 2026 (Freezer: X decrements one box instead of removing the whole item)

App change (type B), esbuild rebuild + splice. Catalogue untouched at 276, r001 to r276; three copies
verified in sync at session start. Base was 965b744126fe. Committed dev/dinner-engine.jsx,
meal-planner/index.html, dev/HANDOFF.md together.

### What and why
The X on a freezer card used to delete the whole item regardless of quantity. Dave stocks multiples
(e.g. 2 boxes of ragu) and wanted X to drop the count by one box, only removing the row when it hits
zero. He also wanted a temporary undo.

- Rewrote removeFreezer(id): reads the item and its qty. If qty > 1, decrements qty by one. If qty is
  1 (or unset), removes the row.
- Undo reuses the app's existing offerTaskUndo toast (the same bottom-centre "... Undo" toast used by
  the to-do and shop actions, 6s auto-dismiss, one level). On a decrement, undo adds the box back; on
  a full removal, undo re-inserts the item at its old index. Toast text: "Removed 1 <name> (<n> left)"
  or "Removed <name>".
- No change to the meal-count eyebrow (still counts rows with qty > 0) or to the shelf grouping.

### Verified
esbuild ESM + IIFE minified clean. Spliced index.html: undo wording present, catalogue names sampled
r001/r151/r276 present, cookMin object-keys 277 (276 recipes + 1 code ref), HTML well-formed, prior
freezer features (By shelf, Longest in, Move to which shelf) intact.

Galaxy: fully close and reopen the PWA. Test on the phone: X on a 2-box item drops it to 1 and shows
the undo toast; X on a 1-box item removes it and undo brings it back.

## Session note - 15 Sep 2026 (Recipe add: r276 Tartiflette)

Recipe add (type A), no rebuild (pure data add). Added r276 Tartiflette from the RecipeTin Eats
website. Catalogue 275 to 276, r001 to r276; next free r277. Spliced identical data into all three
copies (recipes.json / jsx CATALOGUE / index.html ct) after the r275 object, and cross-checked r276
deep-equal across all three. Committed archive/meal-planner/recipes.json, archive/dev/dinner-engine.jsx,
archive/meal-planner/index.html and archive/dev/HANDOFF.md together. Base was c42b585.
Decisions: cheese stored as generic "washed rind cheese" (Reblochon unavailable locally, Dave
confirmed); white wine 3/4 cup stored as 187.5 ml; salt folded to a single staple line; cookMin 56
(fresh). Potato tagged seasonal, onion correctly untagged. No new produce keys, no open flags.

## Session note - 15 Sep 2026 (Shop: split "In season now" into Fruit / Vegetables)

App change (type B), esbuild rebuild + splice. Catalogue untouched at 275, r001 to r275; all three
copies verified in sync at session start (recipes.json / jsx CATALOGUE / index.html ct all 275).
Committed archive/dev/dinner-engine.jsx, archive/meal-planner/index.html, archive/dev/HANDOFF.md
together. Base was 1f0286e.

Path note for the next chat: the live app is under archive/ now (archive/meal-planner/ and
archive/dev/), not the top-level meal-planner/ and dev/ paths the project doc still lists. The
archive/ folder is actively maintained despite the name. Also the first GitHub token in the project
doc is dead (401); the second one works. Worth Dave tidying both in the project instructions.

### What and why
Dave wanted the seasonal buys on the Shop tab to be separable into fruit and vegetables. Added a
toggle inside the "In season now" panel: default is the combined alphabetical list as before; tapping
"Split fruit / veg" regroups the chips under Vegetables then Fruit, and tapping "Combined list" goes
back. Herbs sit under Vegetables per Dave.

- New constant FRUIT_KEYS (a Set) + helper produceKind(k) next to SEASONALITY. Classification is
  culinary, not botanical: tomato, capsicum, chilli, cucumber, eggplant, zucchini, pumpkin and corn
  are vegetables; the four herbs (basil, coriander, mint, dill) are vegetables. Three judgement calls
  Dave signed off: rhubarb -> Fruit, avocado -> Vegetables, chestnut -> Fruit.
- Anything not in FRUIT_KEYS falls through to veg. So if a new produce key is added to SEASONALITY
  later, it lands under Vegetables by default; add it to FRUIT_KEYS if it's a fruit. Keep the two in
  step.
- New state seasonalSplit (default false, ephemeral like seasonalOpen, resets on reload).
- Chip rendering factored into a renderChip helper so combined and split views share identical chips
  (same add/remove behaviour, ember when added).

### Verified
esbuild ESM validate clean; IIFE minified build clean. Spliced index.html: markers "Split fruit / veg"
and "Combined list" present, catalogue ids 275 (r001 to r275) matching recipes.json, names sampled
r001/r138/r275 present, tail after last </script> well-formed.

Galaxy: fully close and reopen the PWA to clear the service worker cache. Test on the phone: open Shop,
expand "In season now", tap the toggle, check Vegetables and Fruit read sensibly and the chips still
add/remove to the list in both views.

## Session note - 6 Sep 2026 (Freezer: move-to-shelf button on each meal)

App change (type B), esbuild rebuild + splice, same session as the shelf-grouping change above.
Catalogue untouched at 275, r001 to r275. Committed dev/dinner-engine.jsx, meal-planner/index.html,
dev/HANDOFF.md together. Base was 664198a (the shelf-grouping commit).

### What and why
Dave wanted to move a meal to a different shelf/drawer without deleting and re-adding it. Added a
move button (ArrowUpDown icon, already imported) on each freezer card, sitting between the add-to-day
(+) and remove (X) buttons. Tapping it opens a "Move to which shelf?" picker with a chip per location;
the current shelf is highlighted; picking one updates the item's loc and closes the picker.

- New state freezerMoveFor (item id whose move picker is open), mirrors freezerPlaceFor.
- New handler moveFreezer(id, loc): setFreezer map, updates loc, closes picker.
- The two pickers are mutually exclusive: opening move closes the day picker and vice versa.
- Lives inside the shared freezerCard helper, so it works in both By shelf and Longest in views. In
  By shelf, moving an item re-homes it into the target shelf's box on the next render.

### Verified
esbuild ESM + IIFE minified builds clean. Spliced index.html: markers "Move to which shelf" and
"move to another shelf" present, catalogue names sampled r001/r138/r275 present, cookMin object-keys
276 (275 recipes + 1 code ref), HTML well-formed.

Galaxy: fully close and reopen the PWA. Test on the phone that the three buttons still fit the card row
without crowding, and that moving a meal in By shelf view drops it into the right box.

## Session note - 6 Sep 2026 (Freezer: group by shelf with borders + "Longest in" sort)

App change (type B), esbuild rebuild + splice. Catalogue untouched at 275, r001 to r275; all three
copies verified in sync at session start (recipes.json / jsx CATALOGUE / index.html ct all 275).
Committed dev/dinner-engine.jsx, meal-planner/index.html, dev/HANDOFF.md together.

### What and why
Dave's Stored > Freezer tab was one flat list sorted by closest-to-past-best. He wanted to see at a
glance where each meal physically sits, and a way to see what's been in there longest.

- Reordered FREEZER_LOCATIONS to match his real freezer top-to-bottom: Shelf 1, Shelf 2, Drawer 1..4.
  Dropped "Low freezer" from the add picker (he never mentioned it). Any existing item still tagged an
  unknown/blank location falls into an "Elsewhere" box at the bottom, so nothing is lost.
- New sort toggle at the top of the Freezer tab: "By shelf" (default) and "Longest in".
  - By shelf: one bordered box per location (background cardEmpty, border C.line, heading = shelf name +
    count), in physical order, only boxes with stock shown. Within each box, oldest first.
  - Longest in: flattens to a single list across the whole freezer, oldest first, each card shows its
    shelf. (Dave confirmed flatten rather than keeping the boxes.)
- Extracted a shared freezerCard(f, showLoc) helper so both views render identical cards; showLoc adds
  the shelf line only in the flat view (redundant under a heading). Added byOldest comparator
  (freezerAge days, descending). freezerSort state defaults to "shelf".

### Verified
esbuild ESM validate clean; IIFE minified build clean. Spliced bundle: catalogue names sampled across
r001/r138/r227/r275 all present, cookMin object-keys = 275 (+1 code ref), HTML well-formed
(DOCTYPE, #root, single script block). Feature string markers present in index.html.

Galaxy: tell Dave to fully close and reopen the PWA to clear the service worker cache. Test is the
phone: check the shelf boxes read top-to-bottom and the toggle flips to the flat oldest-first list.

## Session note - 27 Aug 2026 (Liquid volumes: cup -> ml across the catalogue + new convention)

Data-only change, no esbuild rebuild. All three catalogue copies edited and verified deep-equal
(recipes.json, jsx CATALOGUE, index.html ct array), count unchanged at 275, r001 to r275.

### What and why
Dave spotted r234 Thai Pineapple Curry showing coconut milk as "1.5 cup". The app prints the unit
verbatim from the data (confirmed: no unit-conversion code anywhere in the jsx). The recipe was
transcribed in its source units (Hot Thai Kitchen, US-style cups).

New standing convention Dave set: liquid ingredients are recorded in ml, not cups, unless the amount
is under 45ml (small tsp/tbsp splashes stay as-is). Apply this to all future transcriptions. Cup used
1 metric cup = 250ml for the conversions.

### Converted (7 liquid lines, all were the only liquid-in-cup entries in the catalogue)
- r234 coconut milk 1.5 cup -> 375ml; water 0.5 cup -> 125ml
- r248 water 0.5 cup -> 125ml
- r249 chicken stock 2.5 cup -> 625ml
- r253 dry white wine 0.5 cup -> 125ml
- r255 chicken stock 0.25 cup -> 62.5ml; fish sauce 0.25 cup -> 62.5ml

Non-liquid "cup" entries (herbs, cashews, cheese, etc) left untouched. Tell Dave to fully close and
reopen the Galaxy PWA to clear the service worker cache.

## Session note - 24 Aug 2026 (Use-up "Cook it as": stop colour words triggering the greens category)

Catalogue untouched at 274, r001 to r274, all three copies verified in sync at session start and
after. recipes.json not modified.

### Problem

Dave flagged "green curry paste" to use up and the "Cook it as" list returned every greens recipe
(spinach, silverbeet, saag, etc). Cause, confirmed by reading the code path: the flagged name is
split into content words, and "greens" normalises to "green" via cookSingular, which is the same
token as the colour "green". So "green curry paste" hit CAT_TRIGGER["green"] and expanded to the whole
greens category, matching any leafy-green ingredient by membership alone regardless of curry/paste.
Affected every name with a colour "green" in it (green beans, green olives) and also biased the planner.

### Fix

One-line change in `ingMatchesUseUp` (dinner-engine.jsx): category members now match ONLY when the
flagged name has no literal (non-trigger) content words. A bare "greens" or "pasta" flag still expands
to its category; a name with specific words ("green curry paste") is driven by those words instead.

Verified against the live catalogue before building:
- "green curry paste" -> 3 real curry recipes (was ~all greens)
- "greens" -> 31 greens dishes (unchanged)
- "leftover pasta" -> 42 pasta dishes (unchanged)
- "spinach" -> 16 (unchanged)

Rebuilt with esbuild, spliced into index.html, 274 recipes verified present by name. jsx + index.html
+ HANDOFF committed together; recipes.json unchanged so still in sync.

# Dinner Engine — handoff

## Session note - 19 Aug 2026 (Seasonal buys: capitalise + tag, no folding)

Follow-up to the "In season now" section added earlier today. Catalogue untouched at 274, all three
copies still in sync. recipes.json not modified.

### Change

- Seasonal chips now add a distinct list line named like **"Avocado (seasonal buy)"**: capitalised,
  with the "(seasonal buy)" tag, so it is visibly separate from an ingredient a recipe needs.
- They no longer fold into existing items. Tapping a chip always adds its own tagged line even if the
  same produce is already on the list from a dish. Second tap removes that seasonal-buy line.
- Dropped the earlier "covered/already on list" chip state, since folding no longer applies. Chips are
  now just add (outline) / added (ember + tick).
- Helpers: `seasonalBuyName(key)` builds the display name; `seasonalItemState`/`toggleSeasonalItem`
  match on the exact tagged name.

Rebuilt with esbuild, spliced into index.html, 274 recipes verified present by name.

### Note on the earlier commit today

The first "In season now" push (commit c1fc7ee) uploaded two blobs with empty SHAs because the base64
payloads were passed on the curl command line and hit the argv length limit, which broke index.html
and dinner-engine.jsx on main. Fixed immediately in commit 981f340 by writing blob payloads to files
and posting with --data-binary @file. All commits since use the file-payload method. recipes.json was
never touched, so the catalogue was never at risk.

### Test on the Galaxy

Shop tab -> "In season now" -> tap a chip -> list line should read e.g. "Avocado (seasonal buy)".
Fully close and reopen the PWA first to clear the service worker cache.


## Session note - 19 Aug 2026 (Shop page: "In season now" quick-add)

App change, no catalogue change. Catalogue untouched at 274 (r001-r274), all three copies still
in sync. recipes.json not modified this session.

### What was added

- A collapsible **"In season now"** section on the Shop page, sitting just above the Add item
  button. Header shows the current month name and a count. Defaults collapsed; tap to open (Dave's
  choice, since winter lists run ~20 items).
- Inside: a chip per produce key that is in season this month, read live from the existing
  `inSeasonProduce` set (derived from SEASONALITY, month = today). Sorted alphabetically, labels
  capitalised for display, stored lowercase so they merge with dish-derived items on the list.
- Tap a chip to drop that item straight onto the shopping list (source "seasonal"). Chip fills ember
  with a tick. Tap again to pull it off (undo a mis-tap). Only removes items this feature added.
- If the same produce is already on the list from a dish or a manual add, the chip shows green with
  a tick ("already on your list") and tapping does nothing, so a dish item can never be removed by
  accident.

### Code

- New state `seasonalOpen` (plain useState, collapsed default) near the other shop states.
- New helpers next to `addShopItem`: `seasonalItemState(name)` -> "none" | "added" | "covered", and
  `toggleSeasonalItem(name)`.
- Render block is an IIFE just before the "Add item + add store" block in the `view==="shop"`
  section. Reuses `inSeasonProduce`, `monthName`, and the existing `rgba`, SLOTS, C, style tokens.
- Built with esbuild (react/react-dom 18.3.1, lucide 0.383.0), spliced into index.html. ESM validate
  clean, production IIFE minified, 274 recipes verified present in the deployed HTML by name.

### Test on the Galaxy

Shop tab -> scroll to "In season now" below the list -> tap to expand -> tap a few chips and check
they land on the list, tap again to remove. Fully close and reopen the PWA first to clear the
service worker cache.


## Session note - 12 Aug 2026 (1 recipe: steak, chimichurri + flatbread)

Catalogue **273 -> 274**. Preserves untouched at 1 (p001).

### Recipe added

- **r274 Steak with chimichurri and yoghurt flatbread** — Gourmet Traveller
  (gourmettraveller.com.au), serves 4, cookMin 30, quick. From a link Dave shared. Dave asked
  to change "hanger steak" to plain "steak", applied to both the title and the ingredient;
  weight kept as the source's 1.1 kg. cookMin 30 is an estimate (no printed total): knead dough
  ~4 + grill steak 15 (upper of 10-15) + roll and cook four flatbreads ~10, in sequence.
  Proving and resting excluded as passive. Olive oil is used three times (70 ml steak/flatbread,
  125 ml chimichurri, 1 tbsp dough) and was consolidated into one 215 ml staple row. Butter
  lettuce folded to generic "lettuce"; flat-leaf parsley -> parsley; thick Greek-style yoghurt
  -> greek-style yoghurt; dried chilli flakes -> chilli flakes.
- New item name: **dried yeast** (pantry, not produce). No new produce; lettuce and coriander
  already SEASONALITY keys. SEASONALITY still 68 keys.

### Also this session

- The GitHub token in the project instructions had expired (401). Dave pasted a fresh PAT and
  it works.
- Confirmed **r253** (Stephanie Alexander's Sardine + Fennel Pasta) is the same dish as the
  "Pasta with Sardines and Fennel" photo from Kitchen Garden Companion p.316, so nothing was
  added. Dave chose to leave r253 as is (ref "DJ's Recipe Book", currants 0.5 cup) rather than
  correct the source line and quantity.

## Session note - 5 Aug 2026 (Cook time shown as hours and minutes + 2 recipes)

Catalogue **271 -> 273**. Preserves untouched at 1 (p001).

### Recipes added

- **r272 Pressure cooker BBQ pulled pork** — NYT Cooking (cooking.nytimes.com), serves 6-8,
  cookMin 90, fresh. From a phone screenshot; the page title was cut off above the ingredient
  list, so the name is Dave's wording and stands until he says otherwise. Imperial converted:
  3-4 lb pork shoulder taken at the upper bound as 1.8 kg, a 12 oz can of dark soda as 355 ml
  cola, 1/2 to 1 1/2 cups barbecue sauce at the upper bound as 375 ml. Hot sauce is optional in
  the source and carries blank q and u. The soft rolls named in the method are not in the
  source ingredient list, so there is no row for them. The 15 minute natural pressure release is
  excluded as passive; the hour at high pressure is counted.
- **r273 Slow cooker massaman beef curry** — Women's Weekly Food (womensweeklyfood.com.au),
  serves 6, cookMin 525, fresh. Fetched from a link Dave shared. cookMin is the site's printed
  8H 45M total. Hands-on is about 25 minutes; the rest is the 8 hour low slow-cook, which is
  cooking rather than passive rest, so the rules say count it. Dave confirmed keeping the
  honest number once cook times display as hours.
- New item names: **cola**, **hot sauce**, **gravy beef**, **massaman curry paste**.
  Gravy beef kept as its own item on Dave's call, not folded into the existing chuck steak.
- No new produce. Everything seasonal mapped to existing SEASONALITY keys (potato, coriander,
  lime). SEASONALITY still 68 keys.

### App change: cook time reads as hours and minutes

`fmtCookTime(m, caps)` added to `dev/dinner-engine.jsx` just above `CATALOGUE`. Under an hour is
unchanged (`45 min` / `45 MIN`); an hour or more becomes `1 hr 30`, `8 hr 45`, and whole hours
drop the minutes (`2 hr`). `caps` matches the uppercase mono pills.

All five display sites now call it, so they cannot drift apart again:

| Where | Was |
|---|---|
| Meal plan, line under the dish | `Serves 4 · 45 min · 6 non-staples` |
| Meal plan, mono pill on the card | `45 MIN` |
| Suggestion rows | `45 min · Serves 4` |
| Midweek Faves pill | `45 MIN` |
| Seasonal Picks pill | `45 MIN` |

`synccheck.mjs` now also fails if any raw `{x.cookMin} min` display site reappears.

### Open flags

- **r048 Braised mushrooms with polenta** has `cookMin 29` but `slot "fresh"`, which breaks the
  30-minute rule (it should be `quick`). Pre-existing, from the original Gourmet Traveller batch.
  Left alone rather than changed without asking. One-line fix whenever Dave wants it.
- **r157** page still to confirm. **r271** page still to confirm.
- **r298** (The Food Lab, p.214): recipe title was missing from the pasted Google Lens text.
  Name "Broccoli Parmesan Soup with Croutons" is a placeholder; confirm against the book.
- **r321** peperoncini stored as 0.25 cup: the scan read "4 cup", taken as 1/4 cup. Confirm.
- r323-r327 Food Lab pestos: source "serves" is "makes about 1 1/2 cups, serving 4", stored as "4". 500 g pasta added to each on Dave's instruction so they work as dinners.
- r299-r303 refs use the page footer printed after each recipe in the scan; a recipe may start on the page before.
- The 11 HelloFresh recipes drafted in an earlier session were never committed. r272 and r273
  took the next free IDs, so if that batch comes back it starts at r274.

### Verify on the Galaxy

Fully close and reopen the PWA (service worker cache). Check a long dish reads as hours: the
massaman should show `8 HR 45` on its card pill and `8 hr 45` in the plan line. Check a short one
is unchanged, e.g. any 15 minute dish still reads `15 MIN`.

## Session note - 2 Aug 2026 (Preserves feature — BUILT and deployed)

The brief in the entry below is now implemented end to end. Main catalogue untouched at 271
recipes (r001-r271); `preserves.json` unchanged at 1 entry (p001).

### What shipped

- **`PRESERVES` constant** added to `dev/dinner-engine.jsx` directly after `CATALOGUE`, mirrored
  minified into `index.html`. The three-copy sync rule now covers preserves as well:
  `preserves.json` <-> `PRESERVES` in the jsx <-> minified array in `index.html`.
  `synccheck.mjs` checks both arrays deep-equal their json mirrors before any commit.
- **Hero matching.** `preservesFor(name)` normalises a glut name with the existing
  `cookContentWords` and keeps any preserve whose `hero` keys are all present. So "cherry
  tomatoes", "tomatoes" and "a punnet of cherry tomatoes" all find p001.
  A `PRESERVE_BLOCK` word list (paste, sauce, passata, canned, tin, jar, juice, powder,
  pickled, chutney, jam, relish, preserved) blocks already-processed products, so "tomato paste"
  and "canned tomatoes" return nothing rather than offering a fresh-tomato ferment.
- **Preserve stub wired.** Tapping Preserve on a use-up card now lists matched recipes with
  name, book ref and "Makes", and a type tag on the right. Type chips (jam / chutney / pickle /
  ferment) appear above the list only when the matched set holds more than one type; they are a
  single-select toggle, tap again to clear. Empty state is the plain line
  "No preserves with <item> yet."
- **Queued as a task.** Choosing a preserve writes to `queuedPreserves` in local storage
  (`de1:queuedPreserves`), each entry `{id, pid, from}`. The use-up card shows
  "Preserve queued: <name>" with the existing Undo, which also removes the queued task.
- **Preserves tab is now the to-do list.** The "Not built yet" placeholder is gone. Each queued
  task shows a tick box, the preserve name, its type and the glut it came from, and expands to
  the book ref, "Makes" and the full ingredient list (staples greyed and marked).
- **Shopping button per task.** "Add to shop" pushes that preserve's ingredients on demand,
  nothing auto-added. Locked six and Dave's own staples suppressed, everything else added and
  merged into existing rows the same way a dish does. For p001 that is cherry tomatoes, chilli,
  garlic and fennel seeds; salt and water are suppressed. A line under the button says how many
  were added and merged, with a reminder to untick whatever is already in hand.
- **Front-page To-do** gains queued preserves under THIS WEEK, beside upkeep and shopping, in the
  pantry colour, with an Open button that jumps to Stored > Preserves with that task expanded.
- **Done clears both.** Ticking off in either place removes the task everywhere, through the
  normal 5-second task undo.

### Not done, deliberately

- The "date it went up / how long it keeps" line was dropped per the brief; Dave tracks
  readiness externally.
- Preserves still never touch the meal plan.

### Next

- Transcribe more preserve recipes into `preserves.json` (Dave photographs them), then re-fold
  into `PRESERVES` and rebuild. The type chips only show once a glut matches more than one type,
  so that path stays untested until the catalogue grows.
- Still outstanding from earlier: the 11 HelloFresh recipes (would be r272-r282) were drafted in
  a previous session but never committed, and that draft is gone. They need re-transcribing from
  the photos.

### Build notes

- Galaxy PWA must be fully closed and reopened after this deploy (service worker cache).
- `dev/dinner-engine.jsx`, `meal-planner/index.html` and `dev/HANDOFF.md` committed together.
- One gotcha worth recording: the preserve branch of the use-up card ternary needed
  `?((() => { ... })()` because the existing chain closes that branch's paren on the following
  `):ui.step==="cook"` line, unlike the cook branch which closes its own.

## Session note - 2 Aug 2026 (Preserves feature — spec finalised, ready to build)

Design workshopped and locked with Dave. A preserve is a TASK, not a meal: it never touches the
meal plan. This entry is the full brief to build from. Nothing app-side is built yet beyond the
existing Preserve stub button in the use-up Cook/Preserve/Remove row.

### Preserve catalogue (data — already committed)

- New file `archive/meal-planner/preserves.json` is live on main, seeded with one recipe:
  **p001 "Cherry tomato bombs"** (River Cottage Fermentation, p.63; type ferment; hero tomato).
  Committed 2 Aug.
- Own ID series **p001+**, never collides with rNNN. Derive the next p-id from live
  preserves.json, never hardcode.
- Shape: `{id, name, ref, makes, type, hero:[...], ings:[{q,u,i,s,sea,p}]}`.
  - No `cookMin`, no ready-in field. Type alone signals the wait.
  - `type` is one of jam, chutney, pickle, ferment (room to grow: curds, cordials, sauces later).
  - `hero` is one or two produce keys, spelled to the app's produce vocabulary (the same keys a
    use-up flag carries), so a glut flag matches. p001 hero is `["tomato"]`.
  - `ings` uses the identical schema and rules to the main catalogue: locked-six staples only,
    seasonal tag against the produce keys, sea salt folds to the salt staple.
- More preserve recipes will be transcribed later (Dave photographs them). Building against a
  one-entry catalogue is fine; test the tomato -> ferment path.

### The flow (locked)

Flag a glut in Stored > Use up -> tap Preserve -> pick a hero-matched recipe -> it lands in the
Preserves tab as a to-do with the recipe attached -> that task also shows on the front-page To-do
beside upkeep and shopping -> tick it done and it clears from both.

### Build (type-B app change), in order

1. **Sync check first.** Compare recipes.json count/IDs against the jsx CATALOGUE; re-fold
   recipes.json into the jsx if it is behind, per the invariant. Do not build from a stale jsx.
2. **Embed the preserve catalogue.** Add a `PRESERVES` constant to `dev/dinner-engine.jsx` from
   preserves.json, and mirror it minified into index.html the same way the main catalogue is
   embedded. preserves.json stays the readable recovery copy. The three-copy sync rule now covers
   preserves too: preserves.json <-> `PRESERVES` in jsx <-> minified array in index.html.
3. **Wire the existing Preserve stub** in the use-up Cook/Preserve/Remove row. Tapping Preserve on
   a flagged glut filters PRESERVES to entries whose `hero` includes that ingredient's produce key.
4. **Type chips** (jam / chutney / pickle / ferment) above the results, built only from the types
   present in the matched set. Single-select toggle; tap again to clear. Empty state is a plain
   "no preserves with <item> yet" line, not a blank screen.
5. **Queue as a task.** Choosing a preserve adds it to a new queued-preserves list, stored locally
   like faves and use-up flags, each task pointing at a p-id. Local storage only: it cannot write
   back to the GitHub catalogue.
6. **Preserves tab becomes the to-do list.** It is currently the "Not built yet" placeholder.
   Replace that with the queued-preserve tasks. Drop the "date it went up / how long it keeps"
   line: Dave tracks readiness externally. Tapping a task opens the attached recipe (ingredients
   and book ref).
7. **Shopping button per task.** Pushes that task's ingredients to the shop list on demand, nothing
   auto-added. Follows the normal shop rules: locked staples suppressed, everything else added.
   Send the full ingredient list including the hero; Dave unticks what he already has (the glut).
   For p001 that puts cherry tomatoes, chilli, garlic and fennel seeds on the list; salt and water
   are suppressed.
8. **Front-page To-do** gains queued preserves as another source, beside upkeep and shopping, with
   the same tick-to-complete behaviour.
9. **Done clears both.** Ticking a preserve task off removes it from the Preserves tab and the
   front To-do.

### Notes and constraints

- Main catalogue is 271 recipes (r001-r271), unchanged by any of this. preserves.json holds 1 (p001).
- Galaxy PWA must be fully closed and reopened after deploy (service worker cache).
- Commit `dev/dinner-engine.jsx`, `meal-planner/index.html` and `dev/HANDOFF.md` together; add
  `meal-planner/preserves.json` only if the preserve catalogue data changes. Verify post-commit via
  the Contents API at the new SHA, matching on recipe/preserve NAMES, not id patterns.
- Australian English, no em dashes.

## Session note - 2 Aug 2026 (upkeep snooze)

The Done button on a due upkeep card in To-do became a Snooze button. The tick box already marked
it done, so the button was doing the same job twice. Tapping Snooze opens a small panel under the
card: a row of 1 to 7, a Days / Weeks toggle (defaults 1 and Days), then a confirm button that
spells out the date it will land on, plus Cancel. Confirming pushes `due` out from today, not from
the old due date, so an overdue task snoozed by 1 day really does come back tomorrow. Frequency is
untouched: ticking it done later still rolls the next due date on with `rollDue` from wherever it
sits. Snoozing fires the existing task undo snackbar ("Snoozed to Wed, 5 Aug") which restores the
previous due date.

- New state: `snoozeFor` (open task id), `snoozeN`, `snoozeUnit`. New handler `snoozeMaint`.
- The To-do card's tick box is now the only way to mark an upkeep task done from that page. The
  Upkeep tab still has its own Done button per due task, unchanged, and no snooze control there yet.
- Catalogue untouched (271, r001-r271). recipes.json unchanged. index.html rebuilt, 271 names
  verified. Needs a full close and reopen of the PWA on the Galaxy to clear the service worker.

## Session note - 28 Jul 2026 (use-up drag REMOVED)

Reorder dragged badly on the Galaxy across three attempts (hover-target, displacement, re-anchor);
last symptom was one-directional stick. Dave called it: pulled the feature entirely. Removed
`DragReorderRow`, the drag state (`uuDragId`, `uuDrag`), handlers (`beginUuDrag`/`moveUuDrag`/
`endUuDrag`/`resetUseUpOrder`), the `useUpDisplayOrder` helper and the `useUpManual` flag, the grip
handle, the "By use-by" reset chip, and the unused `GripVertical` import. The use-up list on both the
Meal Plan "USE THESE FIRST" section and Stored > Use up now sorts plainly by soonest use-by, as it
did before. The `ord` field is no longer written or read; any `ord` left in localStorage from testing
is inert and ignored (harmless). Everything else from the 28 Jul rework stays: thin
Cook/Preserve/Remove row (Preserve still a stub), remove with 5s undo hitting both pages, no more
INGREDIENT pill or "Flagged to use up" line, Later gone.

- Bundle shrank 517k -> 511k (esm check), confirming the drag code is out. Catalogue untouched
  (271, r001-r271). recipes.json unchanged. index.html rebuilt, 271 names verified.

## Session note - 28 Jul 2026 (use-up drag: direction reversal)

Third drag fix. Displacement model dragged one way only: after moving down a slot you could not
drag back up (or vice versa) without releasing and re-lifting. Cause: offset was measured from a
fixed startY/startIndex captured at lift, but after a reorder the dragged card physically moves to
its new slot, so the finger's frame of reference went stale and clientY-startY stayed positive.
Fix: re-anchor after every slot change. `uuDrag` now holds `anchorY` + `curIndex` (no startY/
startIndex); each committed move resets `anchorY=clientY`, updates `curIndex`, and mutates the
snapshot `d.order` in place, so the next offset is measured from the card's current position in
either direction. One card-height of travel = one slot, from wherever it currently sits. Hold 240ms,
pitch measured from live rects (fallback 84px). Everything else unchanged.

- Catalogue untouched (271, r001-r271). recipes.json unchanged. index.html rebuilt, 271 names
  verified. Still the make-or-break test for whether the reorder feature stays.

## Session note - 28 Jul 2026 (use-up drag: displacement model)

Second drag fix. The hover-target model was finicky: it reordered based on which row sat under the
finger, but once a card moved one slot it sat under the finger itself, so `dragId===targetId`
early-returned and further moves did nothing until the finger crossed fully into another row (which
kept sliding away). Symptom Dave saw: moves one slot then freezes.

Rewrote to a displacement model. `DragReorderRow` now reports raw pointer Y via `onMoveY` (plus
`onLift(id, y)` / `onDrop`), no DOM hit-testing. Parent handlers `beginUuDrag` / `moveUuDrag` /
`endUuDrag`: on lift, snapshot the current display order (`uuDrag` ref) and measure row pitch
centre-to-centre from two live `[data-uu-row]` rects (fallback 84px). On move, target index =
startIndex + round((Y - startY)/pitch), clamped; rebuild order from the snapshot each time (pull
dragged id, reinsert at target), so the target never drifts. Only writes state when the target slot
changes. Drop stamps sequential `ord`. The dragged card is not translated to follow the finger; it
scale(1.02)+shadows in place and the list reflows around it, which is the stable pattern. Hold time
240ms. ord persistence, useUpDisplayOrder, By use-by reset, remove+undo, thin action row all
unchanged.

- Catalogue untouched (271, r001-r271). recipes.json unchanged. index.html rebuilt from this jsx,
  271 names verified. If this still feels wrong on the Galaxy, Dave may axe the reorder feature.

## Session note - 28 Jul 2026 (use-up drag fix)

The first pass at long-press drag reorder lifted but would not move. Two causes: (1) the gesture
started with `touchAction:"pan-y"` so the browser committed to scrolling and later `preventDefault`
could not reclaim it; (2) `elementFromPoint` under pointer capture kept returning the captured node,
so the hovered row was never detected. Rewrote `DragReorderRow`:
- Lift is now started from the grip handle only. The handle carries `touchAction:"none"` so a press
  on it never scrolls. The rest of the card scrolls normally. `DragReorderRow` takes a render-prop
  child `({handleDown}) => (...)`; the grip `<span>` gets `onPointerDown={handleDown}` and a bigger
  touch target (padding, negative margin).
- On lift, the pointer is captured to the row's root div, so every subsequent pointermove routes to
  that row's handler even when the finger is over a different card.
- The row under the finger is found by geometry (`getBoundingClientRect` top/bottom vs finger Y)
  across all `[data-uu-row]` nodes, not `elementFromPoint`. Reliable on mobile.
- Hold time 260ms. Everything else (ord persistence, useUpDisplayOrder, By use-by reset, remove +
  5s undo, thin Cook/Preserve/Remove row) unchanged from the 28 Jul rework below.
- Catalogue untouched (271, r001-r271). recipes.json unchanged. index.html rebuilt from this jsx,
  all 271 names verified present.

## Session note - 28 Jul 2026 (use-up cards: reorder, thin actions, remove)

Reworked the "USE THESE FIRST" cards on the Meal Plan page (they render from the shared `useUp`
state, so every item there is a use-up ingredient; `URGENT` is empty).

- THIN ACTION ROW. Dropped the fat card body. The collapsed card is now a grip handle + name +
  use-by date (right-aligned, mono) and a single row of actions: Cook / Preserve / Remove. Removed
  the pointless "INGREDIENT" pill and the "Flagged to use up" meta (every item was identical). Cook
  keeps the existing recipe-suggestion flow unchanged. Preserve is a stub for now: a new `ui.step`
  "preserve" shows a "coming soon" note + Back, no side effects (the real preserves catalogue is
  still to be built). The old "Later" action is GONE (Dave chose to drop it; it never did anything
  real because there is no explicit "next plan" event to snooze against, weeks roll by date). The
  `chooseAction` "later"/"store" branches and `ACTIONS`/`startItem` are now unreferenced but left in
  place, harmless.
- REMOVE + 5s UNDO. Remove deletes the item from the shared `useUp` state, so it also leaves the
  Stored > Use up page (both render from `useUp`). New state `useUpRemoveUndo` + `useUpRemoveTimer`,
  handlers `removeUseUpWithUndo`/`restoreUseUp`, and a hovering undo snackbar (5000ms) matching the
  existing snackbar pattern (fixed bottom pill, min(420px, ...) width).
- LONG-PRESS DRAG REORDER. New module component `DragReorderRow`: ~280ms stationary press to lift
  (short vibrate if supported), then finger-drag over other rows to reorder live via
  `document.elementFromPoint` + a `data-uu-row` attribute. A near-stationary press is required so a
  normal vertical scroll is never hijacked (`touchAction:"pan-y"` until lifted, `"none"` while
  dragging). Manual order is persisted by stamping each `useUp` item with an `ord` index; new helper
  `useUpDisplayOrder` sorts by `ord` when any item has one, else by use-by (soonest first). The
  Stored > Use up page uses the same helper so both lists agree. A "By use-by" reset chip appears in
  the section header when a manual order is active (`resetUseUpOrder` strips `ord`).
- `useUp` schema gained an optional `ord:int`. Existing items without it fall back to use-by sort.
- TEST ON THE GALAXY: the long-press-to-lift timing and the drag-vs-scroll decision are the things
  to feel out on the phone. Also check the drop lands where expected on a fast drag.
- Catalogue untouched (271, r001-r271). recipes.json unchanged. jsx CATALOGUE deep-equal to
  recipes.json (271). index.html rebuilt from this jsx, all 271 names verified present.

## Session note - 18 Jul 2026 (night-off suggestions)

- Night Off ("off" type) Suggest was excluding the global `history` (recently confirmed dishes across
  the whole plan). With only 4 off ideas (Takeaway, Leftovers, Dry white toast, Drink ten to fifteen
  beers), using a couple elsewhere in the week collapsed the pool to 2 and made "Another" ping-pong,
  and it could never re-offer Leftovers on a second night. Off ideas are meant to recur across nights,
  so the off branch now excludes only the current dish plus this day's own recent picks (the per-day
  suggestMemory), not the global history. It cycles all 4 ideas before repeating and Leftovers/Takeaway
  can appear on multiple nights again. Added a guard for an empty/undefined POOLS[day.type].
- This is the "off" counterpart to the earlier catalogue-branch no-repeat change.
- Catalogue untouched (271). recipes.json unchanged.

## Session note - 18 Jul 2026 (no-repeat suggestions)

- Suggest anti-repeat memory cap raised from min(8, pool.length-1) to pool.length-1. The per-day
  suggestMemory now holds every name shown for that day up to (pool size - 1), so chooseBiased
  excludes all of them and effectively does weighted sampling without replacement: it cycles through
  the whole eligible pool before repeating any recipe. Weighting still shapes the order early in the
  cycle. Pools are large for most slots (quick 114, seasonal 153, untyped 271 at time of writing), so
  long no-repeat stretches. The A->B->A->B bounce was small-pool: with only ~2 eligible recipes (most
  likely a Faves night with few stars) alternation is unavoidable since only two exist. Suggested to
  Dave to star more faves for a wider rotation. suggestMemory is a per-session useRef (resets on
  reload), per day; not persisted.
- Catalogue untouched (271). recipes.json unchanged.

## Session note - 18 Jul 2026 (extras on recipe dishes)

- BUG FIX. Adding extra shopping ingredients (e.g. crusty bread) to a recipe-based day dish did
  nothing on the shop list. saveEdit stores extras on dish.ings while the dish keeps its catId, but
  dishShopIngs and dishAllIngs both checked catId first and returned only the catalogue ings, so
  dish.ings extras were never reached. Both now combine: catalogue ings (when catId) PLUS dish.ings.
  No duplication risk because for a catId dish, dish.ings only ever holds the user's extras (draftIngs
  is seeded from day.dish.ings, never the catalogue). Fixes both the shop list (dishShopIngs, via
  addDishIngredients) and the day ingredient preview (dishAllIngs). Extras still pass the staple
  filter on the shop side.
- Catalogue untouched (271). recipes.json unchanged.

## Session note - 18 Jul 2026 (staples page)

- The six locked staples (olive oil, vegetable oil, salt, black pepper, white sugar, water) show as
  "· pantry staple" in recipe ingredient lists (from the catalogue s:true flag) but were absent from
  the Staples page, which only listed user-added staples (the `staples` state, swipe-right on Shop).
  Added an "ALWAYS IN" section at the top of Stored > Staples listing the six built-ins read-only
  (Lock icon, no remove), from a new module const LOCKED_STAPLES. The user section below is now
  headed "ADDED BY YOU" to distinguish. Built-ins are display-only: their off-list behaviour is baked
  into the catalogue s:true flag, not the staples state, so there is no "Out of it" rebuy for them
  (would need catalogue-level logic if ever wanted).
- Catalogue untouched (271). recipes.json unchanged.

## Session note - 18 Jul 2026 (unstar + snackbar fix)

- The Midweek Faves X now UNSTARS the dish (removes it from faves) rather than just hiding it, with
  a 6 second undo ("Unstarred X" + Undo, which re-stars). Dave wanted to remove a dish from faves
  straight from that list without adding it to a day and unstarring there. The earlier hide feature
  (favesHidden set + pool filters) has been removed entirely, since a starred-but-hidden fave served
  no purpose (the star only exists for midweek faves). Handlers: unstarFave/restoreStar; state
  unstarUndo + unstarTimer.
- Undo snackbars were overflowing on the phone (fixed maxWidth:420 is wider than the screen, pushing
  the Undo button off the right edge). All four undo snackbars now use
  maxWidth:"min(420px, calc(100vw - 28px))", so the bar never exceeds the viewport and the long name
  crops with an ellipsis (span already had overflow:hidden + textOverflow:ellipsis + nowrap) while
  the Undo button stays on screen.
- Catalogue untouched (271, r001-r271). recipes.json unchanged.

## Session note - 18 Jul 2026 (suggestions + hide fave)

- SUGGESTION VARIETY. chooseBiased no longer collapses to the top-scoring few. It now does a
  weighted random draw over the whole available pool: weight = 1 + useUpScore*3 + seasonalScore*1.5
  (seasonal term only on seasonal slots). Use-up and in-season dishes are favoured but every dish
  keeps a real base chance, so re-rolls stop repeating the same handful. The existing exclude list
  (history + per-day recent memory) still avoids immediate repeats. Pools themselves can still be
  small (few faves starred, small quick set); that is inherent, not a bug.
- HIDE FROM MIDWEEK. New persistent set `favesHidden` (usePersistentState "favesHidden"). An X on
  each Midweek Faves card on the Meal Plan page hides that dish from the list, keeps the star, and a
  6 second undo snackbar ("Hidden X from midweek" + Undo) reverses it. Hidden ids are also excluded
  from the fave-slot suggestion pool and the faves browse pool, so a hidden fave stops being
  offered until un-hidden. Star (favesSet) is untouched. Handlers: hideFave/restoreFave; state
  faveHideUndo + faveHideTimer.
- Catalogue untouched this session (still 271, r001-r271). recipes.json unchanged.
- OPEN / NEXT: the full recipes-management tab (Stored > Recipes: star, tag, edit ingredients/time)
  is still to design. Key constraint discussed with Dave: in-app edits save only to the phone's
  local storage and cannot write back to the GitHub master, so permanent recipe data changes should
  keep going through the GitHub workflow, and the app should handle only per-user things (star,
  hide-from-midweek, clearly-marked local tweaks). Decide the split before building it.

## Session note - 18 Jul 2026 (duplicates + item edit)

- DUPLICATE ITEM CLEANUP. Audited all 271 recipes for item names that split the shopping list
  (singular/plural, case, spelling). Folded 18 pairs, 97 ingredient rows in total. All tags were
  already consistent between each source and target, so this was a pure rename, no tag changes.
  Folds applied:
    case: Fontina->fontina, guinness->Guinness, kashmiri chilli powder->Kashmiri chilli powder,
      worcestershire sauce->Worcestershire sauce
    number (standardised on singular, matching the earlier carrot fold): eggs->egg, onions->onion,
      potatoes->potato, tomatoes->tomato, bay leaves->bay leaf
    spelling/wording: natural yogurt + yogurt -> plain yoghurt (Aus spelling), tomato passata->passata,
      birdseye chillies->bird's eye chilli, peeled and cleaned green prawns->prawns
    Dave's judgement calls (approved): sugar->white sugar (already s:true, so those 4 stay staples
      and are suppressed from the shop list), fresh coriander->coriander, golden shallots->shallot,
      pecorino romano->pecorino
  Left separate on purpose: coloured capsicums, the stocks, the vinegars, other sugars (brown/caster/
    palm), the flours, breadcrumb types, coconut cream vs milk, whole peppercorns, Dutch carrots.
  The jsx CATALOGUE was regenerated from the fixed recipes.json (compact JSON, one line), so it is
  no longer hand-wrapped per entry. Still valid, esbuild compiles it, and it is deep-equal to
  recipes.json (271).
- SHOP ITEM EDIT. Double-tap a shopping row to edit its name and amount inline. Two taps within
  300ms on the item text opens name + amount inputs with a green tick to save and X to cancel
  (Enter saves, Escape cancels). The checkbox still single-taps to tick; the store controls hide
  while editing. Amount is a free-text override stored as `item.amt` with `item.amtEdited=true`;
  `amtText` returns that override when set, otherwise the derived qty/unit/more as before. Editing
  a plan-derived row's amount overrides its computed amount. Test the double-tap timing on the Galaxy.

## Session note - 18 Jul 2026

- SHOPPING LIST FEATURE: added a "Clear ticked" button to the Shop header, beside "Clear list".
  It removes all ticked (done) items in one go and leaves the open items. Reuses the existing
  clear-undo snackbar (7 second window, "Undo"). To make the snackbar count correct for both
  buttons, `undoClear` state changed from a bare array to `{ prev, n }`: `prev` is the full
  pre-clear list to restore, `n` is the number cleared. `restoreClear` now restores `undoClear.prev`.
  Button is disabled when nothing is ticked; styled neutral cream to sit lighter than the red
  "Clear list". Test the wrap of the three header buttons on the Galaxy.
- CATALOGUE FIX: folded item `carrots` to `carrot` in r015, r031 and r250 so the shopping list
  stops splitting carrot into two lines. All carrot rows already shared sea:true p:"carrot", so
  no tag change. `Dutch carrots` (r213) left as its own item on purpose (different buy); fold it
  later only if Dave asks.
- All three copies rebuilt and in sync at 271, ids r001-r271, next free id still r272. index.html
  rebuilt from the jsx via the normal esbuild + splice pipeline.

## Session note - 14 Jul 2026 (Itsu batch)

- Added r262-r271 (10 recipes) from a new source, Itsu: The Cookbook. All three copies in sync
  at 271, ids contiguous r001-r271, next free id r272. Every recipe is under 30 min so all are
  slot "quick".
- METRIC CONVERSION: Itsu is a US book (oz, cups, inches). On Dave's call this source is converted
  to metric as transcribed: oz x 28.35 to g, cups x 250 ml (Aus cup), ginger recorded as
  "1 piece" per catalogue norm. This overrides the old "record in the book's own units" line for
  the Itsu source.
- HELD, waiting on sauce pages. Three Itsu recipes are NOT in yet because they call for house-made
  Itsu sauces that are not in the catalogue and were not photographed:
  Broiled chicken teriyaki (p.120, needs Teriyaki & Ginger Sauce p.169),
  Baby broccoli with sesame sauce (p.97, needs Sesame Sauce p.168),
  Soba noodle salad (p.90, needs Sesame Sauce p.168).
  Dave will send p.168 and p.169 to break the sauces out into each dish. They take r272 onward.
- Sweet Chili Sauce (p.167) folded to the existing 'sweet chilli sauce' item as a single line
  (used in r267 Vietnamese chicken salad and r269 Mini Thai pork burgers). Send p.167 too if Dave
  wants it broken out for consistency.
- New produce committed sea:false, pending Victorian windows: bamboo shoots, baby corn,
  sugar snap peas.
- New pantry items (no window needed): sake, wasabi paste, cellophane noodles (mung-bean glass
  noodles, kept distinct from the existing rice vermicelli noodles).
- TO CONFIRM: r271 Beef salad with green beans page number was unreadable in the photo; committed
  ref as "(page to confirm)".

## Session note - 14 Jul 2026

- FILES MOVED. In the 13 Jul MOTE reorg the whole planner was shifted under `archive/`:
  `archive/meal-planner/index.html`, `archive/meal-planner/recipes.json`,
  `archive/dev/dinner-engine.jsx`, `archive/dev/HANDOFF.md`. Still live, "kept by request".
  LIVE URL is now https://numberdave-cloud.github.io/MPMPT1/archive/meal-planner/ .
  Path references further down predate the move; the archive/ paths are the real ones.
- Added r251-r261 (11 recipes) from DJ's Recipe Book (Dave's handwritten book): Massimo's
  Breadcrumb Pesto, Jay Fai's Tom Yum, Stephanie Alexander's Sardine + Fennel Pasta, Massi's
  Ossobuco Ragu w/ Pappardelle, Stir-fried Beef w/ Chillies and Holy Basil, Vegetarian Moussaka,
  Pork + Fennel Sausage Pasta Bake, Masoor Dal Take 2, Carbonara, Lamb Rogan Josh, Beef +
  Guinness Stew. All three copies in sync at 261.
- Resolved the standing "tomato puree" question: puree maps to tomato paste (not passata).
  Applied to the moussaka, rogan josh and guinness stew.
- New produce committed sea:false, pending Victorian windows: galangal, holy basil, thai basil.
  (kaffir lime leaves folded to the existing makrut lime leaves; lemongrass already an item.)
- Sub-recipes folded into their parent's shopping list: Sauce Mornay into the moussaka;
  chillies-in-fish-sauce into the stir-fry. Garam masala kept as one bought item, not exploded.
- TO CONFIRM: Beef + Guinness stock reads "1L, half veg, half [chicken or porcini]"; committed as
  "chicken or vegetable stock". Switch the porcini half in if Dave confirms.


A personal household meal-planner for Dave (home cook, Campbells Creek, Victoria). Single-file
React component, bundled to a standalone HTML file, hosted on GitHub Pages, run as a PWA on a
Samsung Galaxy phone. Dave is not a programmer, so this chat does all the editing, building and
deploying. He tests on his phone; touch behaviour is the real test.

## Style and working preferences
- Australian English, no em dashes, plain direct language.
- One question at a time, with a concrete recommendation. Confirm before significant features.
- Honest pushback welcomed. Mobile-friendly answers, step-by-step when he is overwhelmed.
- Many of his messages are voice transcriptions, so technical terms may be approximations.
  Interpret charitably before asking.
- After each deploy, tell Dave to fully close and reopen the PWA (service worker / CDN cache delay).
- Multiple backlog items per pass is fine (deploy cost is the same); keep each pass independently
  testable.

## Where everything lives
- LIVE URL: https://numberdave-cloud.github.io/MPMPT1/meal-planner/
- Repo: numberdave-cloud/MPMPT1 (public, branch main, Pages served from repo root)
- Deployed app file in the repo: meal-planner/index.html
- Plain-text catalogue mirror: meal-planner/recipes.json (keep in sync on every catalogue change)
- GitHub fine-grained PAT (stored in the project's custom instructions on purpose; Dave accepts the
  exposure, do not re-litigate it). Write it to /home/claude/.gh_token at session start and never
  echo it in output.
- git identity used for commits: numberdave-cloud@users.noreply.github.com

The bash network allowlist includes github.com, api.github.com, raw.githubusercontent.com and the
usual npm/pypi hosts. It does NOT include *.github.io, so verify deploys against
raw.githubusercontent.com or the Contents API, never the github.io URL.

## The source file
- dinner-engine.jsx (alongside this doc) is the single source of truth for the app code. Everything
  is in this one file: the component, styles, palette, the embedded recipe catalogue, the
  seasonality constant, and all feature logic.
- Component is `export default function KitchenApp()`. entry.jsx (also in the zip) is the tiny build
  wrapper that createRoots it into #root.
- Dark "Mercado" palette in `C`. Fonts: ITC Avant Garde Gothic, embedded inline as base64 woff2
  subsets (do not strip these). SANS / SERIF / MONO font stacks are in scope.
- Five tabs: To-do, Meal Plan, Shop, Stored (Freezer / Staples / Use up / Preserves), Upkeep.

### Key internals worth knowing
- `patch(o,id,fields)` is the main day setter. `weeks` is an object {0..3: [7 day objects]}. A day =
  {id, weekday, date, dateLabel, isToday, type, dish, suggested}. Plans persist by Monday-ISO weekKey
  to localStorage (all keys prefixed "de1:").
- `CATALOGUE` is the big embedded array of recipes (schema below). `CAT_BY_ID` is built from it. A
  placed catalogue dish carries `catId` (entry = CAT_BY_ID[dish.catId]); custom dishes carry
  `dish.ings` and no catId.
- Seasonality is an app constant (produce keys + Victorian season windows). `inSeasonProduce` is the
  set in season this month. Seasonal Picks ranks dishes whose ingredients are in season now.
- Freezer reservation system: placing a freezer meal decrements its Stored qty immediately; clearing
  before the booked day passes returns the qty; once the day passes the reduction is permanent.
  Primitives: reserveFreezer, returnFreezer, passedDay, reconcileFreezer.
- Planning wizard ("plan" view) targets one of the next three weeks via `planWeek` state (1-3). All
  wizard placement (use-these-first chooseDay, placeSeasonalPick, placeFavePick, "Fill the rest"
  goWeeks, placedCatIds) follows planWeek. placeInNextWeek (demo conditional tasks) deliberately
  stays week 1.
- Reveal counters: `seasonalShown` and `favesShown` (both useState(6), stepped +6 up to 24). Seasonal
  Picks and Midweek Faves both render slice(0,shown) with a "Show N more" button, both sorted by
  useUpScoreFor*10 + dishSeasonalScore, tiebreak cookMin then id.
- Use-up matching: USEUP_CATEGORIES maps a generic word to member ingredients (pasta -> rigatoni/
  penne/etc.; greens -> spinach/kale/etc.). Helpers useUpCatMembers / ingMatchesUseUp / dishUsesUseUp.
  Autofill scoring: useUpUrgencyWeight (overdue/today 3, <=7d 2, else 1), useUpScoreFor,
  dishSeasonalScore, chooseBiased. Seasonal autofill draws only from in-season dishes.
  Decision on file: passata is kept SEPARATE from tomato in the category map.
- cookSuggestionsFor(name) returns [{id, name, ref, label, amt, cookMin, serves}] sorted by amount
  then cookMin. The cook-it-as rows show the recipe `ref` and a "{cookMin} min · Serves {serves}"
  line; Seasonal Picks and Faves also show the ref.
- Tick-undo: undoTask state + offerTaskUndo/runTaskUndo, with toggleDoneUndo / completeMaintUndo /
  dismissUserTaskUndo wrapping the home to-do checkboxes (shop, conditional tasks, later tasks,
  upkeep-due Done, user-task dismiss). One shared bottom toast (taskUndoTimer, 6s). Unticking does
  not toast; only completing/dismissing does.
- suggestMemory (useRef, keyed `${o}:${id}`): the last few dish names suggested on each day. suggest()
  excludes history + the current dish + this memory, and guards against re-offering the current dish
  when the pool has alternatives, so "Another" cycles variety. Cap is min(8, pool.length-1).
- Recipe browser type filter: browsePoolFor(type) narrows the Recipes list to the day's category
  (quick -> slot quick; faves -> favesSet; seasonal -> dishSeasonalScore>0), each falling back to the
  full catalogue when empty; fresh/unset show all. A catAll toggle ("Show all dishes") overrides the
  filter; openCatalogue resets catAll to false.
- Freezer item shape: {id, name, serves, qty, loc, goodFor, frozen}. `goodFor` = quality shelf life
  in months (3/6/9/12, default 6; set on the add form). Freezer list sorts by remaining shelf time
  (window - age); "use soon" when within ~30 days of the goodFor window, "past best" once over. Items
  saved before this change fall back to 6 until re-added. (Freezing keeps food safe indefinitely at
  -18C; these are quality windows.)
- Backup/restore (Upkeep tab): exportBackup snapshots every "de1:" localStorage key to a JSON file
  (raw key->string, so it round-trips exactly); onRestoreFile validates {app:"dinner-engine", data};
  confirmRestore writes the keys back verbatim, prunes stale de1: keys, and location.reload()s. State:
  restorePending, restoreErr. No token is in the app, so nothing sensitive is exported.

## Build and deploy procedure (exact, used all session)
Work on /home/claude/handoff/dinner-engine.jsx. Edit it with Python exact-string replaces that
assert an occurrence count; never loose str_replace on the CATALOGUE (use json.loads/dumps round-trip
for catalogue data).

1. Validate (fast, catches JSX errors):
   cd /home/claude/build && cp ../handoff/dinner-engine.jsx . && npx esbuild dinner-engine.jsx \
     --bundle --format=esm --jsx=automatic --external:react --external:react/jsx-runtime \
     --external:lucide-react --outfile=/tmp/check.js
2. Build (the build dir has node_modules: react@18, react-dom@18, lucide-react@0.383.0, esbuild,
   plus entry.jsx):
   npx esbuild entry.jsx --bundle --format=iife --minify --jsx=automatic --outfile=bundle.js
3. Splice into the LIVE shell (fetch meal-planner/index.html first): in Python,
   o=shell.index('<script'); c=shell.rindex('</script>');
   new = shell[:o] + '<script>\n' + bundle + '\n</script>' + shell[c+len('</script>'):]
   The shell has exactly one real </script>; a second '<script' substring is a string literal inside
   the bundle, so rindex is safe.
4. Commit via the GitHub Git Data API (Python urllib): get ref heads/main -> parent -> base tree ->
   POST blob(s) -> POST tree (base_tree + meal-planner/index.html, and recipes.json when the
   catalogue changed, in ONE tree so the two files stay atomic) -> POST commit -> PATCH refs.
5. Verify immediately via the Contents API with Bearer auth and Accept: application/vnd.github.raw at
   ?ref=<new SHA>, and assert committed == built. (raw.githubusercontent.com also works but lags a
   few minutes behind via CDN; the github.io URL is not on the allowlist.)

GOTCHAS:
- The minified bundle is essentially one line, so `grep -c` returns a line count (max 1-2), not an
  occurrence count. Use it only as a presence check.
- Minification unquotes object keys, so id:"rNNN" patterns vanish from the built HTML. Verify
  catalogue presence by recipe NAME strings, which survive minification.

## Recipe catalogue
Source of truth is the live app on GitHub: the embedded CATALOGUE array in dinner-engine.jsx (the
`ct` array in the built index.html), mirrored plain-text at meal-planner/recipes.json. Keep both in
sync, atomically, on every change. recipes-master.xlsx in project knowledge is an optional export
only.

- Current count: 250 recipes, r001 to r250. Next ID: r251.
- Sources: r001 RecipeTin Eats Tonight; r002-r038 Madhur Jaffrey's Indian Cookery; r039-r058 Gourmet
  Traveller Italian; r059-r077 Use It All (Cornersmith); r078-r095 Rosa Mitchell My Cousin Rosa;
  r096-r118 Gino D'Acampo Gino's Italian Escape: A Taste of the Sun; r119-r137 Ostro (Julia Busuttil
  Nishimura); r138-r163 Alison Roman Something from Nothing; r164-r227 RecipeTin Eats Tonight; r228-r250 Samsung Food web imports (Serious Eats, Gourmet Traveller, America's Test Kitchen, Bon Appetit, The Guardian, Hot Thai Kitchen, RecipeTin Eats, taste.com.au) - web recipes, ref format "Publication (domain)" (added
  by the recipe workstream chat). The jsx CATALOGUE is folded from live recipes.json; recipes.json
  refs are authoritative per recipe.

### Recipe schema (each catalogue entry)
{id, name, ref, serves, cookMin, slot, ings:[{q,u,i,s,sea,p}]}
- ref = "Book, p.NN" (author included where needed). Unreadable page ends with "(page to confirm)".
- serves = exactly as the book gives it ("4", "4-6", "6 (as a side)", "makes ~15"). No conversion.
- cookMin = whole minutes, always costed from raw even if the recipe says pre-cooked. Active
  sequential time only; concurrent "meanwhile" steps excluded; passive time (soak/marinate/rest/
  prove/chill) excluded.
- slot = "quick" if cookMin <= 30, else "fresh".
- ing fields: q quantity (number; store upper bound of a range, decimal for fractions, blank for "to
  taste"), u unit (blank for whole counts), i item (named as the thing you buy; drop "dried" on pasta
  shapes; fold near-duplicates into existing names), s staple (true ONLY for the locked six: vegetable
  oil, olive oil, water, black pepper, salt, white sugar), sea + p seasonal tag (item matches an app
  produce key -> sea true and p that key, else sea false and p empty). ASCII only.

### Adding recipes from photos (the loop that works)
1. Confirm the photos are actually present before reading (never fabricate; the Ostro false-start
   incident must not recur). Read recipes.json + index.html live from GitHub.
2. Transcribe per recipecataloguerules.pdf (project knowledge) and the project custom instructions.
3. Assign next IDs from r164 up, never reuse or renumber.
4. Tag produce against the app's produce keys. Flag any NEW produce not in the constant so it can be
   added to the seasonality data too (do not silently commit as sea=false and forget).
5. Inject into CATALOGUE via a json.loads/dumps round-trip (assert pre-count), rebuild, deploy, and
   write recipes.json in the same atomic commit.

## Shipped this session (29 Jun 2026), each its own commit
- Data fix (7184ba2898): page refs r064 p.154, r074 p.93, r094 p.132, r101 p.48 (index.html +
  recipes.json atomic). buildWeek now starts EVERY week blank with Friday = Night Off; removed unused
  DEFAULTS_SEEDED. Caveat: a phone that already saved this week's old demo types keeps showing them
  until the week rolls over (saved plans override defaults).
- Confirmed three earlier "scoped" items were already live: cookSuggestionsFor, slot-type defaults,
  "Themed (Seasonal)" -> "Seasonal" rename.
- Pass 1 (1cc52b7e18): item 7 seasonal-ingredient highlight in ingredient lists (in-season = ember,
  staple = faint); item 11b cookLabel leads with the ingredient name ("rigatoni, 400 g"); item 1
  Seasonal Picks explicit sort + cap 24 + "Show 6 more" (seasonalShown).
- Pass 2 (9cbd1d512e): item 11a USEUP_CATEGORIES + matcher helpers; item 4 use-up-biased autofill
  (urgency-weighted scoring + chooseBiased); seasonal-slot autofill now draws only from in-season
  dishes (fixed a summer dish landing on a July seasonal day).
- Pass 3 (7d7cac0375): item 9 wizard targets weeks 1/2/3 via planWeek + a week selector; item 8
  PLANNED WEEKS home block.
- Pass 3 polish (6b698f5d2f): PLANNED WEEKS is now a row of four horizontal blocks (this week, next,
  2 weeks, 3 weeks); a fully planned week shows a brighter border/fill, no n/7. Weekly shop task
  hidden when the list is empty. Plan-next-week to-do removed. Midweek Faves now mirror Seasonal
  Picks (favesShown 6 + show-more to 24, scored by use-up + seasonal).
- Pass 4a (4b2231d483): close (x) on the cook-it-as list (collapses without scrolling/picking);
  book + page shown on cook suggestions and Seasonal Picks (Faves already had it); item 10 freezer
  goodFor shelf life (3/6/9/12, default 6) driving use-soon / past-best and soonest-to-expire sort.
- Pass 5 (cdcb9301d8): item 5 backup/restore in Upkeep (export all de1: keys to JSON; validated
  restore with a confirm step that replaces everything and reloads). No token in the app.
- Five to-do fixes + catalogue recovery (59af1e556d, current): (1) cook-it-as suggestions show cook
  time and serves; (2) the use-up day picker shows the dish on a taken day and all day pickers show
  the full recipe name (no ellipsis); (3) ticking a home to-do item offers a 6s Undo toast;
  (4) per-day suggest memory so "Another" cycles variety instead of repeating; (5) picking a category
  on a day filters the Recipes browser to that category (quick/faves/seasonal), with a "Show all
  dishes" escape; fresh/unset still show all. This same deploy ALSO recovered 64 recipes: an interim
  build had reverted r164-r227 in index.html (see the rollback note in gotchas); the catalogue was
  re-folded from live recipes.json (227) with the five fixes kept, so index.html and recipes.json are
  back in sync at 227.

## Shipped this session (5 Jul 2026), one atomic commit
Five app-change items in a single build + deploy (dev/dinner-engine.jsx + meal-planner/index.html +
this doc; recipes.json unchanged, catalogue still 227).
- (1) Use-up matcher precision fix. ingMatchesUseUp no longer matches on a single shared token.
  Category members (pasta/greens) still match by exact name; otherwise EVERY literal (non-category)
  word of the use-up name must be present in the ingredient. Added cookLiteralWords; dishUsesUseUp
  and cookSuggestionsFor now pass literal words. Result: "white wine" no longer pulls white-rice
  dishes, colour/qualifier words stop over-matching. Tested on the live catalogue.
- (2) Meal Plan placed-dish fave moved onto the book/page line as a star-only toggle (filled violet =
  faved, muted outline = not); the "Fave"/"Faved" text is gone. Shows whenever day.dish.catId exists.
- (3) Meal Plan placed-dish action row is now icon-only, uniform 38x38 squares (new iconBtn style):
  Ingredients, Add to shop, Move, Edit, Clear. "Recipes" dropped from a placed dish (clear, then
  browse). Move uses ArrowUpDown (up/down) and still opens the day picker. Suggested-state
  Another / Use this kept as labelled buttons on their own line above the icon row.
- (4) To-do Tonight card: the meal name renders ALL CAPS via CSS textTransform on the name div. The
  "No dinner set" placeholder also uppercases; flagged to Dave, easy to scope to the name only later.
- (5) Night Off suggestion pool gained "Dry white toast" and "Drink ten to fifteen beers" alongside
  Takeaway / Leftovers (POOLS.off).

OPEN QUESTION for Dave: after the matcher fix, "tomato puree" matches nothing, because the catalogue
stores the concentrated product as "tomato paste" (15 dishes) and the thin one as passata. Decide
whether "tomato puree" should alias to tomato paste (UK sense) or passata (US sense) so it surfaces
dishes. Nothing added yet.

## Shipped this session (7 Jul 2026), one atomic commit
Seven UI / behaviour items in a single build + deploy (dev/dinner-engine.jsx + meal-planner/index.html
+ this doc; recipes.json unchanged, catalogue still 227). The ambiguous-amounts audit (bare "q" with
no unit, e.g. "Rosemary 1", "Parmesan 1") was explicitly PARKED by Dave, not done.
- (1) Plan-wizard section headers. New `sectionHead` style (SERIF, 800, 17px, uppercase, C.cream)
  replaces the small mono `eyebrow` on the three planning headers: USE THESE FIRST, MIDWEEK FAVES,
  SEASONAL PICKS. Top h1 ("Plan next week", 26) stays largest; body/ingredient text unchanged. Other
  eyebrow headers elsewhere (TONIGHT, THIS WEEK, etc.) deliberately left as the small mono style.
- (2) Dropped the coloured slot-type dot on the Midweek Faves and Seasonal Picks pick cards (it wrapped
  onto its own line on long titles and is redundant inside a labelled section).
- (3) Removed the colour-key legend row at the top of the Meal Plan week view (SLOT_ORDER map). The
  day-type pills already label themselves.
- (4) pickCatalogue (the Recipes browser) now sets a day type when the day had none: fave dish ->
  faves, else in-season dish -> seasonal, else quick slot -> quick, else fresh. A day that already has
  a deliberate type is left alone. The Midweek Faves / Seasonal Picks "Add to week" flows already set
  their type (placeFavePick/placeSeasonalPick) and still win outright.
- (5) Move-to-another-day picker is now a single-column list of full-width rows (weekday left, dish or
  "free" right), replacing the ragged wrap-grid. NOTE: the fave-place and seasonal-place day pickers,
  and the use-up "which day" step, still use the old wrap-grid; matched only the move picker per scope.
- (6) Adding one night's dish to the shop now offers the same hovering Undo toast as the tick-undo.
  addDishIngredients snapshots shopItems before writing and offerTaskUndo restores the whole list
  (needed because the add both inserts new items and merges amounts into existing ones).
- (7) Recipes browser no longer autofocuses its search box, so the phone keyboard stays down until you
  tap the field and you can scroll the list first. (Other add-item inputs keep their autoFocus.)

## Shipped this session (7 Jul 2026, second pass), one atomic commit
Four follow-up tweaks after the seven-item pass (dev/dinner-engine.jsx + meal-planner/index.html +
this doc; recipes.json unchanged, catalogue still 227).
- Dropped the coloured slot dot on the USE THESE FIRST urgent cards too (the earlier pass only did
  the Faves and Seasonal pick cards). No dot remains on any plan-wizard pick card.
- Made the remaining plan-wizard day pickers vertical to match the move picker: the use-up "which
  day" step (chooseDay), the Midweek Faves place picker, and the Seasonal place picker. All four day
  pickers now render as a single column of full-width rows (weekday left, dish or "free" right).
- Add-to-shop undo is now an inline icon, not the bottom toast. New state shopUndo {day, prev} +
  shopUndoTimer; addDishIngredients snapshots shopItems and sets shopUndo; an ember Undo2 icon appears
  at the end of that day's icon row for 5s; undoAddToShop restores the whole list. The global
  offerTaskUndo toast is untouched and still used for tick / maintenance / dismiss undos.
- Recipes browser now scrolls its day into view. Each week-view day card has id="plan-day-<day.id>"
  and a useEffect on catPickFor calls scrollIntoView({block:"center"}) via requestAnimationFrame, so
  opening Recipes centres that day instead of leaving it at the bottom with the list off-screen.

## Shipped this session (7 Jul 2026, third pass), one atomic commit
New Shop feature: a "By section" grouping (dev/dinner-engine.jsx + meal-planner/index.html + this doc;
recipes.json unchanged, catalogue still 227).
- Third shopMode alongside "onestop" and "best": "section". Renders like Best Shop (grouped headers +
  item count) but groups the whole list by Woolworths-style aisle instead of by store, for a one-shop run.
- Classifier: module-level SHOP_SECTIONS (12 aisles, "Other" last) + SECTION_RULES (ordered keyword
  rules, first match wins) + shopSection(name). groupedBySection mirrors groupedByStore, in section
  order, empty sections dropped. Rules were tuned against all 492 distinct non-staple ingredient names
  in the live catalogue: only 5 land in "Other" (tofu puffs, ratatouille, "seeds or nuts", skewers,
  bare "zest"), and known collisions are handled by rule order (butternut vs butter, prawns vs peeled
  tomatoes, ground/powder spices vs fresh, mustard seeds vs mustard, cooking wine vs wine, coconut
  milk/cream vs dairy, stock vs meat). It is a display-time sort only; it does not touch item data.
- Sections used: Fruit & Veg, Bakery, Meat & Seafood, Dairy & Eggs, Cans & Jars, Pasta Rice & Grains,
  Herbs Spices & Baking, Oils Sauces & Condiments, Nuts & Dried Fruit, Freezer, Drinks, Other. All
  tinned goods sit in one "Cans & Jars" aisle (not split into canned veg/fruit) per how the aisle runs;
  flagged to Dave in case he wants them split. Easy to retune: edit SECTION_RULES / SHOP_SECTIONS.

CURRENT LIVE COMMIT: this 7 Jul 2026 third pass (By section shop grouping; supersedes the earlier passes).

## Backlog status
- DONE: items 1, 4, 5, 7, 8, 9, 10, 11, plus the seasonal-slot autofill fix and the two UI tweaks
  (close-x, show ref).
- DROPPED by Dave: item 6 (cooked log) — "don't care about it".
- DROPPED by Dave (29 Nov 2026): item 3 (structured recipe data, e.g. passive time). cookMin stays
  as full cook time including unattended cooking. The app's purpose is good midweek meals, and
  seeing at a glance that a dish takes hours is enough to rule it out for a weeknight. Do not
  propose a passive-time field again.
- DROPPED by Dave (29 Nov 2026): item 2 defrost calendar event / .ics. The existing in-app
  "Defrost X tonight" nudge on the Tonight card stays as it is. Do not propose it again.
- Backlog is now empty. No outstanding feature work.
- Default freezer shelf life chosen by Dave: 6 months (already the app default).

## Data pending Dave's book lookup (still "(page to confirm)")
- r015 p.135, r029 p.158, r038 p.146 — guessed pages to verify against the book.
- r157 Buttered Tomato Soup — no page at all.
- Open flag: new produce **pineapple** (r234) not in SEASONALITY; committed sea:false, needs a Victorian window. Other non-seasonal items introduced: makrut lime leaves, Vietnamese mint, shiitake mushrooms (not tracked in SEASONALITY).

## Known code gotchas
- CSS stacking: a transform on a SwipeRow creates a stacking context that hides dropdowns behind
  rows. Use left positioning, never transform.
- Large str_replace into the CATALOGUE array can fail silently. Build new entries in a script and
  inject via a json.loads / json.dumps round-trip, asserting the expected pre-count first.
- STANDING FIRST STEP every session, before any build: fetch live meal-planner/recipes.json and
  confirm the jsx CATALOGUE count matches it. The recipe workstream is a SEPARATE chat that commits
  r-numbered recipes to this same repo in parallel, so the jsx in a handoff zip can be behind live
  within hours. If counts differ, re-fold the live recipes.json into the jsx CATALOGUE (json round-
  trip; r001-r163 etc. stay byte-identical, only new IDs are added) and rebuild from that.
- Incident on 29-30 Jun 2026 (do not repeat): a rebuild from a 163-recipe jsx reverted r164-r227 in
  index.html (recipes.json untouched, so the two went out of sync). Caught via the commit parent not
  matching the expected SHA. Recovered by folding live recipes.json (227) back into the jsx with all
  feature code preserved and redeploying. Also added a pre-commit guard that re-checks the live
  recipe count right before the index.html write. recipes.json plus GitHub history are the recovery
  path if the catalogue ever reverts again.
- The de1:pantry localStorage key is orphaned (Pantry tab was removed) and harmless; the backup will
  carry it through but nothing reads it.
