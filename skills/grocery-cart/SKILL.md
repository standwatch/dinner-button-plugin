---
name: grocery-cart
description: Price a grocery list and fill a King Soopers, City Market, Smith's, Fred Meyer, Ralphs, Fry's or other Kroger-family store cart with Dinner Button, or hand the list over for Walmart, Costco, Instacart, Amazon and other stores. Use when someone wants groceries priced, added to a cart, or a shopping list built.
---

# Grocery cart

1. Call `get_kitchen_summary`. Read `store` and `shopping_preferences`. If `store.connected` is false, share `connect_link` first: nothing can be sent until the person connects their store once.
2. Put what they asked for on the list with `add_to_shopping_list`. A planned dinner's ingredients are already there; never add them by hand.
3. Call `preview_store_cart`. Tell the person the headline: how many items, the estimated total, anything that needs their choice (share its `choose_link`), anything the store can't sell right now, and any stand-in for a usual product.
4. Only after a clear yes, call `send_list_to_store_cart`. For one or two things, pass `items` to both calls.
5. Say what happens next: it only filled the cart. They pick a pickup or delivery time and pay with the store.

If it says items were already sent in the last 7 days, ask: only the new ones (`mode: "new"`) or everything again (`mode: "all"`).

**Another store.** Walmart, Sam's Club, Costco, Instacart, Amazon and Whole Foods are not connected, so there are no prices and no cart. Call `get_list_for_store` with the store and give the person the text and the page it returns. They, or the store's own assistant, add the items and check out.

Follow `shopping_preferences` without asking item by item. Never suggest a food in `foods_avoided`.
