# Grocery List Generator
FutureReady Hack - Project #69 (Food & Agriculture)

A menu-driven Python terminal app that turns selected recipes into a **categorized (by store aisle), merged and scaled shopping list**. Pure standard library, Python 3.10+, no installs needed.

## Quick start
```bash
python main.py                      # launch the app
python -m unittest discover -s tests   # run the 14 tests
```
Optional virtual environment: `python -m venv .venv` then activate it (nothing to install).

## Features (mapped to the brief)
| Brief requirement | Where |
|---|---|
| Interactive terminal menu (ANSI colours, pagination) | `grocerygen/ui.py` |
| Defensive input validation (loop-until-valid, range checks) | `grocerygen/validation.py` |
| Core engine: scale servings, merge duplicates, convert units, group by aisle | `grocerygen/engine.py` |
| JSON persistence, atomic writes, corrupt/missing file recovery | `grocerygen/storage.py` |
| Search by keyword, category, ingredient | `grocerygen/search.py` |
| Executive summary (totals, averages, top ingredients, ASCII bars, status) | `grocerygen/summary.py` |
| Export to Markdown / TXT / CSV | `grocerygen/export.py` |
| Threshold warnings (huge batches, heavy items, very long lists) | `summary.check_warnings` |
| Bulk CSV import with row-by-row error log | `grocerygen/importer.py` |

## How the engine works
1. Each selected recipe is scaled by `servings wanted / recipe servings`.
2. Ingredients are merged by name + compatible unit (kg -> g, l -> ml, tbsp -> tsp for adding), then shown in friendly units (2000 g -> 2 kg, 9 tsp -> 3 tbsp).
3. Piece counts round **up** (1.5 onions -> 2).
4. Items are grouped by aisle: Produce, Dairy, Meat & Seafood, Pantry, Bakery, Frozen, Spices, Beverages, Other.

Different unit families (e.g. 2 tbsp sugar vs 100 g sugar) are intentionally kept as separate lines, because they can't be converted without density data.

## Data
- `data/seed_recipes.json` / `.csv` - 32 starter recipes. On first launch they are copied into `data/recipes.json`.
- `data/sample_import_with_errors.csv` - 2 valid recipes plus deliberate bad rows (negative/non-numeric quantity, unknown unit, missing name, bad category, servings out of range, duplicate recipe, quantity too large). Used for the import demo.
- Runtime files: `data/recipes.json`, `data/shopping_lists.json`. Exports and import error logs go to `exports/`.
- Set `GROCERY_DATA_DIR` to store data somewhere else. `python tools/make_seed.py` regenerates the seed files.

### CSV import format
`recipe_name, recipe_category, servings, ingredient, quantity, unit, aisle` - one row per ingredient.
Categories: Breakfast, Lunch, Dinner, Snack, Dessert, Beverage. Units: g, kg, ml, l, tsp, tbsp, cup, pcs, pinch.

## Suggested 5-minute demo
1. Launch `python main.py` and show the banner and menu.
2. **Add a recipe** (option 2): type a blank name, `0` servings, `abc` quantity - watch validation catch each one.
3. **Build a shopping list** (4): pick a few recipes (e.g. 8, 10, 18), see merged, aisle-grouped output; export as Markdown.
4. **Executive summary** (6): totals, category bars, top ingredients, warnings. Try 50 servings of one recipe to trigger warnings.
5. **Import CSV** (7): press Enter for the sample file; show the error log in `exports/`.
6. Exit, relaunch, and open **Saved lists** (5) to prove persistence.

## Project layout
```
main.py              entry point
grocerygen/          application package (ui, engine, storage, validation, ...)
data/                seed + sample datasets
exports/             generated reports and logs
tests/test_core.py   unit tests
tools/make_seed.py   seed data generator
```

## Ideas for next steps
Tkinter GUI, pantry "already have" deduction, cost estimates per aisle, Matplotlib charts of the summary.
