![The visibility of a sign](../../_img/header-visibility.jpg)

# `sign.visibility` Specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `visibility` of a `sign` describes the geographical area and viewer context from which the entirety of a `sign` can be viewed and reasonably read or consumed. Defining the extents of what is reasonable is an ongoing matter for the OpenOOH committee, and outcomes will be published for discussion in early 2027.

## Properties

The `visibility` model comprises:

| Property                         | Type    | Description                                                                                                                   | Examples                                                        |
| -------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `sign.visibility.viewshed`       | GeoJSON | The geographical area from which the **entire** `sign` can be viewed and reasonably read or consumed, represented as GeoJSON. | See below                                                       |
| `sign.visibility.side`           | Value   | Which side of the audience the `sign` is on, as they pass through its `viewshed`.                                             | `left`<br><br>`right`<br><br>`centre`<br><br>`omni`             |
| `sign.visibility.angle`          | Value   | The angle of the `sign` relative to the audience's direction of travel, as they pass through its `viewshed`.                  | `perpendicular`<br><br>`angled`<br><br>`parallel`<br><br>`omni` |
| `sign.visibility.directionality` | Text    | Free text: the direction the audience is travelling (directional audiences only).                                             | `towards Baltimore`<br><br>`I-95 North`<br><br>`clockwise`      |

## `sign.visibility.viewshed`

The `viewshed` of a `sign` is the geographical area from which the entirety of a `sign` can be seen by direct line of sight.

Viewsheds are defined as [RFC 7946 (The GeoJSON Format)](https://datatracker.ietf.org/doc/html/rfc7946), a widely-adopted, open web standard for defining geographical areas as JSON.

GeoJSON may be generated using a variety of free tools, such as [geojson.io](https://geojson.io/?data=gz:H4sIAAAAAAAAE23STWvEIBAG4P_iOV0cHR3NtdBbofeQw7K1SyBdQ-oeQsh_L011TD-ujy-vOrqKtExBtOIpnNN9Do9xHMMlDfEmGvH2bR-i7dZfOdGIaY5TmNPwtb5ujbiG-B7SvIiWw8_3MQ0vcVyue98lxvl1uJ3TXtl13YM8gUZS2Bg4GZDKY98U9aooVfWuIDAaLSkrgK-qCyJVRFbQRS3aHaUnqzjqQGd1NWrAuqzeMkrJBeRYFWTEiui8z2osVdWcdTVLiCULvBkilRModVBX1Cpg1Z6KGn1oUOW4yA3a2XIJf2iQVAYmLc8WwdHf4aL2kFXr2oBA_zyvkfzopt7CArAe5vDjg_R9v2399gllV0MgugIAAA) (link opens an example for the sign illustrated).

The `viewshed` of the `sign` in the image above is defined in GeoJSON like so:

```
{"type":"FeatureCollection","features":[{"type":"Feature","properties":{},"geometry":{"type":"MultiPolygon","coordinates":[[[[-0.134724,51.510294],[-0.134792,51.510274],[-0.13498,51.510214],[-0.135307,51.510119],[-0.13533,51.510147],[-0.135343,51.510113],[-0.13646,51.509762],[-0.135813,51.509813],[-0.135168,51.50996],[-0.135006,51.509778],[-0.13521,51.509478],[-0.134899,51.509567],[-0.134831,51.509488],[-0.134744,51.509516],[-0.134478,51.509226],[-0.134488,51.509621],[-0.134397,51.509653],[-0.134472,51.509746],[-0.133866,51.509921],[-0.134073,51.510069],[-0.134187,51.510147],[-0.134391,51.510331],[-0.134417,51.510294],[-0.134504,51.510256],[-0.134611,51.510258],[-0.134724,51.510294]]]]}}]}
```

GeoJSON may be provided raw data (as above), or as a URL to a `.geojson` or `.json` file, accessible to the data consumer.
### Indoor viewsheds
The same principles may be applied to both indoor and outdoor viewsheds, in that they are both geospatial coordinates, may use the WGS 84 "GPS" decimal coordinate system, and may be provided as GeoJSON. Providers may wish to use floor plan imagery to more accurately map viewshed data, though useful, it is not necessary to provide this imagery to data consumers. If the viewshed applies to a specific level of a building, a `"level"`  property ***must*** be added, corresponding to the same level referenced in `sign.location.level.index`

```json
  "properties": { "level": 1 }
```

### Multi-level viewsheds

![A sign visible from several levels of a shopping mall](../../_img/visibility-multilevel.jpg)

`signs` may have multiple (geographically overlapping) viewsheds, for example if they can be seen across multiple levels of a shopping mall, airport, or other large multi-storey space.

This type of data may be also be defined as GeoJSON, by labelling each `feature` in the `viewshed` data with a `level`, corresponding to the `level` defined in `sign.location.level.index`, with each level appearing only once, as illustrated below.

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": { "level": 1 },
      "geometry": {
        "type": "MultiPolygon",
        "coordinates": [] // Level 1 Viewshed Data
      }
    },
    {
      "type": "Feature",
      "properties": { "level": 2 },
      "geometry": {
        "type": "MultiPolygon",
        "coordinates": [] // Level 2 Viewshed Data
      }
    }
  ]
}
```

## `sign.visibility.side`

The position of the `sign`, relative to the viewer, as they pass through the viewshed (**applicable only where the flow of audience through the viewshed is directional**, e.g. on a road).

| Value    | Illustration                                                              | Description                                                                                                                  |
| -------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `left`   | ![Sign on the audience's left](../../_img/visibility-side-left.jpg)       | The intended audience travels through the viewshed with the `sign` on their left.                                            |
| `right`  | ![Sign on the audience's right](../../_img/visibility-side-right.jpg)     | The intended audience travels through the viewshed with the `sign` on their right.                                           |
| `centre` | ![Sign central to the audience](../../_img/visibility-side-centre.jpg)    | The intended audience travels through the viewshed with the `sign` central to them (e.g. passing towards, under or over it). |
| `omni`   | ![Audience passing in any direction](../../_img/visibility-side-omni.jpg) | The intended audience travels through the viewshed passing the `sign` in any direction, or on either side.                   |

## `sign.visibility.angle`

The angle of the `sign`, relative to a viewer in the intended audience, as they pass through the viewshed (applicable only where the flow of audience through the viewshed is directional, e.g. on a road).

The angle is measured between the direction the `sign` faces and the direction the audience approaches from. 0° means the `sign` faces the approaching audience head-on; 90° means the `sign` is side-on (runs parallel to their direction of travel). A ±20º allowance is given to each categorisation.

| Value           | Illustration                                                                           | Description                                                                                                                                                                                                     |
| --------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `parallel`      | ![Sign parallel to the road](../../_img/visibility-angle-parallel.jpg)                 | The audience in the viewshed typically travel parallel to the width of the `sign`: (within a range of 70° to 110° (90° ±20°).<br><br>![Parallel: 70° to 110°](../../_img/visibility-angle-parallel-diagram.png) |
| `angled`        | ![Sign angled to the road](../../_img/visibility-angle-angled.jpg)                     | The audience in the viewshed typically travel at an angle to the `sign`: between 20° and 70°.<br><br>![Angled: 20° to 70°](../../_img/visibility-angle-angled-diagram.png)                                      |
| `perpendicular` | ![Sign facing the approaching audience](../../_img/visibility-angle-perpendicular.jpg) | The audience in the viewshed typically travel perpendicular to the `sign`: 0° ±20°.<br><br>![Perpendicular: 0° ±20°](../../_img/visibility-angle-perpendicular-diagram.png)                                     |
| `omni` | | The audience in the viewshed passes the `sign` from any direction, so no single angle applies. |

## `sign.visibility.directionality`

A free-text field, providing a buyer context on the direction the audience is travelling when passing through the viewshed, applicable where the flow of audience through the viewshed is directional (e.g. on a road).

| Example             | Meaning                                                       |
| ------------------- | ------------------------------------------------------------- |
| `Towards Baltimore` | The audience is on the carriageway heading towards Baltimore. |
| `Northbound`        | The audience is on the carriageway signed Northbound.         |
| `Downtown`          | The audience is on a road heading downtown.                   |
| `Clockwise`         | The audience is on the clockwise carriageway of a ring road.  |

Directionality ***should*** be described as signposted or commonly described locally where possible, such as a destination or a signed route direction. Compass (cardinal) directions are not required, as many roads have no clear compass direction, and signed route directions often differ from the actual heading (e.g. I-95 between Baltimore and Philadelphia runs north-east, but is signposted I-95 North).

When using cardinal directions, use the format: `<Cardinal>bound` (title case) exactly, e.g. Northbound, Southbound, Eastbound, Westbound.

When referring to ring roads, use only `Clockwise` or `Counterclockwise`.

`sign.visibility.directionality` may be left empty where the audience is not travelling in any one direction when passing through the `viewshed`


-------
## Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
