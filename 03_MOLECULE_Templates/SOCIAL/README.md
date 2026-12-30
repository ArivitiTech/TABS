# Ariviti Social Templates

| File | Size (px) | Use |
|---|---|---|
| `LinkedIn_Post_1200x1200.html` | 1200 × 1200 | LinkedIn square image post |
| `LinkedIn_Banner_1584x396.html` | 1584 × 396 | LinkedIn personal profile banner |
| `OG_Image_1200x630.html` | 1200 × 630 | Preview image when a page link is shared |
| `Email_Signature_Template.html` | n/a | Email signature. Instructions are inside the file. |

The files without a suffix are Clean. The Magazine versions end in `_Magazine.html`. Each image template has a `_preview.png`.

## Make an image

1. Copy the `.html` file and replace the sample text. Do not change text sizes, colors, or the logo.
2. Export the copy at the size in its name:

```bash
chrome --headless --hide-scrollbars --window-size=1200,1200 --screenshot=output.png LinkedIn_Post_1200x1200.html
```

The logo and fonts load from the web, so stay online when you export.

## LinkedIn banner safe zone

The profile photo covers the bottom left, and mobile crops the sides. Keep all text between 462px and 1122px from the left. To see the zone, set `.safezone` to `display: block`. Set it back to `none` before you export.
