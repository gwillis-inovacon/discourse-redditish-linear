# Redditish Linear

A fork of Discourse's [Redditish theme](https://github.com/discourse/discourse-redditish-theme) with a Linear-inspired dark color palette applied via Discourse's native color scheme system.

All theme logic, CSS, and Glimmer components are unchanged from upstream Redditish — the only addition is a "Linear Dark" color scheme in `about.json`.

Upstream Meta topic: https://meta.discourse.org/t/-/269466

## Color Scheme — "Linear Dark"

| Role | Hex |
|------|-----|
| `primary` (text) | `#f7f8f8` |
| `secondary` (background) | `#08090a` |
| `tertiary` (links / brand) | `#5e6ad2` |
| `quaternary` (accent) | `#7170ff` |
| `header_background` | `#0f1011` |
| `header_primary` | `#f7f8f8` |
| `highlight` | `#5e6ad2` |
| `selected` | `#191a1b` |
| `hover` | `#191a1b` |
| `danger` | `#e45735` |
| `success` | `#27a644` |
| `love` | `#7170ff` |

## Installing

1. **Admin → Customize → Themes → Install → From a git repository**
2. Paste the clone URL of this repo.
3. After install, set the theme's default color scheme to **Linear Dark** (Admin → Customize → Themes → Redditish Linear → Color Palette).
4. To make this the only option, set it as the **default theme** and disable user-selectable light schemes under Admin → Customize → Colors.
