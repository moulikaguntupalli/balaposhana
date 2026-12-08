# BalaPoshana AI

**Andhra Toddler Protein, Iron & Fiber Planner** for ages 1 to 3, built around Guntur and Andhra Pradesh home cooking.

Live app: https://moulikaguntupalli.github.io/balaposhana (after you turn on GitHub Pages, see below)

## What it does

- **Daily nutrient tracker.** Protein, iron and fiber bars for the selected day against goals for 12–18 months, 18–24 months and 2–3 years, plus an iron-absorption tip.
- **24-hour timetable.** Wake-up to wake-up, color-coded for meals, snacks, naps and milk feeds. A wake-time slider shifts the whole day, and you can choose 2, 1 or no night milk feeds. It also checks that milk stays at least an hour away from iron-rich meals.
- **Recipe library.** 24 toddler-safe Andhra recipes (chicken, egg and plant-based) with exact protein, iron and fiber per serving, ingredients, steps, texture notes for each age and an absorption tip. Search and filter by diet or nutrient.
- **Weekly planner.** A Monday to Sunday plan you can edit, with a grouped grocery list.
- **AI assistant (Poshi).** Answers questions on iron, chicken preparation, milk spacing, constipation, naps and night-feed weaning, and links to the matching recipes. It runs in the browser with no API key.

## Run it

The whole app is one file, `index.html`. Open it in a browser, or host it free with GitHub Pages:

1. Go to **Settings → Pages** in this repo.
2. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`.
3. Save. The site goes live in a minute or two.

## Tech notes

- Plain HTML, CSS and JavaScript with no build step and no dependencies.
- Fonts (Plus Jakarta Sans, Instrument Serif, Inter, JetBrains Mono) load from Google Fonts, with system fallbacks.
- Choices (age, day, wake time, plan) are saved in the browser's local storage.
- The assistant is a local rule-based engine (`localEngine` and `Assistant` in the script). To use Claude instead, replace `Assistant.ask` with a call to your own server that uses `@anthropic-ai/sdk`. Never put an API key in the page.

## Safety

This app gives general guidance for healthy toddlers. Nutrient values are estimates per small serving. It does not replace your pediatrician, especially for allergies, poor weight gain, anemia or medical conditions. Recipes use boneless skinless chicken, no red chili powder, and no salt under 2 years. Never give honey before 12 months, whole nuts, or hard chunks to young children.
