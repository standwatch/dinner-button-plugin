---
name: groceries-home
description: Put groceries away in the Dinner Button pantry after a shopping trip or a store order arrives, so the pantry stays right. Use for "my groceries came", "I'm back from the store", "put my groceries away", or "we didn't get the lemons".
---

# Groceries are home

1. Ask how they shopped if it isn't clear: a store order that was sent to the cart, or a trip where they ticked items off the list.
2. Tell them what will go in the pantry, and ask.
3. After a yes, call `add_to_pantry` with `from_order: true` for a store order, or `from_cart: true` for what was ticked off at the store. Add anything else they name with `items`.
4. If something didn't come ("no lemons"), call `mark_out_of_pantry` for it. A staple that is out goes back on the list by itself.
5. Offer use-by dates for anything that spoils, and set them with `add_to_pantry` `items` (`use_by`).
6. Offer two or three dinners they can make now with `what_can_i_cook_tonight`.
