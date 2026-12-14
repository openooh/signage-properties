# Size classes registry

>Part of the OpenOOH [`signage-properties`](../README.md) specification.

This registry lists the accepted values for `sign.dimensions.class`, which is defined in the [`dimensions` specification](../specifications/dimensions/dimensions.md#signdimensionsclass). Each class is a trade name for a standard size, with its nominal visible size.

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

To propose an addition or a change to this registry, [comment in the feedback discussion](https://github.com/orgs/openooh/discussions/2).

-------
## Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment, in the [`dimensions` specification](../specifications/dimensions/dimensions.md)
- 2026-12-14 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - Moved to its own registry
