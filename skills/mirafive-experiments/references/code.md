# Writing variants into a site

The SDK answers which variant a visitor sees and keeps the answer the same for them. It needs
`@mirafive/web` 2.9.0 or newer (react, vue and astro 2.3.0; next, nuxt and tanstack 2.4.0), or the
current script tag.

## Contents

- The two calls
- React, Next.js and TanStack Start
- Vue and Nuxt
- Astro and plain pages with npm
- The script tag, Shopify themes included
- What goes wrong

## The two calls

`variant(key)` answers `"control"` or the key of another variant. It never fails and takes at most
0.8 seconds. It is `"control"` when the test does not run, MIRA cannot be reached or the answer is
late. `exposed(key)` reports that the person sees the test now. Call it for the control too, and only
where the difference is visible: a test further down the page calls it when that part scrolls into
view.

Compare with the keys of the variants and let everything else be the control. Then the site works
before the test starts, after it ends and without MIRA.

## React, Next.js and TanStack Start

```tsx
import { useVariant } from "@mirafive/react"; // or "@mirafive/next", "@mirafive/tanstack"

export function Hero() {
  const variant = useVariant("hero-video");
  if (variant === undefined) return <div className="hero" />; // keeps the place
  return variant === "video" ? <HeroVideo /> : <HeroPicture />;
}
```

The hook reports the exposure by itself, so use it in the component that shows the difference. Call it
once per test and pass the answer down.

## Vue and Nuxt

```vue
<script setup lang="ts">
const variant = useVariant("hero-video"); // import it from "@mirafive/vue"; Nuxt does by itself
</script>

<template>
  <div class="hero">
    <HeroVideo v-if="variant === 'video'" />
    <HeroPicture v-else-if="variant" />
  </div>
</template>
```

## Astro and plain pages with npm

```astro
<div id="hero" style="visibility: hidden"><HeroPicture /></div>
<template id="hero-video"><HeroVideo /></template>
<script>
  import { mira } from "@mirafive/astro/client";
  const hero = document.querySelector("#hero");
  const variant = await mira.variant("hero-video");
  if (variant === "video") hero.replaceChildren(document.querySelector("#hero-video").content);
  hero.style.visibility = "visible";
  mira.exposed("hero-video");
</script>
```

## The script tag, Shopify themes included

```html
<div id="hero">The picture</div>
<script>
  mira("variant", "hero-video", function (variant) {
    if (variant === "video") document.getElementById("hero").innerHTML = "The video";
    mira("exposed", "hero-video");
  });
</script>
```

Where a blocker stops the script tag, the callback never runs. So the control stands in the page and
is only replaced. Hide it before the answer only with a fallback that shows it again after 0.8
seconds.

## What goes wrong

- **The page jumps.** Keep the height of what changes, or test something below the first screen.
- **Both variants load.** Load the video, the picture or the widget of a variant only after the
  answer, else both are slow.
- **Search engines and link previews** see the control, which is right. Never redirect to a second
  address for a variant.
- **Prices.** Do not show two people different prices without the person's clear decision: ad
  platforms and price rules can object.
- **Banner answers late.** With a consent tool that loads slowly, returning visitors can see another
  variant. Load it before the site's own scripts.
