# meal-planner

A Claude Code plugin that plans your family's evening meals in Airtable and turns the plan into a shared Apple Reminders shopping list.

| Command | What it does |
|---|---|
| `/meal-planner:setup` | Connects or creates your Airtable base and writes your settings |
| `/meal-planner:add-recipe` | Adds a recipe from a link or pasted text |
| `/meal-planner:plan-meals` | Fills the next 7 empty days, following your rules |
| `/meal-planner:shopping-list` | Adds up the ingredients and updates your list |

Add `--dry-run` to the last two to see the result without changing anything.

## You need

- A Mac, for Reminders
- [Claude Code](https://claude.com/claude-code)
- An Airtable account and its command-line tool: `npm install -g @airtable/mcp-cli`
- The [apple-pim](https://github.com/omarshahine/apple-pim) plugin
- Optional: [`imsg`](https://github.com/openclaw/imsg), to send each plan to someone by iMessage

## Install

```
/plugin marketplace add magammon/family-meals
/plugin install meal-planner@family-meals
/meal-planner:setup
```

## Your files

Setup writes three files to a folder you choose. Plugin updates never touch them.

- `meal-planner.json`: settings. It may hold a phone number, so don't publish it.
- `meal-planning-rules.md`: pizza night, easy days, how often to repeat a meal.
- `shopping-rules.md`: what you buy every week.

## What it can change

It creates and updates rows in your meal planner, and adds, updates and deletes the reminders it created itself. Reminders you add by hand, and days that already have a meal, are left alone.
