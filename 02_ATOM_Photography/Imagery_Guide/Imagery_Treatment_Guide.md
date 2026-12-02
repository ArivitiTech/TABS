# Ariviti Imagery & Photography Treatment Guide

**There is no real brand photography yet.** Each example image in this folder
is a synthetic stand-in (gradient and shapes). It only tests that the crop math
and duotone color mapping work. `sample_source.jpg` is not brand photography.
When real photos exist, swap them in and apply the same treatment rules.

## Crop ratios

| Ratio | Use case | Example file |
|---|---|---|
| 16:9 | Slide/deck imagery, video thumbnails, web hero banners | `crop_16x9.jpg` |
| 1:1 | Social posts (LinkedIn square), avatar/team photos | `crop_1x1.jpg` |
| 4:5 | LinkedIn/Instagram portrait posts | `crop_4x5.jpg` |

**Always crop from center.** Crop only as tight as the ratio requires. The goal
is a consistent frame across a photo set. For photos with one clear subject
(headshots, product shots), keep the subject in the upper third, not dead-center.

## Duotone treatment

There are two approved duotone maps. Each uses a verified per-channel lookup table
that maps shadow color to highlight color across the full tonal range. Do not use
a simple color overlay; it muddies mid-tones.

| Name | Shadow | Highlight | When to use |
|---|---|---|---|
| **Indigo Duotone** (primary) | `#1E1669` (Indigo Dark) | `#F4F4F8` (Mist) | Default. Use for case study headers, report covers, and photo section dividers |
| **Orange Duotone** (accent) | `#2E2E2E` (Soft Black) | `#FF8A5C` (orange tint) | Event photography and culture/hiring content only. Don't use for client-facing case studies; it looks promotional |

**Why duotone instead of full color:** it makes photos from different sources
(stock, phone, professional shoots) look like one library. Photos do not need
professional shooting or color grading. It also prints reliably, without the
color-matching risk of full-color CMYK photography.

**Do not** apply duotone to photos that contain UI screenshots (dashboards,
product screens). It shifts the product's colors and misrepresents the interface.
Use duotone only for photos of people, places, and environments.

