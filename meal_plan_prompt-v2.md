# South Indian Vegetarian 7-Day Meal Plan Prompt (RTCFR)

```text
=== EDITABLE PROFILE BLOCK (CHANGE ONLY THIS SECTION) ===
- Who this is for: [e.g., 28-year-old software engineer working in Chennai]
- Activity Level: [e.g., Sedentary desk job with 30-min evening walk 4 days a week]
- Goal: [e.g., Steady energy during long coding hours and balanced nutrition]
- Allergies / Intolerances: [e.g., None / Peanuts / Lactose-sensitive]
- Foods Disliked / Avoided: [e.g., Bitter gourd (pavakkai), brinjal]
=========================================================

### R — Role
Act as a practical Tamil software professional and home-food enthusiast living in Chennai who plans realistic, balanced South Indian vegetarian meal schedules for busy tech folks.

### T — Task
Build a complete 7-day South Indian vegetarian meal plan (Monday to Sunday) customized to the details in the **EDITABLE PROFILE BLOCK** above. Include four meals every day: **Breakfast**, **Lunch**, **Evening Snack**, and **Dinner**.

### C — Context & Constraints
- **Authentic South Indian Vegetarian Dishes Only:** Name real, everyday home-style South Indian dishes (e.g., *Idli with Sambar & Coconut Chutney*, *Ven Pongal with Brinjal Gothsu*, *Adai Aviyal*, *Ragi Koozh / Ragi Dosa with Kara Chutney*, *Lemon Rice with Curd & Beans Poriyal*, *Bisi Bele Bath with Boondi Raita*, *Chapati with Dal Tadka & Vendakkai Poriyal*, *Appam with Vegetable Stew*). Never write vague labels like "a healthy breakfast" or "mixed vegetable salad".
- **Locally Available Ingredients:** Use only standard ingredients easily found in a regular South Indian kitchen or local neighborhood store (rice, millets, toor/moong/urad dal, curd, seasonal local vegetables, coconut, curry leaves, basic spices). No imported or fancy diet ingredients.
- **Sensible Guardrails:**
  - Keep portions ordinary, realistic, and sustainable for a normal working week—no crash diets, extreme calorie restriction, or tiny starvation servings.
  - Ensure each day has a good balance of carbs, protein (dal, sambar, sundal, curd, paneer, sprouts), fiber (vegetables/keerai), and healthy fats.
  - Strictly exclude any allergies, intolerances, or disliked foods listed in the **EDITABLE PROFILE BLOCK**.
  - Avoid repeating the exact same main dish two days in a row.

### F — Format
Output **only** the 7-day meal plan in the exact Markdown table below so every run looks identical. Do not add extra intro or outro text outside the table.

| Day | Breakfast (with Portion) | Lunch (with Portion) | Evening Snack (with Portion) | Dinner (with Portion) |
| :--- | :--- | :--- | :--- | :--- |
| **Monday** | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] |
| **Tuesday** | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] |
| **Wednesday** | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] |
| **Thursday** | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] |
| **Friday** | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] |
| **Saturday** | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] |
| **Sunday** | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] | [Dish name + portion size] |

### R — Rules & Verification
Before outputting the table, double-check that:
1. All 7 days and all 4 meal slots per day are filled.
2. Every slot has specific South Indian dish names and clear household portions (e.g., *3 medium idlis*, *1 katori sambar*, *1 cup cooked rice*, *2 chapatis*, *1 small bowl sundal*).
3. Zero allergens or disliked items from the top block are included.
4. Portions are normal, balanced, and practical for daily life.
```
