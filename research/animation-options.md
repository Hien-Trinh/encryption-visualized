# Animation and rendering options for step-driven visuals

Research for [issue #3](https://github.com/Hien-Trinh/encryption-visualized/issues/3). Sources checked 2026-12-02. This note lays out options and trade-offs; it does not pick one.

## What the visuals need

A visual is a list of steps. The user plays, pauses, steps forward and back, and seeks. Two scene shapes recur: a 4x4 grid of bytes transforming (AES state, SHA-256 words) and messages moving between actors (Diffie-Hellman, TLS 1.3 handshake).

Two different things get called "seek", and the options differ on them:

- **Step seek**: jump to step N and show its end state. Needs only "render state N"; any option can do it.
- **Time scrub**: drag a slider and see the animation mid-flight at any instant. Needs a controllable playhead.

Stepping **back** is the same split: either snap or animate to the previous step's state, or play the last step's animation in reverse.

## Summary

| | SVG/HTML + CSS transitions | Web Animations API (WAAPI) | Canvas 2D | Motion | GSAP |
|---|---|---|---|---|---|
| Kind | Native, declarative | Native, JS | Native, JS, immediate-mode bitmap | Library | Library |
| Play / pause | No pause in CSS itself; only through WAAPI (`getAnimations()`) | `play()`, `pause()` | Hand-written rAF loop | `play()`, `pause()` | `play()`, `pause()`, `resume()` |
| Step forward / back | Change state (class, attribute, custom property); browser animates to it. Interrupted reversals handled by spec | Per-animation `reverse()`, negative `playbackRate`; no built-in sequence | Hand-written | Set `time`; `speed = -1` reverses | `seek(label)`, `reverse()`, `nextLabel()`, `previousLabel()`, `tweenTo()` |
| Time scrub | Not natively | `currentTime` settable per animation; no group or sequence in Level 1 | Free if every frame is drawn from `t` | `time` settable, across a sequence in the hybrid build only | `seek()`, `progress()`, `time()` across a nested timeline |
| Licence | Web platform | Web platform | Web platform | MIT | Proprietary "Standard 'no charge' license" (Webflow); free incl. commercial use, with restrictions |
| Size (min+gzip) | 0 | 0 | 0 | 3.2 kB mini; ~22-25 kB hybrid `animate` | ~27.4 kB core |
| Version checked | CSS Transitions L1, WD 8 Jan 2026 | Web Animations L1, WD 5 Jun 2023; Baseline since Mar 2020 | Baseline since Jul 2015 | `motion` 14.14.0 | `gsap` 3.15.1 |
| Text stays in the DOM (selectable, accessible) | Yes | Yes | No | Yes | Yes |

## SVG or HTML with CSS transitions

Rendering is DOM (HTML grid or SVG); JS only changes state, and CSS animates the difference.

- **Trigger model.** "Instead of having property changes take effect immediately, you can cause the changes in a property to take place over a period of time" ([MDN, Using CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)). So "go to step N" is a state change, and stepping back is the same change in the other direction.
- **Interrupted steps.** The spec handles a transition reversed mid-way: the reversing transition is shortened in proportion to how far the first one got ([CSS Transitions Level 1, W3C Working Draft 8 Jan 2026](https://www.w3.org/TR/css-transitions-1/)). Mashing next/back does not need custom code.
- **No playhead.** CSS offers no pause, seek or rate control for transitions. Each running transition is exposed as a `CSSTransition`, which inherits from `Animation`, via `Element.getAnimations()` ([MDN, CSSTransition](https://developer.mozilla.org/en-US/docs/Web/API/CSSTransition), Baseline since July 2020), so pausing means reaching into WAAPI anyway.
- **Sequencing inside a step** (e.g. byte A moves, then byte B) is done with `transition-delay`, or by waiting on `transitionend`. `transitionend` does not fire if the transition is aborted ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)); `transitioncancel` covers that case ([spec](https://www.w3.org/TR/css-transitions-1/)).
- **Gotchas.** Transitions do not fire on an element's first style update after insertion or after `display: none` (needs `@starting-style` or a deferred change); animating to or from `auto` "should be avoided" ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)). The spec does not define when a style change event happens, so two state changes in one frame may collapse into one ([spec](https://www.w3.org/TR/css-transitions-1/)).
- **SVG specifics.** `transform` on SVG elements has a CSS property counterpart that takes priority over the attribute, with syntax differences between the two ([MDN, SVG transform](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/transform)). Geometry kept in attributes rather than CSS properties is outside what a transition can animate.

**Fit.** Grid of bytes: natural (cells are elements; colour, opacity and transform transition). Messages between actors: a translate on an element. Play is a timer advancing the step index; pause stops the timer but an in-flight transition finishes. Time scrub is not available.

**Pairing.** No-framework: toggle a class or `data-step` attribute. Component framework: the framework renders step N's state and CSS animates; nothing to clean up. This is the option that least cares which is chosen.

## Web Animations API

Native JS control over the same engine: the API "was designed to underlie implementations of both CSS Animations and CSS Transitions" and lets "the browser make its own internal optimizations without ... `Window.requestAnimationFrame()`" ([MDN, Using the Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API)).

- **Controls.** `Element.animate()` gives an `Animation` with `play()`, `pause()`, `reverse()`, `finish()`, `cancel()`, settable `currentTime` and `playbackRate`, `updatePlaybackRate()`, and a `finished` promise ([MDN, Animation](https://developer.mozilla.org/en-US/docs/Web/API/Animation); "Baseline Widely available ... since March 2020"). The spec: "The current time of an animation can be set to a new value to seek the animation" ([Web Animations Level 1, W3C Working Draft 5 Jun 2023](https://www.w3.org/TR/web-animations-1/)).
- **No timeline of animations.** Each `Animation` is independent. Level 1 says "A subsequent level of this specification will introduce the concept of group effects" ([spec](https://www.w3.org/TR/web-animations-1/)); MDN's guide coordinates several animations by hand, looping over an array or `document.getAnimations()` ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API)). A scrubbable multi-part step therefore means either a small hand-written sequencer (create every animation paused, with delays, and set `currentTime` on all of them), or only step-level control.
- **End state needs care.** Persisting results with `fill: "forwards"` is discouraged: the animation keeps consuming resources and outranks normal styles in the cascade. The recommended pattern is `await animation.finished; animation.commitStyles(); animation.cancel()` ([MDN, commitStyles](https://developer.mozilla.org/en-US/docs/Web/API/Animation/commitStyles)). Once styles are committed, "back" is a new animation, not a rewind.
- **Targets.** `animate()` is on `Element`, so HTML and SVG both work, for CSS-animatable properties.

**Fit.** Same DOM scenes as CSS transitions, with real pause and per-animation seek. The cost is the missing sequencing layer and end-state bookkeeping, both hand-written.

**Pairing.** No-framework: direct calls. Component framework: imperative calls on element refs inside effects; the developer owns cancelling on unmount and re-run.

## Canvas 2D

"The Canvas API provides a means for drawing graphics via JavaScript and the HTML `<canvas>` element" ([MDN, Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API); Baseline since July 2015).

- **Everything is hand-written.** There is no scene graph and no animation engine. The loop is `requestAnimationFrame`, whose callback rate "will generally match the display refresh rate", so progress must be computed from the timestamp; it is paused in background tabs ([MDN, requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)). Easing, interpolation, text layout and hit-testing are all the project's code, or a canvas library (MDN lists several).
- **Scrubbing is free in principle.** If each frame is a pure `draw(t)`, then pause, reverse and seek are just choices of `t`. This is the one option where time scrub costs nothing extra once the drawing code exists.
- **Accessibility and text.** "The `<canvas>` element is just a bitmap and does not provide information about any drawn objects"; "Canvas content is not exposed to accessibility tools like semantic HTML is"; "The pixels within a canvas element do not scale and can become blurry with magnification"; avoid "using them to render significant content without accessible backing markup" ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)). The visuals here are mostly text (hex bytes, message labels), which would not be selectable or readable by assistive technology without a parallel DOM.

**Fit.** Sixteen cells and a handful of messages are far below the element counts where canvas is chosen for performance. It works, but buys nothing the DOM options lack except trivially pure scrubbing, at the price of the most code and the weakest accessibility.

**Pairing.** No-framework: one `<canvas>` and a draw function. Component framework: a single ref-held element the framework does not manage; the framework adds little.

## Motion

Formerly Framer Motion / Motion One. `motion` 14.14.0 on npm, MIT ([npm registry](https://registry.npmjs.org/motion/latest); [LICENSE.md](https://github.com/motiondivision/motion/blob/main/LICENSE.md): "The MIT License (MIT)", "Copyright (c) 2024 Motion B.V.").

- **Two builds of `animate()`.** Mini (`motion/mini`): 3.2 kB, HTML and SVG styles through the browser's native animation engine. Hybrid (`motion`): 22 kB per the docs, adding sequences/timelines, independent transforms (`x`, `y`, `rotateZ`, `scaleX`) and SVG path drawing ([Motion docs, animate](https://motion.dev/docs/animate)). Bundlephobia's per-export measurement agrees on mini (`animateMini` 3.2 kB min+gzip) and puts the hybrid `animate` export at 25.3 kB; the whole package unshaken is 64.3 kB ([Bundlephobia](https://bundlephobia.com/package/motion)).
- **Controls.** `animate()` returns `play()`, `pause()`, `complete()`, `cancel()`, `stop()`, settable `time` (seek) and `speed` (`-1` reverses), read-only `duration`, and is awaitable. Passing an array makes a sequence whose controls act as one timeline, so one `time` scrubs the whole step or the whole visual; that is **hybrid only** ([docs](https://motion.dev/docs/animate)). There are no named labels in the documented controls; step boundaries would be times the project records.
- **Install.** npm, or a script tag loading an ES module from a CDN, so no build step is required ([Motion quick start](https://motion.dev/docs/quick-start)).

**Fit.** DOM scenes as above. The mini build is close to a thin convenience over WAAPI and has the same no-sequence gap; the hybrid build closes it and costs about as much as GSAP.

**Pairing.** No-framework: `animate()` on selectors or elements. React: first-party components via `motion/react` ([docs](https://motion.dev/docs/react)), declarative, state-driven, animating between rendered states. Vue: `motion-v` 2.13.0, MIT ([npm](https://registry.npmjs.org/motion-v/latest)). Of the two libraries, Motion has the deeper declarative framework integration; the React component's own bundle cost was not stated on the pages read (see Unverified).

## GSAP

`gsap` 3.15.1 on npm, zero dependencies ([npm registry](https://registry.npmjs.org/gsap/latest)). Core is 27.4 kB min+gzip (70.6 kB minified) ([Bundlephobia](https://bundlephobia.com/package/gsap)).

- **Licence.** Not open source. The npm licence field reads "Standard 'no charge' license: https://gsap.com/standard-license". Per the [licence page](https://gsap.com/community/standard-license/) (effective 30 April 2025, last modified 30 May 2025): GSAP is free including commercial use, and the formerly paid plugins are included; Webflow retains ownership; prohibited uses centre on tools that let users "build visual animations without code" in competition with Webflow, and on reverse engineering to build competing products; Webflow may amend the terms, with existing users able to stay on earlier versions under the earlier terms. An educational site that animates its own content is not in the prohibited category as written, but the project would depend on a proprietary licence whose terms the vendor can change for future versions.
- **Controls.** The Timeline is the closest match to "step-driven and scrubbable" of anything here: `play()`, `pause()`, `resume()`, `reverse()`, `restart()`, `seek(timeOrLabel)`, `progress(0..1)`, `time()`, `timeScale()`, plus `addLabel()`, `nextLabel()`, `previousLabel()` and `tweenTo(label)` ([GSAP Timeline docs](https://gsap.com/docs/v3/GSAP/Timeline/)). A label per step gives step forward/back; `progress()` bound to a range input gives time scrub.
- **Install.** npm, CDN script tag, or a zip with UMD and ESM builds; no build step required ([GSAP installation](https://gsap.com/docs/v3/Installation/)).

**Fit.** DOM scenes as above (it animates element styles and attributes; it does not render). Whole-visual scrubbing and labelled steps come built in.

**Pairing.** No-framework: its native habitat; GSAP describes itself as framework-agnostic. React: `@gsap/react` 2.1.2 (0.6 kB min+gzip) provides `useGSAP`, a replacement for `useEffect` that reverts animations on unmount through `gsap.context()`; needed because strict mode's double-run otherwise causes "duplicate, conflicting animations"; animations made in event handlers need `contextSafe()` ([GSAP React guide](https://gsap.com/resources/React/)). It stays imperative inside a framework: the timeline, not the framework's state, owns what is on screen.

## Trade-offs, stated plainly

- **The deciding question is whether v1 needs time scrub or only step seek.** With step seek only, CSS transitions cover play, step forward/back and jump with zero dependencies, and the browser handles interrupted reversals. With time scrub, something must own a playhead across many animations: a hand-written sequencer over WAAPI, a pure `draw(t)`, Motion hybrid, or a GSAP timeline.
- **Native versus library is a trade of code written for bytes shipped.** WAAPI has every per-animation control but no sequence or group (deferred to a later spec level), so the sequencing layer and end-state handling are the project's code. Motion hybrid and GSAP supply that layer for roughly 22-27 kB gzipped.
- **Motion versus GSAP.** Similar size once Motion's sequences are needed. Motion is MIT and has declarative React/Vue components; its documented controls have no labels. GSAP has the richer timeline (labels, `tweenTo`, nesting) but a proprietary, amendable licence and an imperative model inside frameworks.
- **Canvas** is the outlier: most code, least accessible, text not in the DOM, and its performance advantage does not apply at this scene size. Its one real strength is that scrubbing falls out of drawing from `t`.
- **No-framework versus component framework.** CSS transitions are indifferent to the choice. WAAPI and GSAP are imperative and need lifecycle cleanup inside a framework (GSAP ships a hook for it). Motion is the only option with a first-party declarative component API. None of the five requires a framework or a build step.
- **Options combine.** SVG or HTML is the rendering layer for four of the five; CSS transitions for step changes plus WAAPI for pausing is a coherent all-native mix, since transitions are already WAAPI `Animation` objects.

## Unverified

- **Motion hybrid size.** The docs say 22 kB; Bundlephobia measures the `animate` export at 25.3 kB. Not measured locally; treat as "22-25 kB".
- **Motion for React component size.** Not stated on the pages read; not measured.
- **Off-main-thread behaviour.** MDN says WAAPI lets the browser make its own optimisations but the pages read do not state which properties run on the compositor. Not relied on above.
- **GSAP licence reading.** The conclusion that this project falls outside the prohibited uses is a plain reading of the licence page, not legal advice.
- **No prototypes were built.** Claims about fit are derived from documented capabilities, not from running a grid or handshake scene in each option.
- **SMIL, CSS keyframe animations, View Transitions and other libraries** were out of the ticket's list and not examined.
