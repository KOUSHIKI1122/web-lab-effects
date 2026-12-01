<p align="center">
  <img src="assets/banner.svg" alt="Web Effects Lab: animated hyperspace tunnel banner" width="100%">
</p>

<p align="center">
  <img alt="vanilla js" src="https://img.shields.io/badge/vanilla-JS-ffd84a?style=flat-square&labelColor=140f52">
  <img alt="no dependencies" src="https://img.shields.io/badge/dependencies-0-ff6a4d?style=flat-square&labelColor=140f52">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-ece7fa?style=flat-square&labelColor=140f52">
</p>

# Web Effects Lab

[**Try it live →**](https://koushiki1122.github.io/web-lab-effects/)

Five pointer and scroll effects built from scratch with canvas, CSS and a few lines of JavaScript. No frameworks, no build step. Each effect sits next to a short note on what your visual system is doing while you watch it, which makes this a small neuroaesthetics sketchbook as well as a code demo.

## The effects

| Effect | How it works | What your brain is doing |
| --- | --- | --- |
| **Hyperspace** | Canvas starfield projected from one point; hold to warp | Expanding optic flow from a focal point reads as forward motion |
| **Liquid cursor** | A fading brush mask composited over hidden art with `destination-in` | The trail acts like a short-lived afterimage of where you looked |
| **Word morph** | 6,200 additive particles sampled from text, swirled by a curl field, then sprung into the next word (Synapse, Memory, Curiosity, Dissolve) | A cloud of light points is still grouped and followed as one object |
| **Day and night reveal** | A liquid, Catmull-Rom blob in `clip-path: path()` follows the pointer with two lagging trails and turns a sunlit scene into a starry one | Sudden change inside a moving boundary pulls attention |
| **Cylinder carousel** | CSS 3D ring with generative card art, drag, scroll and arrow-key control, card snapping and angle-based shading | Cards turning in depth are a strong cue for 3D shape |

## Run it

```bash
git clone https://github.com/KOUSHIKI1122/web-lab-effects.git
cd web-lab-effects
python -m http.server 8000   # or just open index.html
```

Then visit `http://localhost:8000`.

## Project layout

```
web-effects-lab/
├── index.html          # all five effects, one file
└── assets/
    └── banner.svg      # animated banner (SMIL, renders on GitHub)
```

## Design notes

- Palette: paper `#ece7fa`, ultramarine `#2b22e0`, deep `#140f52`, coral `#ff6a4d`, butter `#ffd84a`
- Type: Bricolage Grotesque, with a system sans fallback
- Film-grain overlay, a blend-mode cursor and a side dot navigation tie the sections together
- `prefers-reduced-motion` is respected: the tunnel, carousel autoplay and particle shimmer stop on their own

## Ideas to add next

- Genie scroll and 3D product flip
- Click momentum on 3D objects with Three.js
- A tiny eye-tracking study: do people look at the effect or the label first?

## Credits

Effect list inspired by a short video of ten website effects. All code here is original.

## License

MIT, © Koushiki Roy
