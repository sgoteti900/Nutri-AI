# Nutri-AI

# Nutri: my personal weekly meal planner

I built Nutri because planning healthy meals every week takes way too long. You take a quick quiz on how you eat (vegan, vegetarian, or meat and fish), your goal (lose, maintain or gain weight), your body stats and how active you are. Nutri turns your answers into daily calorie, protein, carb and fat targets, then builds a full week of meals sized to fit them, with portion suggestions and real recipes from [TheMealDB](https://www.themealdb.com). Don't like a meal? Swap it, reshuffle the whole week, or change your targets anytime.

## Project structure

```
Nutri/
├── index.html    (page structure)
├── styles.css    (design)
├── meals.js      (the meal list)
└── app.js        (quiz + planner logic)
```

- **index.html:** the page layout; the quiz card, day picker, week table, meal browser and recipe pop-up. It loads the other three files.
- **styles.css:** colors, fonts, spacing, dark mode and the phone layout.
- **meals.js:** my meal list; 66 meals, each tagged with diet type, meal time (breakfast, lunch/dinner or snack), calories, protein, carbs, fat and its TheMealDB recipe ID. Want to add a meal? Just add a line here.
- **app.js:** the brains of the app:
  - the quiz, plus the Mifflin–St Jeor formula that turns answers into daily targets
  - the weekly planner, which scores meals against each meal's share of the day's targets, picks portion sizes and avoids too many repeats
  - swapping meals, editing targets and saving progress in the browser
  - fetching recipes, photos and steps from TheMealDB's free API

## Running it

You don't need a server, or a database; just open `index.html` in any browser. To put it online, upload the folder to a free static host like GitHub Pages or Netlify.

## Notes

- Nutrition numbers are per-serving estimates for planning, not medical advice.
- I'm using TheMealDB's test key (`1`), which is meant for development. Before a public launch, I'll switch to a supporter key.
