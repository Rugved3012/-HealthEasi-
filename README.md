# HealthEasi

**Eat healthy, stay healthy.** HealthEasi shows the healthier dishes and zero-sugar drinks at India's fast food chains, with the full nutrition for each one, a meal score, and a food log.

**Try it live: [healtheasi.vercel.app](https://healtheasi.vercel.app)**

Project **06/60** in the Nikita & Rugved series · [All our projects](https://nikita-rugved.vercel.app)

## Features

- **35 chains, 272 dishes and drinks.** McDonald's, KFC, Burger King, Subway, Domino's, Pizza Hut, Starbucks, Haldiram's, Wow! Momo, California Burrito, Biryani By Kilo, Goli Vada Pav, Keventers and more, shown as an outlet grid.
- **Veg / Vegan / Non-veg toggle.** Uses the Indian veg and non-veg marks.
- **Full nutrition label on every dish.** Calories, protein, carbs, fat, fibre, sugar, sodium, calcium and iron, plus a health score, an ordering tip, and suggestions like adding chicken, paneer or chana when protein is low, or a salad when fibre is low.
- **Zero-sugar drinks and coffee & tea** tabs, shown under any food type.
- **Search and sort** by healthiest, most protein, fewest calories, least sugar or most fibre.
- **Compare two dishes** side by side, with the better value in each row marked.
- **My plate with a meal score.** A five-part ring (protein, fibre, veggies, smart carbs, low sugar & salt) with an A–E grade in the middle, and what to add to complete the meal.
- **Daily goal.** Calorie and protein targets, with presets for losing weight, maintaining and building muscle.
- **Profiles and food log.** Name-only profiles saved on the device. Log plates or add your own entries, such as home food.
- **Calendar with streaks.** Each day is coloured by its grade, and a streak counts healthy days.
- **Weekly cheat allowance.** 1–3 planned cheat meals a week that never break your streak.

## Run it

It's one HTML file with no build step. Open `index.html` in a browser, or use the live version at https://healtheasi.vercel.app (deployed on Vercel from `main`).

## Notes

- Nutrition values are approximate, per serving. They come from the chains' published nutrition information where available and from standard recipes otherwise. Menus change by city and season, so check the outlet's own nutrition card before ordering.
- Profiles and logs are stored in the browser's localStorage. There are no passwords or accounts, and clearing browser data removes them.
