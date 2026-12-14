![The shape of a sign](../../_img/header-shape.jpg)

# `sign.shape` Specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

A `sign`'s `shape` property unambiguously describes the form of its display surface.

## Properties

| Property              | Type | Description                                                      |
| --------------------- | --- | ---------------------------------------------------------------- |
| `sign.shape.type`     | Value | The type of the `sign`'s form, selected from the taxonomy below. |
| `sign.shape.geometry` | Text | Geometry data, describing the form of the `sign`.                |

## `sign.shape.type`

IDs will be assigned to this taxonomy once the feedback period ends.

| `sign.shape.type`   | Description                                                                                                    | Example                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `planar.rectangle`  | A flat, rectangular `sign`, applicable to the vast majority of OOH inventory.                                  | ![A flat rectangular sign](../../_img/shape-planar-rectangle.jpg)     |
| `planar.irregular`  | A flat `sign` with a non-rectangular outline.                                                                  | ![A shaped flat sign](../../_img/shape-planar-irregular.jpg)          |
| `angled.horizontal` | Two or more flat panels joined as one visual canvas  at vertical folds, e.g. a corner `sign`.                  | ![A corner sign](../../_img/shape-angled-horizontal.jpg)              |
| `angled.vertical`   | Two or more flat panels joined as one visual canvas at horizontal folds, e.g. a wall that turns into a canopy. | ![A sign folded vertically](../../_img/shape-angled-vertical.jpg)     |
| `curved.horizontal` | A `sign` that curves from left to right.                                                                       | ![A horizontally curved sign](../../_img/shape-curved-horizontal.jpg) |
| `curved.vertical`   | A `sign` that curves from top to bottom.                                                                       | ![A vertically curved sign](../../_img/shape-curved-vertical.jpg)     |
| `cylinder`          | A `sign` that wraps around to form a whole cylinder.                                                           | ![LED columns](../../_img/shape-cylinder.jpg)                         |
| `freeform`          | Any other form, including `signs` that curve in two directions.                                                | ![The Sphere, Las Vegas](../../_img/shape-freeform.jpg)               |

## Guidance Notes

- A `sign` with both straight folds and curves is `curved`.
- A rectangular `sign` that is tilted or not level is still `planar.rectangle`. Describe the tilt with `sign.location.pitch` and `sign.location.roll`.
- A cylinder that does not form one complete, continuous `sign` is `curved`.
- If `sign.shape.type` is empty, the shape is unknown, data consumers ***must not*** assume `planar.rectangle`.

## `sign.shape.geometry`

- Units follow `sign.dimensions.units` (centimetres, or inches when `imperial`).
- The origin of shape geometry is the `sign`'s bottom-left corner, as seen from the front. For `cylinder` the origin is the centre of the base. The geometry is placed in the world by `location`.
- Geometry paths are written as the `d` attribute of an [SVG path](https://www.w3.org/TR/SVG2/paths.html#PathData), e.g. `M 0 0 L 300 0`, not as a full SVG document.
- x runs right and y runs up, so paths drawn from the bottom-left origin use positive numbers. This is the opposite of SVG, where y runs down.

| `sign.shape.type`   | Format                                                                                                                    | Example (centimetres)                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `planar.irregular`  | A closed path tracing the outline, **seen from the front**, within the `width` × `height` box.                            | <img src="../../_img/shape-geometry-planar-irregular.svg" width="160" alt="An irregular outline"><br>`M 0 0 L 400 0 L 400 150 L 200 300 L 0 150 Z` |
| `angled.horizontal` | An open path tracing the bottom edge, **seen from above**, from left to right. It contains only straight segments (`L`).  | <img src="../../_img/shape-geometry-angled-horizontal.svg" width="160" alt="A bottom edge with one fold"><br>`M 0 0 L 600 0 L 900 300`             |
| `angled.vertical`   | An open path tracing the left edge, **seen from the left**, from bottom to top. It contains only straight segments (`L`). | <img src="../../_img/shape-geometry-angled-vertical.svg" width="160" alt="A left edge with one fold"><br>`M 0 0 L 0 300 L 200 400`               |
| `curved.horizontal` | As `angled.horizontal`, **seen from above**, but may contain curves (`Q`, `C` or `A`).                                    | <img src="../../_img/shape-geometry-curved-horizontal.svg" width="160" alt="A bottom edge with one curve"><br>`M 0 0 L 1200 0 Q 1600 0 1600 400`   |
| `curved.vertical`   | As `angled.vertical`, **seen from the left**, but may contain curves (`Q`, `C` or `A`).                                   | <img src="../../_img/shape-geometry-curved-vertical.svg" width="160" alt="A left edge with one curve"><br>`M 0 0 L 0 300 Q 0 400 100 400`       |
| `cylinder`          | The **diameter**, as a single number.                                                                                     | <img src="../../_img/shape-geometry-cylinder.svg" width="160" alt="A circle, the cylinder seen from above"><br>`120`                               |
| `freeform`          | A URL to a [USD/USDZ](https://openusd.org) or glTF file at real-world scale.                                              | <img src="../../_img/shape-geometry-sphere.svg" width="160" alt="A sphere"><br>`https://example.com/sphere.usdz`                                   |


-------
## Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
