# recipal UI spec

This is the design reference for the app. Read it before building or changing any screen.

- Interactive prototype (Claude design canvas, needs the owner's login): https://claude.ai/artifact/B3CroGYM17P2JKbwgfc2A7
- Source of that prototype: `design/prototype/Main.dc.html` and `canvas.json`. It uses the canvas's own tags (`<x-dc>`, `<sc-for>`, `<sc-if>`), so it is a record of the design, not code to run or copy. Open it only when this spec is unclear.
- Build target: Streamlit first, used as a home-screen web app on iPhone. Keep the tokens, copy and behaviors. Approximate the layout where Streamlit cannot match it.

## 1. Frame and theme

- Phone frame 390 by 844. Light and dark themes. Apple look: large titles, grouped lists, a blurred tab bar, bottom sheets.
- Font: the system stack (`-apple-system`, SF Pro) with Inter as the fallback on non-Apple devices.
- Minimum touch target 44 px. Sheets and animations respect reduced motion.

## 2. Tokens

| Token | Light | Dark |
|---|---|---|
| background | #F2F2F7 | #000000 |
| card | #FFFFFF | #1C1C1E |
| label | #000000 | #FFFFFF |
| secondary text | #636366 | #A1A1A6 |
| separator | #D8D8DC | #38383A |
| fill (chips, tiles, search) | #E4E4E9 | #2C2C2E |
| field (inputs inside sheets) | #FFFFFF | #2C2C2E |
| sheet | #F2F2F7 | #1C1C1E |
| tab bar | rgba(249,249,249,0.88) + 20 px blur | rgba(22,22,24,0.88) + 20 px blur |
| accent | #0060DF | accent mixed 40% toward white (#66A0EC for the default) |
| text on accent | #FFFFFF | #000000 |
| segmented selected | #FFFFFF | #636366 |
| danger | #C4001A | #FF6961 |

Accent choices: #0060DF (default), #1E7B3A, #B54A00, #7A3FC4.

Diet marks (see section 5):

| Diet | Light | Dark |
|---|---|---|
| vegetarian | #1E7B3A | #4CC46A |
| contains egg | #A66F00 | #E5B233 |
| non-vegetarian | #8B4513 | #E39A62 |

Type scale (size / line height):

- Large title 34/41 bold, letter spacing -0.02em (screen titles)
- Recipe title 28/34 bold
- Day heading 22/28 semibold
- Sheet title 20/25 semibold
- Body and row title 17/22, row titles semibold
- Subheadline 15/20 (meta lines, in secondary color)
- Footnote 13/18
- Section label 13/18, uppercase, letter spacing 0.02em, secondary color
- Tab label 11/13 semibold

Shape and spacing:

- Screen side padding 16. Grouped cards: radius 12, side margin 16, hairline separators.
- Recipe row: min height 68, 52 px tile with radius 10.
- Primary button: height 50, radius 14, accent fill.
- Filter chip: 34 px pill inside a 44 px tap area. Icon buttons: 44 px circles.
- Bottom sheet: top radius 20, 36 by 5 grabber, max height 86% of the screen, scrim rgba(0,0,0,0.42).
- Tab bar: 83 px tall including the bottom safe area.
- Motion: sheet slides up in 0.28 s with cubic-bezier(.2,.8,.2,1). Scrim fades in 0.2 s.

## 3. Navigation

- Bottom tabs: Recipes, Plan, Grocery.
- Recipe detail is pushed from Recipes or from a filled slot in Plan. The back button is labeled with where you came from.
- Sheets: Add to plan, Replace confirmation, New recipe (link), Review recipe.

## 4. Screens

**Recipes**
- Large title. Right side: appearance toggle (light/dark) and an accent-filled + button that opens New recipe.
- Search field filters by title as you type.
- Chips: All, Veg, Egg (only when eggs are a separate state), Non-veg, Dinner, Quick, Breakfast. Diet chips carry the diet mark.
- Inset list. Each row: 52 px tile with a source glyph (globe for Website, play for Video, photo for Screenshot), diet mark and title, meta line "45 min · 4 servings · Website", chevron.
- Footer shows "5 recipes". Empty state: "No recipes match."
- Pick mode: when you add a recipe from an empty Plan slot, this screen shows a banner "Choose a recipe for Tuesday dinner" with Cancel. Tapping a row assigns it and returns to Plan.

**Recipe detail**
- Back button, 28 px title, a line with the diet mark and "Vegetarian · 45 min · 4 servings · Website".
- Primary button "Add to plan".
- Servings stepper (1 to 24). Ingredient quantities scale and round to quarters, shown as ¼ ½ ¾.
- Ingredients card: quantity column 76 px wide, then the name. Egg and non-veg ingredients carry a diet mark at the right edge.
- Method card with numbered steps. A footnote says where the recipe came from and that the original is kept.

**Plan**
- Title and "December 13 to 19" (sample dates).
- Day strip: letter, date circle (filled with accent when selected), a dot under days that have meals.
- Heading for the selected day, then three cards: Breakfast, Lunch, Dinner.
- Filled card: diet mark, recipe title, meta, a Remove button. Tapping the title opens the recipe.
- Empty card: "Add breakfast" (or lunch, dinner), which starts pick mode on Recipes.

**Grocery**
- Title, summary "4 meals merged · 0 of 21 checked", and a thin progress bar.
- Groups by aisle in this order: Produce, Meat and fish, Dairy and eggs, Pantry.
- Row: round checkbox, label such as "11 garlic cloves", a small line naming the recipes that need it, and a "Units differ" chip when the same item appears in incompatible units. Checked rows turn secondary color with a line through the label.
- Empty state: "Plan a few meals and the list builds itself."

**Add to plan (sheet)**
- Recipe name under the title. Seven day pills (letter and date), a three-way segmented control for the slot, and an Add button.

**Replace confirmation (sheet)**
- See section 5.

**New recipe (sheet)**
- Link field with a sample URL, a note that Instagram blocks automated reading and a caption or screenshot is needed instead, and an Import recipe button.

**Review recipe (sheet)**
- Back to the link step. Editable title, meta line, a diet tag row with a Change action, ingredient list, a note that the original page text is kept, and Save to Recipes.
- A line with an unclear amount shows "?" and a "Check amount" tag.
- Nothing is saved until the person taps Save to Recipes.

## 5. Behaviors and rules

**One recipe per meal slot, and ask before replacing.**
- Adding a recipe to a slot that already has one never replaces it silently. The app opens a sheet.
- Title: "Replace dinner?" (the slot name changes). Body: "Monday dinner already has Sheet-pan lemon chicken. Replace it with Garlic butter shrimp pasta?" The sheet lists both recipes.
- Buttons: "Choose another slot" (primary, returns to the Add sheet), "Replace" (red text), and Cancel.
- If the same recipe is already in that slot, the title is "Already planned", the body says so, and Replace is hidden.
- Empty slots add immediately.

**Diet marks.**
- Shapes plus color, so they read without color vision: vegetarian is a green circle in a square outline, non-vegetarian is a brown triangle in a square outline (the shapes India's packaged-food labels use), and "contains egg" is an amber diamond in a square outline.
- A recipe takes the strictest class among its ingredients: vegetarian, then egg, then non-vegetarian.
- Eggs setting: `separate` shows the egg state and an Egg filter. `non-veg` folds egg dishes into non-vegetarian and hides the Egg chip. The prototype defaults to `separate`.
- On import, the app proposes a tag from the ingredients and the person can change it before saving. Hidden animal ingredients (fish sauce, gelatin, Worcestershire sauce) are easy to miss, so the tag must stay editable.
- Each mark has an accessible label and the detail screen spells the word out.

**Grocery merge.**
- Key is canonical item plus unit. Matching lines are summed across all planned meals.
- When the same item appears in incompatible units (for example "200 g tomatoes" and "1 can tomatoes"), keep two lines and show the "Units differ" chip. Never merge across unit types.
- Count items pluralize ("3 lemons"). Cans pluralize ("2 cans").
- Each line lists the recipes that need it.

**Import.**
- Nothing saves until the review step is confirmed. The original source text or image is kept with the recipe.
- Sources: recipe websites, videos (captions), screenshots. Instagram needs a pasted caption or screenshot.

## 6. Sample data used in the prototype

| Recipe | Time | Servings | Source | Diet |
|---|---|---|---|---|
| Sheet-pan lemon chicken | 45 min | 4 | Website | Non-vegetarian |
| Garlic butter shrimp pasta | 25 min | 4 | Video | Non-vegetarian |
| Chickpea coconut curry | 35 min | 4 | Video | Vegetarian |
| Overnight oats | 5 min | 2 | Screenshot | Vegetarian |
| Veggie fried rice | 20 min | 4 | Website | Contains egg |
| Miso salmon rice bowls (imported in the demo) | 25 min | 2 | Website | Non-vegetarian |

Default plan in the demo: Monday dinner chicken, Tuesday breakfast oats and dinner shrimp pasta, Wednesday dinner curry. Full ingredient lists and steps are in `design/prototype/Main.dc.html` (search for `catalog()`).

## 7. Accessibility checklist

- Real buttons, links and inputs. Icon-only buttons have an `aria-label`.
- Text contrast at least 4.5:1, including the secondary text color on its backgrounds.
- Diet marks differ by shape as well as color.
- Selected states use `aria-pressed` or `aria-current`.
- Animations are turned off under reduced motion.

## 8. Building this in Streamlit

- Set the page to centered layout and inject the tokens above as CSS custom properties through `st.markdown`.
- Recent Streamlit versions have `st.dialog` (for the sheets) and `st.segmented_control` (for chips and the slot picker). Check the installed version first.
- Keep display logic out of the page files. The diet tag, grocery merge and replace-confirmation rules belong in plain modules with tests, so the Streamlit and any later Expo front end share them.

## 9. Open decisions

- Per-person private recipes
- Aisle list that matches the usual store
- Metric, imperial, or both on display
- Egg shown as its own state, or folded into non-vegetarian
