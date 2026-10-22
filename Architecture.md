# Architecture

```mermaid
flowchart TB
  subgraph Views
    B[BuilderView] --- CO[CheckoutView] --- O[OrderView]
  end
  subgraph State["store/order.ts"]
    D[(draft)] --> Q[activePriced]
    K[(cart)] --> QQ[quote]
    CK[(checkout)] --> QQ
  end
  subgraph Core
    PR[pricing.ts: priceItem / computeQuote]
  end
  subgraph Three["three/"]
    FS[FoodStage] --> SM[SandwichModel]
    FS --> PM[PizzaModel]
    FS --> JF[JellyField]
    TH[thumbs.ts studio]
  end
  SVC[services/catalog.ts] --> State
  Views --> State
  State --> PR
  D -->|buildFor| FS
  K -->|buildFor| TH
```

## Layers

**Catalog service** (`src/services/catalog.ts`) is the only boundary to a backend: `getMenu()`, `placeOrder()` and `getOrder()`. Today it is `mockCatalog`; see [[Connecting to Selldone]].

**Store** (`src/store/order.ts`) is a small reactive store with three pieces of state:

- `draft`: the item on the 3D bench. Every tweak re-prices it, but it is not in the cart.
- `cart`: only what the customer added with **Add to cart**. Identical configurations merge into one line.
- `checkout`: delivery method, zone, promo, tip, contact and payment choice.

Editing a cart line copies it onto the bench (`editCartItem`). **Update item** writes it back, **Cancel** restores the previous draft.

**Pricing** (`src/core/pricing.ts`) is pure functions. `priceItem()` prices one item; `computeQuote()` prices the cart with delivery, fees, tax, tip and ETA. Pricing never touches the DOM or Vue, so it can run on a server too.

**Build descriptors**: `buildFor(menu, item)` turns a cart item into a plain `Build` object (`bread`, `protein`, `layers` for sandwiches; `radius`, `crust`, `sauce`, `toppings` for pizzas). The 3D layer only ever sees these descriptors, never the catalog.

**3D stage** (`src/three/FoodStage.ts`) owns the renderer, lights, camera framing, orbit controls, poke-to-jiggle and model swapping. `setBuild()` diffs the new descriptor against what is on screen and animates only the difference. See [[3D Engine]].

## Pages

| Route | View | Notes |
|---|---|---|
| `#/` | `BuilderView` | Customizer, 3D stage with **Add to cart**, receipt |
| `#/checkout` | `CheckoutView` | Contact, fulfilment, time slot, payment, tip, promo, 3D tray |
| `#/order/:id` | `OrderView` | Confetti, simulated status timeline, final receipt |

Hash routing falls back to in-memory routing inside sandboxed frames where the URL cannot be changed.
