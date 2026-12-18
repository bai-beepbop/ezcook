# EZcook: Prototype Improvement Prompt

Use this prompt to improve the EZcook prototype so it looks and behaves as close as possible to the real app. Do not change the existing screens until the team approves each change.

## Project context

EZcook is a mobile-first web app (installable as a PWA) that helps students and young adults living on their own decide what to cook using the food they already have. The app tracks pantry items and expiry dates, matches them to recipes, shows what is missing, and builds a shopping list.

Target user: students and young adults living on their own, often with small kitchens, limited money, and little cooking experience.

Visual style: clean and friendly. Primary colors are dark green (#2E5E4E) and navy (#1B3A7A). Use orange (#E07A2E) for highlights and warnings, and cream (#F7F3E9) for the background. Use rounded cards, soft shadows, clear headings, and simple icons. Design every screen at 390 x 844 pixels. Keep the EZcook logo on the Home and Login screens.

## 1. Recipe categories

Add two category filters that appear on the Recipes and Filter screens.

Origin (choose one per recipe):
- Local (Filipino)
- International

Meal type (choose one per recipe):
- Breakfast
- Main dish
- Soup
- Snack
- Dessert
- Drinks

Each recipe card should show its origin and meal type as small tags. The Filter screen should let users combine both filters, for example "Local" and "Dessert."

## 2. More recipes in the prototype

Expand the sample data so every category shows results:
- 15 to 20 Local recipes, including adobo, sinigang, tinola, pancit canton, ginisang gulay, and at least two desserts such as leche flan.
- 10 to 15 International recipes, including at least two desserts and a few breakfast and snack options.
- Use one standard spelling for every ingredient (for example, "cornstarch" and "garlic") so matching works the same way for every recipe.

## 3. Matching example to show in the demo

Show how the matching works with a simple example:
- If the pantry contains eggs, cornstarch, and sugar, the Recipe matches screen should show Leche Flan (Local, Dessert) with 3 of 4 ingredients, missing milk.
- An international custard-style dessert should show the same match, with its own missing items.
- When the user filters by Dessert, then by Local, only the local recipe should appear.
- The match count should update when an item is added or removed from the pantry.

Show this as a scripted scene in the prototype, with fixed screens for each step. Plan for a working version of this matching in the code.

## 4. Closer to the real app

- Connect the screens so a user can follow the full flow: add items, see matches, filter by category, open a recipe, add missing items to the shopping list, and mark the recipe as cooked.
- Show the match results with the same logic as the real app: rank recipes by ingredients on hand and boost items that expire within 3 days.
- Use realistic sample data from the recipe sources, not placeholder names.
- Keep the Planned features page for stretch features, and keep the Support the developers screen labeled as prototype only.

## 5. Ingredient and dish pictures

- Replace letter placeholders in the ingredient picker with pictures, each labeled with the ingredient name below it.
- Add one dish photo to each recipe, shown on the Home card, the Recipe matches card, and the Recipe details screen.
- Match every picture to its standard name, so the image file name, the label, and the recipe name are the same.
- Use photos with a free license (for example, Unsplash, Pexels, or Wikimedia Commons), and record the credit for each one.
- Avoid pictures that show brand labels unless we have permission.

## 6. Recipe sources and records

Use three main sources:
1. FNRI Philippine Food Composition Tables (DOST-FNRI) for Filipino ingredient names and standard units.
2. One established Filipino cookbook or food website for local recipes. Rewrite the steps in our own words and credit the source.
3. TheMealDB for international recipes, after checking its terms. If its terms do not allow our use, use the USDA FoodData Central for ingredient names and rewrite recipes from one tested international site.

Record each recipe and photo in a shared source log with these columns: ID, standard name, category (origin and meal type), source, license, date accessed, and image file.

## 7. Team roles for the data work

- Benedict: keeps the main source log and records each recipe's source as he adds it.
- Civ: checks licenses and writes the photo credits.
- Clifford: updates the progress tracker when the source log is complete for each category.
- Kingsley: checks the recipe data against the database structure when it is loaded (week 5).
- Arnel: matches photos to their names and confirms each image against the ingredient or dish.

## 8. Presentation goal

Present the prototype as a full walkthrough of the system: categories, more recipes, the egg, cornstarch, and sugar matching example, pictures for ingredients and dishes, and the shopping list. Keep the demo under the time limit, with each step shown in a few taps.

## Output expected

For each change above, describe:
- which screens change,
- what the user sees,
- what sample data is needed, and
- what is still scripted and what will be working in the code.
