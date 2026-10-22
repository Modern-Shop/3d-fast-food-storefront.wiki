# FAQ

**Is this a real store?**
No. It is a concept store with mock data. You can build a working version for your business with [Selldone](https://selldone.com).

**Which browsers work?**
Any current browser with WebGL 2: Chrome, Edge, Firefox and Safari, on desktop and mobile.

**Does it need a GPU?**
It runs on integrated graphics. Shadows are the heaviest part; lower the shadow map size in `src/three/FoodStage.ts` for very low-end devices.

**Where are the 3D models?**
There are none. Every burger layer, pizza topping and texture is generated in code. See [[3D Engine]].

**Why do thumbnails appear a moment after load?**
They are rendered from the 3D models on idle time, then cached for the session.

**Can I use this code?**
Yes, under the MIT license.
