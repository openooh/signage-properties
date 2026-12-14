![The dimensions of a sign](../../_img/header-dimensions.jpg)

# `dimensions` specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `dimensions` of a `sign` describe the physical size of the `sign`, and its height above the ground.

## Properties

| Property                    | Type | Notes and Guidance                                                                                                                                                                                                                                                                         | Example              |
| --------------------------- | --- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------- |
| `sign.dimensions.units`     | Value | centimetres \| imperial                                                                                                                                                                                                                                                                         | centimetres               |
| `sign.dimensions.width`     | Measurement | Width of the visible area of the `sign`.<br><br>When `centimetres`, a number of centimetres.<br><br>When `imperial`, feet and inches, with feet marked `'` and inches marked `"`. Fractions of an inch ***must*** be written as `a/b`, e.g. `3 1/4"`. Any fraction may be used. | 123.45<br>12' 3 4/5" |
| `sign.dimensions.height`    | Measurement | The height of the visible area of the `sign`, with the data provided in the same format as `sign.dimensions.width`                                                                                                                                                                         | 123.45<br>12' 3 1/4" |
| `sign.dimensions.elevation` | Measurement | Distance between the bottom edge of the `sign`, and the lowest accessible point within the viewshed, with the data provided in the same format as `sign.dimensions.width`                                                                                                                  | 123.45               |
| `sign.dimensions.diagonal`  | Number | Diagonal size of the screen in inches, as specified when sold, whatever `sign.dimensions.units` is, used only when the `sign.medium` is typically described in diagonal sizes, eg. `digital.lcd`                                                                                                                                         | 85                   |
| `sign.dimensions.class`    | List | A comma-separated list of named size classes, from the [dictionary of size classes](../../registries/size-classes.md). A class does not replace the measured width and height. | `48_sheet` |

## Measuring `signs` that are not flat

For every `sign.shape.type` except `planar.*`, `sign.dimensions.width` and `sign.dimensions.height` are measured **along the surface**: the size of the content the `sign` displays, not the straight-line distance between its edges.

For `cylinder`, the width is the circumference.

## Elevation and levels

Elevation is never negative.

- When `sign.location.level.index` is set, elevation is measured from the **floor of that level** to the bottom edge of the `sign`.
- When `sign.location.level.index` is empty (e.g. outdoors), elevation is measured from the lowest accessible point within the viewshed, as above.

See *Floors and Indoor `signs`* in the [Location specification](../location/location.md) for examples.

## `sign.dimensions.class`

Size classes are the trade names for standard sizes. Each class has a nominal visible size, but real `signs` vary, so always record the measured `sign.dimensions.width` and `sign.dimensions.height` as well. A `sign` may belong to more than one class, e.g. a UK roadside screen sold as a `48_sheet`.

The accepted values are listed in the [size classes registry](../../registries/size-classes.md).

-------
## Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
- 2026-12-14 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - Moved the table of accepted values to the [size classes registry](../../registries/size-classes.md)
