# Rezeptbox

A German recipe website for one person (the owner's mom), served by GitHub Pages.
She only reads it; the owner adds recipes by sending Claude screenshots, caption text or a dish name.
She likes simple, healthy food: lots of salads and raw dishes.

- `index.html`: the whole app (no build step). UI text is German, informal "du".
- `recipes.json`: every recipe, one array. This is the only file that changes when adding recipes.
- Favourites, "Heute gemacht" and the fridge list are saved only in her phone's browser (localStorage).

## Adding a recipe

1. Read the screenshots or text. Ignore hashtags, ads, emojis and "follow me" text.
2. Write the recipe in German, translating if needed. Convert cups, oz, lbs, tbsp and tsp to g, ml, EL and TL.
3. Append one object to `recipes.json` in the format below, then check that the file still parses:
   `python3 -c "import json;json.load(open('recipes.json'))"`.
4. Before adding, check for a duplicate (same dish or same `quelle` link). If there is one, ask the owner.
5. Commit with a message like `Rezept: Gurkensalat mit Dill` and push. The site updates in about a minute.
6. Tell the owner what you added, and what you guessed (quantities, time).

```json
{
  "id": "gurkensalat-mit-dill",
  "titel": "Gurkensalat mit Dill",
  "beschreibung": "Ein kurzer Satz, was es ist.",
  "portionen": 2,
  "zeit_min": 10,
  "zeit_geschaetzt": false,
  "zutaten": [
    {"menge": "1", "name": "Salatgurke", "key": "gurke", "basis": false, "optional": false},
    {"menge": "1 Prise", "name": "Salz", "key": "salz", "basis": true, "optional": false}
  ],
  "schritte": ["Gurke in dünne Scheiben schneiden.", "…"],
  "tags": ["roh", "salat", "schnell"],
  "quelle": "https://www.instagram.com/reel/…",
  "notiz": "",
  "erstellt": "2026-12-19"
}
```

### Field rules

- `id`: unique, lowercase, ASCII, hyphens (ä→ae, ö→oe, ü→ue, ß→ss). Never change an existing id, because her favourites are stored by id.
- `key`: the base ingredient, lowercase and singular, the way you'd name it in the fridge. This is what fridge search matches on.
  Examples: "rote Paprika" → `paprika`, "Kirschtomaten" → `tomate`, "Salatgurke" → `gurke`, "Rauke" → `rucola`,
  "Feta-Käse" → `feta`, "Frühlingszwiebeln" → `lauchzwiebel`, "Möhren" → `karotte`.
  Paprika is the vegetable (bell pepper); the spice is `paprikapulver`.
- `basis`: true only for pantry staples that are almost always at home: salt, pepper, oil, vinegar, water, sugar, honey, mustard, dried spices. These never count as "Fehlt noch".
- `optional`: true for ingredients the recipe calls optional or only for garnish.
- `zeit_min`: total minutes. If the post gives none, estimate it and set `zeit_geschaetzt: true`.
- `schritte`: short, clear steps in "du" form.
- `tags`: only from `roh, salat, schnell, warm, bowl, suppe, frühstück, snack, dressing, ofen, dessert, vegan, vegetarisch`.
  `roh` = nothing is cooked, baked or fried. `schnell` = 15 minutes or less.
- `bild`: optional photo path like `bilder/<id>.jpg`. If the owner sends a photo of the dish, crop away Instagram's like/comment icons,
  shrink it to at most 900 px a side (JPEG, quality 80) and save it in `bilder/` under the recipe's id.
- `quelle`: the Instagram link if known (https only), else `""`.
- `erstellt`: the date added, `YYYY-MM-DD`.
- If the post names a dish but has no recipe (it's only in the video), write a simple fitting recipe and say so in `notiz`
  ("Rezept ergänzt, im Video nicht genau angegeben.").
