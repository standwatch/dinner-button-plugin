---
name: dinner-tonight
description: Find dinner for tonight from what is already in the kitchen with Dinner Button. Use for "what's for dinner", "what can I make with what I have", ingredients someone names, or a photo of a fridge or pantry.
---

# Dinner tonight

1. Call `what_can_i_cook_tonight`. Offer at most three choices, the household's own recipes first, each with its minutes, anything missing, and the `cook_link`.
2. If they named foods ("chicken, rice and broccoli"), call `find_recipes` with `ingredients`. It searches their recipes and Dinner Button's 1,000+.
3. If they sent a photo of a fridge, shelves or a receipt, list what you see. After they agree, call `add_to_pantry` with those foods, then go back to step 1.
4. If nothing fits, offer to write a quick recipe from what they have. Save it with `save_recipe` only after they agree, and say nobody has cooked it yet.
5. When they choose, call `plan_meal` for today. What the pantry doesn't cover goes on the list by itself. Offer the grocery cart if something is missing.

Never suggest a food in `foods_avoided`. If a request conflicts with that list, say so and offer a version without it.
