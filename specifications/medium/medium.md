![The medium of a sign](../../_img/header-medium.jpg)

# `sign.medium` Specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `medium` of a `sign` is the substrate or display technology used to form or present content on the `sign`, including how it is lit.

| Property                   | Type   | Description                                                                                                                                                                        |
| -------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sign.medium.type`         | Value  | The substrate or display technology of the `sign`, selected from the taxonomy below.                                                                                               |
| `sign.medium.illumination` | Value  | How the `sign` is lit, selected from the taxonomy below.                                                                                                                           |
| `sign.medium.nits`         | Number | The maximum brightness of the `sign`, in nits (candelas per square metre). For a screen, the brightness of the screen. For a lit static `sign`, the brightness of its lit surface. |

## `sign.medium.type`

IDs will be assigned to this taxonomy once the feedback period ends.

### Digital

| Parent  | Child      | Grandchild  | Great-grandchild | Value                              | Description                                                                                          |
| ------- | ---------- | ----------- | ---------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------- |
| digital |            |             |                  | `digital`                          | Any screen or light source that displays content that can be changed remotely.                       |
| digital | lcd        |             |                  | `digital.lcd`                      | A liquid crystal display, lit from behind or from its edges.                                         |
| digital | lcd        | transparent |                  | `digital.lcd.transparent`          | An LCD with no backlight, that can be seen through.                                                  |
| digital | oled       |             |                  | `digital.oled`                     | An organic LED display, where each pixel produces its own light.                                     |
| digital | oled       | transparent |                  | `digital.oled.transparent`         | An OLED display that can be seen through.                                                            |
| digital | led        |             |                  | `digital.led`                      | A display made of light emitting diodes, typically built from modules or cabinets.                   |
| digital | led        | tile        |                  | `digital.led.tile`                 | A solid LED display built from tiles or cabinets, e.g. a roadside screen or video wall.              |
| digital | led        | tile        | `p<pitch>`       | `digital.led.tile.p<pitch>`        | As above, with its pixel pitch.                                                                      |
| digital | led        | transparent |                  | `digital.led.transparent`          | An LED display with gaps between its lines of LEDs, that can be seen through, e.g. in a shop window. |
| digital | led        | transparent | `p<pitch>`       | `digital.led.transparent.p<pitch>` | As above, with its pixel pitch.                                                                      |
| digital | led        | fan         |                  | `digital.led.fan`                  | A spinning arm of LEDs that forms a floating image, often sold as a hologram fan.                    |
| digital | led        | mesh        |                  | `digital.led.mesh`                 | LEDs fixed to a flexible mesh or a curtain of strips, e.g. on the front of a building.               |
| digital | led        | mesh        | `p<pitch>`       | `digital.led.mesh.p<pitch>`        | As above, with its pixel pitch.                                                                      |
| digital | led        | film        |                  | `digital.led.film`                 | A thin, flexible film of LEDs applied to glass.                                                      |
| digital | led        | film        | `p<pitch>`       | `digital.led.film.p<pitch>`        | As above, with its pixel pitch.                                                                      |
| digital | eink       |             |                  | `digital.eink`                     | An electronic paper display that reflects light rather than producing it.                            |
| digital | projection |             |                  | `digital.projection`               | An image projected onto a surface.                                                                   |
| digital | plasma     |             |                  | `digital.plasma`                   | A plasma display panel. Rarely installed today.                                                      |
| digital | crt        |             |                  | `digital.crt`                      | A cathode ray tube display. Rarely installed today.                                                  |

### Static

| Parent | Child   | Grandchild | Value | Description                                                                                                                                                                                |
| ------ | ------- | ---------- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| static |         |            | `static` | Content printed or painted onto a physical surface, showing one fixed piece of content.                                                                                                    |
| static | paint   |            | `static.paint` | Paint applied directly to a surface, e.g. a hand-painted mural or wallscape.                                                                                                               |
| static | paper   |            | `static.paper` | A printed paper poster, pasted or fixed in place, e.g. a billboard poster or six sheet. Sold in weights such as 80#, 90# and 100#, and as encapsulated paper.                              |
| static | vinyl   |            | `static.vinyl` | A flexible printed PVC sheet, stretched, tensioned or fixed in place, e.g. a billboard skin or banner.                                                                                     |
| static | vinyl   | mesh       | `static.vinyl.mesh` | PVC-coated mesh that lets wind through, tensioned in place, e.g. a building wrap or scaffold banner.                                                                                       |
| static | vinyl   | adhesive   | `static.vinyl.adhesive` | Self-adhesive vinyl (PSV), applied directly to a surface, e.g. a vehicle wrap, window cling or floor decal. Examples include 3M IJ36-20, 3M IJ46-20, Flexcon Busmark and Flexcon Railmark. |
| static | vinyl   | perforated | `static.vinyl.perforated` | Perforated self-adhesive vinyl on glass, seen as a print from outside and see-through from inside, e.g. a shop window or bus rear window. Examples include Contra Vision and Clear Focus.  |
| static | fabric  |            | `static.fabric` | A printed textile, usually stretched in a frame, e.g. a tension fabric display, or hung from a pole on one or more sides (flag).                                                           |
| static | film    |            | `static.film` | A thin, translucent sheet made to be lit from behind, e.g. a lightbox print. Examples include Duratrans, backlit poly and Flexcon Litecal.                                                 |
| static | rigid   |            | `static.rigid` | A stiff printed board or panel, e.g. a station or retail sign. Examples include Foamex, Dibond, Correx, styrene and rigid vinyl.                                                           |
| static | plastic |            | `static.plastic` | A plastic poster sheet that is not vinyl or film, e.g. polyethylene or woven PE. Examples include Ecoposter and Poster Flex.                                                               |

### Mechanical

| Parent     | Child     | Value                  | Description                                                                                           |
| ---------- | --------- | ---------------------- | ----------------------------------------------------------------------------------------------------- |
| mechanical |           | `mechanical`           | A `sign` that changes its content by physically moving parts.                                         |
| mechanical | trivision | `mechanical.trivision` | Rotating triangular slats that turn together to show up to three pieces of content in turn.           |
| mechanical | scrolling | `mechanical.scrolling` | Posters on a roller that scroll vertically or horizontally to show several pieces of content in turn. |

### Pixel pitch

For the `tile`, `transparent`, `mesh` and `film` children of `digital.led`, the last level is an optional pixel pitch: the distance between the centres of adjacent pixels, in millimetres. It is specified when sold or installed, and is written `p` followed by the pitch to two decimal places, with an underscore instead of the decimal point.

For example:

| Pitch  | Value                           |
| ------ | ------------------------------- |
| 0.9 mm | `digital.led.tile.p0_90`        |
| 2.5 mm | `digital.led.tile.p2_50`        |
| 10 mm  | `digital.led.tile.p10_00`       |
| 16 mm  | `digital.led.tile.p16_00`       |
| 3.9 mm | `digital.led.transparent.p3_90` |

This convention allows any pitch to be specified, if rounded to two decimal places.

## `sign.medium.illumination`

IDs will be assigned to this taxonomy once the feedback period ends.

| Parent   | Child     | Value | Meaning                                                                                              |
| -------- | --------- | --- | ---------------------------------------------------------------------------------------------------- |
| unlit    |           | `unlit` | Not artificially lit, whether directly or ambiently. e.g the `sign` is only illuminated by daylight. |
| ambient  |           | `ambient` | No lighting of its own; lit by the light around it, e.g. an indoor `sign` in a station concourse.    |
| lit      |           | `lit` | Lit, method unknown. Use only when the source says no more than "illuminated".                       |
| frontlit |           | `frontlit` | Lit from the front.                                                                                  |
| frontlit | top       | `frontlit.top` | Lit from the front, by lights above the `sign`.                                                      |
| frontlit | bottom    | `frontlit.bottom` | Lit from the front, by lights below the `sign`.                                                      |
| frontlit | side      | `frontlit.side` | Lit from the front, by lights at the side(s) of the `sign`.                                          |
| frontlit | perimeter | `frontlit.perimeter` | Lit from the front, by lights around the `sign`.                                                     |
| backlit  |           | `backlit` | Lit from behind, through the substrate.                                                              |
| backlit  | full      | `backlit.full` | Lit evenly across the whole `sign` (a lightbox).                                                     |
| backlit  | strip     | `backlit.strip` | Lit by LED strips.                                                                                   |
| backlit  | tube      | `backlit.tube` | Lit by fluorescent tubes.                                                                            |
| backlit  | perimeter | `backlit.perimeter` | Lit from the edges of the frame (edge-lit).                                                          |
| emissive |           | `emissive` | The `sign` produces its own light, e.g. an LED or OLED screen.                                       |

- An e-ink screen with a front light is `digital.eink` with `frontlit`.
- An LCD lit from directly behind is `backlit.full`. An edge-lit LCD is `backlit.perimeter`. A transparent LCD lit only by the light around it is `ambient`.
- LED, OLED and other screens that produce their own light are `emissive`.
- If `sign.medium.illumination` is empty, the lighting is unknown.



-------
### Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
