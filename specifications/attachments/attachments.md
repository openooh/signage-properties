# `attachments` specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `attachments` of a `sign` are images and documents that illustrate or provide additional context or information about the `sign`, e.g. a photo of the installed `sign`, or a spec sheet.

## Properties

A `sign` may have up to 9 attachments. Each attachment is numbered, and `n` in the property names below is its number, from `1` to `9`.

| Property                        | Value                                                                                                                                              | Notes                                                                |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `sign.attachments.n.file`       | URL                                                                                                                                                | A link to the file.                                                  |
| `sign.attachments.n.caption`    | Free Text                                                                                                                                          | A caption for the file, also used as its alternative text.           |
| `sign.attachments.n.type`       | `image`<br>`video`<br>`ar`<br>`specs`<br>`deck`                                                                                                    | The type of attachment                                               |
| `sign.attachments.n.signregion` | ```<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1920 1080"><br><br><polygon points="300,200 1500,150 1650,900 200,850" /><br><br></svg>``` | The region within the image canvas (`viewBox`) containing the `sign` |

Attachments are numbered from `1`, with no gaps.

-------
## Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
