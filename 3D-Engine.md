# 3D Engine

<p align="center"><img src="https://raw.githubusercontent.com/modern-shop/3d-fast-food-storefront/main/docs/media/customize.jpg" alt="Exploded view of a burger" width="80%"></p>

Everything you see is generated at runtime with [three.js](https://threejs.org). There are **no model, texture or image files**.

## Procedural food

| Technique | Used for |
|---|---|
| Lathe profiles + noise displacement | Buns, patties, plate, crust, sauce drops |
| Disc meshes with radial warps | Lettuce ruffles, sauce splats, melted cheese, egg white |
| Canvas textures | Crumb grain, grill marks, tomato and pickle slices, pepperoni, bacon, wood |
| Vertex colours | Bun browning, crust leopard spots, cheese bubbles, lettuce veins |
| Instancing | Sesame seeds, pizza toppings, confetti |

Helpers live in `src/three/geometry.ts` (`lathe`, `displace`, `warp`, `weldNormals`, `planarUV`, `vertexColors`) and `src/three/noise.ts` (Perlin noise and fBm).

## The jelly field

`src/three/jelly.ts` patches every food material's vertex shader through `onBeforeCompile`. In world space it adds:

- **Shear:** the stack leans by `shear × h²`, so the top moves most
- **Wobble:** a radial breathing wave travelling up the stack
- **Ripple:** a vertical wave spreading from a poke or a landing point

`JellyField` drives those uniforms with damped springs (`src/three/anim.ts`). Adding a layer, poking the food or spinning the camera kicks the springs. The shadow depth material gets the same patch, so shadows wobble too.

## Sandwich stack

`SandwichModel` keeps one node per layer, keyed like `pickles#1` or `patty:beef#0`. On each build it diffs the keys: new layers pop in with an elastic scale, removed layers pop out, and every layer's height follows its own spring. Hovering an ingredient (or adding one) raises `explode`, which spreads the layers apart and lifts the bun so you can see inside.

## Pizza

`PizzaModel` scales crust, sauce and cheese with a springy radius when the size changes. Toppings are `InstancedMesh` sets placed with Mitchell's best-candidate sampling, so the first *n* points are always well spread and adding more fills gaps instead of reshuffling. New pieces fall from above and squash on landing.

## Thumbnail studio

`src/three/thumbs.ts` owns a second, off-screen WebGL renderer. It builds a part, recipe or cart item, freezes the jelly uniforms, frames the real silhouette (sampled vertices, not a bounding box) and saves a transparent PNG. Jobs run on idle time and are cached in memory. Sauces are photographed in a ceramic ramekin with a piped swirl.

## Performance notes

- One shadow-casting key light (2048² map, PCF)
- Pixel ratio capped at 2; rendering pauses when the canvas is off-screen
- Geometry is built once per layer and disposed when the layer leaves
