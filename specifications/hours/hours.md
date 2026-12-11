# `hours` specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `hours` of a `sign` describe the schedule on which the `sign` may visibly show content.

For digital `signage` the `hours` are the times of day, in local time, that the screen is on, illuminated (if applicable) and delivering content. For static `signs`, the hours are the hours the `sign` is lit.

Unlit static `signage` do not have any `hours` data.

## Operational Hours

| Field                 | Type  | Notes                                                                                                                                                                                                                                                                                                                             |
| --------------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sign.hours.schedule` | Hours | The hours of the `sign` for a typical week, in the [OpenStreetMap `opening_hours`](https://wiki.openstreetmap.org/wiki/Key:opening_hours/specification) format. <br><br>If the hours are unknown, this field is empty.<br><br>`Mo-Fr 06:00-24:00; Sa,Su 08:00-24:00`<br><br>`Mo-Sa 00:00-03:00,06:00-24:00; Su off`<br><br>`24/7` |
| `sign.hours.timezone` | Code  | The [IANA](https://www.iana.org/time-zones) time zone of the `sign`, e.g. `Europe/London`.<br><br>In contrast to ISO8601 (e.g UTC-4) IANA convention allows for a static representation that accommodates varying offset changes, e.g Daylight Saving.                                                                            |

Operational hours may be stored as a bit array, with 168 bits for on/off (hourly resolution), e.g. if the `sign` is on 9-5 Monday-Friday, the data can be stored as:

```
000000000111111110000000
000000000111111110000000
000000000111111110000000
000000000111111110000000
000000000111111110000000
000000000000000000000000
000000000000000000000000
```



-------
### Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
