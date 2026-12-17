# Anime.js

> Last verified: 2026-12-17 · Applies to: Anime.js 5.1.0 · Status: verified
> Sources: [Anime.js documentation](https://animejs.com/documentation/), [Anime.js homepage](https://animejs.com/), [Anime.js npm package](https://www.npmjs.com/package/animejs), [Anime.js repository](https://github.com/juliangarnier/anime)

Anime.js is a lightweight JavaScript animation engine for CSS, SVG, HTML,
WebGL, WebGPU, and Canvas2D. It is a good fit for orchestrated UI motion,
staggered reveals, DOM/SVG transitions, and animation timelines. Do not use it
where a CSS transition or Web Animations API is sufficient.

## Install and import

```bash
npm install animejs
```

```js
import { animate, createTimeline, stagger } from 'animejs'
```

- The current API uses ESM named imports. Do not copy v3 examples that call a
  global `anime({ ... })`.
- For smaller bundles, import from subpaths such as `animejs/animation`,
  `animejs/timeline`, and `animejs/utils`.
- In Vue/Nuxt, call animations after the component is mounted and clean up on
  unmount. During SSR, there is no DOM to animate.

## Animation basics

- Targets can be a CSS selector, DOM elements, a JavaScript object, or an
  array of targets.
- Animatable properties include CSS properties and transforms (`x`, `y`,
  `scale`, `rotate`, ...), opacity, colors, CSS variables, object properties,
  HTML attributes, and SVG attributes.
- Values can be numbers, units, relative values, colors, function-based values,
  or keyframes. Arrays can express a sequence.
- Playback settings include `duration`, `delay`, `ease`, `loop`, `loopDelay`,
  `alternate`, and `reversed`; methods include `play()`, `pause()`,
  `reverse()`, `restart()`, `seek()`, `cancel()`, and `revert()`.

```js
import { animate, stagger } from 'animejs'

animate('.card', {
  x: ['-2rem', '0rem'],
  opacity: [0, 1],
  delay: stagger(80),
  duration: 500,
  ease: 'out(3)',
})
```

## Timelines and stagger

```js
import { createTimeline } from 'animejs'

const tl = createTimeline({ defaults: { duration: 750 } })

tl.label('start')
  .add('.square', { x: '15rem' }, 500)
  .add('.circle', { x: '15rem' }, 'start')
  .add('.triangle', { x: '15rem', rotate: '1turn' }, '<-=500')
```

- Timelines sequence animations and let positions be absolute times, labels,
  or relative offsets. Use labels and modest offsets rather than huge arrays
  of millisecond constants.
- `stagger()` produces time or value offsets for a group of targets. It can
  stagger delays, durations, values, and timeline positions; grid staggering
  is available for two-dimensional layouts.
- Use `await`/`then()` for sequence joins only when you need JS sequencing.
  Let one timeline own the choreography when possible.

## Larger features

- **Scroll observer**: trigger or synchronize animations with scroll position.
- **Layout API**: animate layout changes, including CSS display changes and
  enter/leave transitions.
- **Draggable**: pointer-driven drag interactions with release/inertia options.
- **SVG**: shape morphing, line drawing, and motion paths.
- **Text**: splitting text into lines/words/chars and text scramble effects.
- **Scope**: keep animations scoped to a root and respond to media queries;
  useful in component-based apps.
- **Three.js adapter**: animate 3D objects and materials through an adapter.

Use these when they replace hand-written animation state; do not import the
entire toolkit for one simple fade.

## Vue and Nuxt integration

- Start animations in `onMounted` / after the DOM exists; avoid calling them
  during setup or on the server.
- Keep animation instances and timelines in component scope. Revert or cancel
  them in `onBeforeUnmount` if the component may unmount mid-animation.
- Use `createScope` when animations should be limited to a component root and
  cleaned up together.
- Prefer `transform` and `opacity` for performance. Animating layout properties
  can trigger reflow on every frame.
- Respect `prefers-reduced-motion`: skip or reduce non-essential motion. A
  motion-safe default is better than making users find a setting.
- Avoid creating an animation per item for very large lists. Use CSS or a
  targeted timeline; measure before adding more animation work.

## Sources

- [Anime.js documentation](https://animejs.com/documentation/)
- [Getting started](https://animejs.com/documentation/getting-started)
- [Timeline documentation](https://animejs.com/documentation/timeline)
- [Stagger utility](https://animejs.com/documentation/utilities/stagger)
- [Anime.js npm package](https://www.npmjs.com/package/animejs)
- [Anime.js repository](https://github.com/juliangarnier/anime)
