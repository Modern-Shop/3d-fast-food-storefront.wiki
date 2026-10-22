# Shopping Flow and Pricing

<p align="center"><img src="https://raw.githubusercontent.com/modern-shop/3d-fast-food-storefront/main/docs/media/receipt.jpg" alt="Receipt after Add to cart" width="80%"></p>

## Flow

1. **Build:** pick a recipe, then customize. The bench item (the *draft*) is priced live on the **Add to cart** button.
2. **Add to cart:** the draft is copied into the cart. An identical configuration increases that line's quantity instead.
3. **Edit:** click a receipt line to load it back onto the bench. **Update item** is enabled once something changes; **Cancel** restores the previous draft.
4. **Checkout:** contact, delivery / express / pickup, zone, time slot, payment, tip and promo code.
5. **Track:** the order page shows a simulated timeline and the final receipt.

## Item price

```text
unit  = basePrice × sizeMultiplier
      + Σ (option.price − defaultOption.price)             e.g. charcoal bun +0.80
      + Σ max(0, qty − defaultQty) × ingredient.price × (pizza ? sizeMultiplier : 1)
total = unit × quantity
```

Removing a default ingredient is free but still printed (for example "No Red onion"), so the kitchen sees it.

## Order quote

| Line | Rule (mock data) |
|---|---|
| Promo | `JELLY10` 10% off food · `WELCOME5` $5 off over $25 · `FREESHIP` free delivery |
| Pickup discount | 5% |
| Delivery | $1.99 + $0.55 per km after 2 km; free over $40 |
| Long distance | +$2 beyond 10 km |
| Express | +$2.99 and a shorter ETA |
| Small-order fee | $1.50 under $12 |
| Service fee | 3%, capped at $3 |
| Tax | 8% of food + service + small-order fee |
| Tip | 0 / 10 / 15 / 20% of food |

ETA is the slowest item's prep time, plus 2 minutes per extra unit, plus travel time for the zone.

All values live in `src/data/menu.ts`, so a backend can replace them without touching the UI.
