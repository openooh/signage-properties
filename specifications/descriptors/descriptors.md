# `descriptors` specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `descriptors` of a `sign` are its names and free text descriptions.

## Properties

| Property                       | Value      | Notes                                                                                                                                                                                                                                                           |
| ------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sign.descriptors.name`        | Short Text | Any text, formatted for public consumption, e.g for advertisers, or audiences engaging on mobile.<br><br>Avoid long or unsightly formatting, that may be used internally, for example:<br><br>`Main Street Screen 43`<br><br>not<br><br>`GB_London_Z3_D00043-A` |
| `sign.descriptors.description` | Free Text  | A short paragraph description of the `sign`, to give advertisers an overview of its value proposition.                                                                                                                                                          |
| `sign.descriptors.position`    | Free Text  | A short description of the position of the `sign`, to give context to buyers, e.g. Above Bar, outside Food Court, etc.                                                                                                                                          |
| `sign.descriptors.owner` | Short Text | The name of the media owner of the `sign`, as shown to buyers, e.g. `JCDecaux`. |


-------
## Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
