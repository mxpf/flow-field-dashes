# Flow Field Dashes

A small generative canvas study inspired by rotating dash-field animation references.

The artwork keeps each dash fixed on a grid while its angle is driven by a moving mathematical field. The result is a looping surface of strokes that can shift between flow fields, radial spokes, concentric ripples, traveling waves, vortex patterns, slipstreams, bow waves, and vanishing-point pushes.

**[Open the study](https://maxpfennig.haus/flow-field-dashes/)**

![Flow Field Dashes interface](docs/preview.png)

The interface exposes enough of the underlying system to make it playable without turning the experiment into a general-purpose design tool. Presets can be saved locally or encoded in a shareable URL, and any frame can be exported as PNG or editable SVG.

## Run

Open `index.html` in a browser.

## Controls

- `Pause` freezes the animation.
- `Export PNG` saves the current frame.
- `Export SVG` saves the current frame as editable vector lines.
- `Save`, `Load`, and `Delete` manage named presets in browser storage.
- `Share URL` copies a link containing the current configuration.
- `Pattern` switches between flow, radial, ring, wave, vortex, slipstream, bow-wave, and vanishing-push formulas.
- `Line thickness` switches between uniform, wave-band, radial-ring, and spiral-band stroke weighting.
- `Speed`, `Organic easing`, `Field pull`, `Wave scale`, `Grid density`, and `Thickness strength` tune the motion and composition with either sliders or exact numeric inputs.

## License

MIT
