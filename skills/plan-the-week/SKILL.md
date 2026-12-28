---
name: plan-the-week
description: Plan several dinners and price the groceries in one go with Dinner Button. Use for "plan my week", "plan four dinners", "what should we eat this week", or planning dinners and filling the cart together.
---

# Plan the week

1. Call `get_kitchen_summary` for the household's size, busy nights, foods avoided and what is already planned.
2. Call `draft_dinners_and_cart`. With nothing else it picks a dinner for each open night in the next 7 days, quick ones on busy nights. Pass `nights` for certain dates, `recipe_ids` for dinners they named (find ids with `find_recipes`), and `extra_items` for other things to buy. It changes nothing.
3. Show the draft: each dinner and its night, and the cart's headline and estimated total. Mention anything that needs their choice, and any dinner with `store_does_not_have` (offer another dinner for that night).

**When nights are already planned.** If the answer is `drafted: false` because every night has a dinner, or a dinner shows `already_planned_that_night`, ask the person: replace those dinners, or pick other nights? To replace, draft again with those `nights` and `replace_planned: true`. Then the total is for the new dinners in place of the old ones, and saving takes the old ones off the plan. Never leave two dinners on a night unless they ask for that.
4. Change it if they ask (another draft with different `recipe_ids` or `nights`).
5. After one clear yes, call `save_dinner_draft` with the `draft_id`, then `send_list_to_store_cart`. If the total changed since the draft, show it again first.
6. Say what happens next: the cart is filled, and they pick a time and pay with the store.

With no Kroger-family store, the draft has no prices. Save it, then use `get_list_for_store` for their store.

To change one planned dinner later, use `change_planned_meal` (move it, change servings, mark it made). "Undo that" is `undo_change`. Ask first for both.
