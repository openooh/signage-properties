![The dimensions of a sign](../../_img/header-dimensions.jpg)

# `dimensions` specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `dimensions` of a `sign` describe the physical size of the `sign`, and its height above the ground.

| Property                    | Type | Notes and Guidance                                                                                                                                                                                                                                                                         | Example              |
| --------------------------- | --- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------- |
| `sign.dimensions.units`     | Value | centimetres \| imperial                                                                                                                                                                                                                                                                         | centimetres               |
| `sign.dimensions.width`     | Measurement | Width of the visible area of the `sign`.<br><br>When `centimetres`, a number of centimetres.<br><br>When `imperial`, feet and inches, with feet marked `'` and inches marked `"`. Fractions of an inch ***must*** be written as `a/b`, e.g. `3 1/4"`. Any fraction may be used. | 123.45<br>12' 3 4/5" |
| `sign.dimensions.height`    | Measurement | The height of the visible area of the `sign`, with the data provided in the same format as `sign.dimensions.width`                                                                                                                                                                         | 123.45<br>12' 3 1/4" |
| `sign.dimensions.elevation` | Measurement | Distance between the bottom edge of the `sign`, and the lowest accessible point within the viewshed, with the data provided in the same format as `sign.dimensions.width`                                                                                                                  | 123.45               |
| `sign.dimensions.diagonal`  | Number | Diagonal size of the screen in inches, as specified when sold, whatever `sign.dimensions.units` is, used only when the `sign.medium` is typically described in diagonal sizes, eg. `digital.lcd`                                                                                                                                         | 85                   |
| `sign.dimensions.class`    | List | A comma-separated list of named size classes, from the [dictionary of size classes](#signdimensionsclass) below. A class does not replace the measured width and height. | `48_sheet` |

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

| Class | Region | Nominal size (cm, width by height) | Description |
| :-- | :-- | :-- | :-- |
| `4_sheet` | UK | 101.6 by 152.4 | A portrait poster, common in malls and rail stations. |
| `6_sheet` | UK | 120 by 180 | A portrait poster, typically on a totem or bus shelter. Includes screens of the same size. |
| `12_sheet` | UK | 304.8 by 152.4 | A landscape poster, common in rail stations. |
| `16_sheet` | UK | 203.2 by 304.8 | A portrait poster, common on rail and underground platforms. |
| `32_sheet` | UK | 406.4 by 304.8 | A landscape poster. |
| `48_sheet` | UK | 609.6 by 304.8 | The standard large roadside poster. Includes screens of the same size. |
| `96_sheet` | UK | 1219.2 by 304.8 | A double width roadside poster. |
| `bulletin` | USA | 1463 by 427 | The standard large roadside format, nominally 48 by 14 ft. Sizes vary, from around 36 by 10 ft to 60 by 20 ft. |
| `poster` | USA | 690 by 317 | A roadside format, nominally 22 ft 8 in by 10 ft 5 in. Also called a 30-sheet. |
| `junior_poster` | USA | 366 by 183 | A smaller roadside format, nominally 12 by 6 ft. Also called an 8-sheet. |
| `panel` | USA | Varies | A medium format, typically 5 to 13 ft wide and 3 to 6 ft high. |
| `display` | USA | Less than 160 by 89 | A small format, less than around 63 by 35 in. |
| `4x3` | France, Italy, Spain | 400 by 300 | The standard large roadside poster. Also called a 12 m². |
| `8m2` | France | 320 by 240 | A medium roadside poster. |
| `2m2` | France | 120 by 176 | A portrait poster, typically on a totem or bus shelter. |
| `18_1` | Germany | 356 by 252 | The standard large roadside poster, called a Großfläche. Backlit versions are often sold as Mega-Light. |
| `city_light_poster` | Germany | 118.5 by 175 | A backlit portrait poster, typically on a totem or bus shelter. Also called a CLP. |

-------
### Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
