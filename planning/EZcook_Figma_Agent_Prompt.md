# EZcook: Prototype Improvement Prompt for Figma Agent

Apply the changes below to the existing EZcook prototype. Keep the current screens and flow, and update them as described. The theme in section 0 applies to every screen.

## 0. Theme and visual direction

The prototype has a Filipino kitchen identity, not a generic app template.

Logo: the approved EZcook logo stays exactly as it is, with navy #1B3A7A for the chef hat and orange #F08A24 for the shelf and "EZ." Do not recolor, redraw, or resize it beyond its current proportions.

Palette:
- Logo orange #F08A24: accent for "use soon" and expiry warnings, and the active tab underline.
- Turmeric yellow #E8A317: "Best match" tags and the "Cook now" card.
- Banana-leaf green #3E6B3A: primary buttons and section headings.
- Logo navy #1B3A7A: secondary text links.
- Cream #FBF6EC: page background.
- Deep brown #3B2A1E: body text.

Typography:
- A display serif for screen titles and recipe names, such as Fraunces or Playfair Display.
- A clean sans-serif for body text, labels, and buttons, such as Inter or Nunito.
- Size steps: titles 28, section headings 18, body 15, labels 12.

Layout and components:
- Recipe cards: a full-width photo at the top, with the name and tags below. Use large photos on cards and small photos in lists.
- Pantry: plain rows with a thin divider, not boxed cards.
- Cook now: one highlighted turmeric card at the top of Home.
- Status: colored text or a small dot for each item. Filled tags are used only for "Best match" and "Use soon."
- Section divider: a simple banana-leaf line illustration between Home sections.
- Icons: custom line icons for pantry, recipes, shopping, and home, in one line weight.
- Logo on Home and Login, unchanged.
- Every screen is 390 x 844 pixels.

## 1. Recipe categories

Add two filters to the Recipes and Filter screens:
- Origin (one per recipe): Local (Filipino) or International.
- Meal type (one per recipe): Breakfast, Main dish, Soup, Snack, Dessert, or Drinks.

Each recipe card shows its origin and meal type as small text tags. The Filter screen combines both, for example "Local" and "Dessert."

## 2. Sample recipes

- 15 to 20 Local recipes, including adobo, sinigang, tinola, pancit canton, ginisang gulay, and at least two desserts such as leche flan.
- 10 to 15 International recipes, including at least two desserts and a few breakfast and snack options.
- One standard spelling for each ingredient, such as "cornstarch" and "garlic," so matching is consistent.

## 3. Matching example

- The pantry contains eggs, cornstarch, and sugar.
- The Recipe matches screen shows Leche Flan (Local, Dessert) with 3 of 4 ingredients, missing milk.
- An international custard-style dessert shows the same match, with its own missing items.
- Filtering by Dessert, then by Local, shows only Leche Flan.
- Adding or removing a pantry item updates the match counts.

Build this as a scripted sequence of fixed screens.

## 4. Full flow

- Connect the full flow: add items, see matches, filter by category, open a recipe, add missing items to the shopping list, and mark the recipe as cooked.
- Rank recipes by ingredients on hand, and move items expiring within 3 days to the top of the list.
- Use realistic sample data, not placeholder names.
- The Planned features page lists the stretch features. The Support the developers screen is labeled as prototype only.

## 5. Ingredient and dish pictures

- Replace the letter tiles in the ingredient picker with pictures, each labeled with the ingredient name below it.
- Add one dish photo to each recipe, shown on the Home card, the Recipe matches card, and the Recipe details screen.
- Name each picture file after its standard ingredient or recipe name, so the label and the file match.
- Avoid pictures that show brand labels.

## 6. Competitor-informed improvements

Apply these as design guidance. Keep the EZcook logo, theme, and screens distinct.

Adopt:
- Only show recipes the user can make now, on Home and Recipe matches.
- Multi-select ingredient filter on the Pantry or Filter screen.
- A "Do you have...?" section on Recipe matches for recipes one ingredient short, with the missing item named.
- Category cards on the Recipes screen (origin and meal type), with a count on each, such as "Local: 12 recipes."
- Green chips for owned ingredients and grey chips for ingredients the user does not have, in the pantry and ingredient picker.
- A "My Pantry" and "See Recipes" action at the bottom of the Pantry screen.
- A recipe photo on each row, with the title, cooking time, and a save button.

Avoid:
- Lost data: show the saved pantry clearly, with a "Your data is saved" note on the Pantry screen.
- Repeated recipes: show each recipe once, even when it matches several filters.
- Missing synonyms: show that "almond butter" can count toward "almonds" and "butter" where the matching rule allows it.
- Unclear states: add a loading state and an empty state on every list screen.

Do not copy SuperCook's layout, colors, emoji icons, or wording.

## 7. Output

For each change, list the screens updated, what the user sees, the sample data used, and whether the behavior is scripted in the prototype or will be working in the code. Apply section 0 first, then update the screens in the order of the flow.
