# Meal planning rules

`/meal-planner:plan-meals` reads this file on every run. Edit it to suit your household: add, change or delete anything.

## Planning period

- Fill the **next 7 days that have no meal**, starting tomorrow, looking up to 28 days ahead.

## Fixed meals

Use the exact recipe names from Airtable.

- **Sunday:** a roast, if there is one in the recipes.

<!-- To add your own, copy this line out of the comment and change it:
- **Friday:** "Frozen pizzas" with the side "French fries". Exempt from the repeats rule.
-->

## Hard rules (must hold)

1. **Easy days get easy meals.** If a day has `Easy Day? = Yes`, only recipes with `Difficulty = Easy` can go there. A recipe with no Difficulty never goes on an easy day.
2. **Hard meals at weekends.** `Difficulty = Hard` only on Saturdays, Sundays and bank holidays.
3. **No chicken two days running**, unless one of the two is a roast chicken.
4. **No repeats** within 7 days before or after, counting meals already planned.
5. **Variety:** at least 1 `Veggie` and 1 `Fish` meal in each calendar week (Monday to Sunday). If the days left in a week can't cover it, say so.

## Preferences (break these before any hard rule)

- Prefer meals used least recently in the last 28 days.
- Vary the protein through the week.
