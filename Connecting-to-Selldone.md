# Connecting to Selldone

Jelly Bites is a concept store. To run it as a real business, back it with [Selldone](https://selldone.com).

## The boundary

```ts
export interface CatalogService {
  getMenu(): Promise<Menu>;
  placeOrder(payload: { items: CartItem[]; checkout: CheckoutState; quote: Quote }): Promise<PlacedOrder>;
  getOrder(id: string): Promise<PlacedOrder | null>;
}
```

`src/services/catalog.ts` exports `activeCatalog`. Today it points at `mockCatalog`; replace it with your implementation in `src/services/selldoneCatalog.ts`.

## Mapping plan

| Jelly Bites | Selldone |
|---|---|
| `Product` (recipe) | A product with its default configuration |
| `OptionGroup` / `Choice` (bread, size, crust, sauce) | Product variants or options |
| `Ingredient` with a price per extra portion | Add-ons / customisations on the line item |
| `DeliveryZone`, `FeeConfig` | Shipping methods and fees |
| `Promo` | Coupons |
| `placeOrder()` | Basket → checkout → payment |
| `getOrder()` | Order status for the tracking page |

Keep each item's 3D `model` key (for example `pickles` or `sauce:mayo`) in product or add-on metadata, so the 3D stage knows what to draw.

## Pricing

`computeQuote()` stays useful as the instant, optimistic estimate while the customer builds. The server quote should be the source of truth at checkout.
