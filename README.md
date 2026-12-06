# Pinky's HQ Promo Screen

A slideshow for the bar TV. The TV opens this page in Fully Kiosk Browser and loops whatever is in `slides.json`.

**To change what's on the TV, edit `slides.json` and push to GitHub.** The TV checks for changes every 2 minutes. You never touch the TV.

## Files

```
index.html     the player (don't need to edit)
slides.json    your playlist (edit this)
media/         put your flyers (.jpg/.png) and videos (.mp4) here
```

## Slide types

**Flyer image**
```json
{ "type": "image", "src": "media/happy-hour.jpg", "duration": 12 }
```

**Video** (plays muted, moves on when it ends)
```json
{ "type": "video", "src": "media/promo.mp4" }
```

**Text slide** (no design tool needed)
```json
{
  "type": "text",
  "theme": "pink",
  "kicker": "Tonight only",
  "title": "2-for-1 Wray & Nephew",
  "subtitle": "5pm to 8pm",
  "footer": "Three Chains Rd · 4th gate on the right"
}
```
Themes: `pink`, `dark`, `light`. Only `title` is required.

Add `"fit": "cover"` to an image or video to fill the whole screen (crops edges) instead of fitting inside it.

## Scheduling (optional, on any slide)

| Field | Example | Meaning |
|---|---|---|
| `days` | `["fri","sat"]` | Only on these days (`sun mon tue wed thu fri sat`) |
| `from` / `to` | `"17:00"` / `"20:00"` | Only between these times (24-hour). Overnight works: `"20:00"` to `"02:00"` |
| `start` / `end` | `"2026-12-01"` / `"2026-12-24"` | Only between these dates (written year-month-day so the code can compare them) |
| `enabled` | `false` | Hide a slide without deleting it |

Example: happy hour flyer on Fridays and Saturdays from 5 to 8pm:
```json
{ "type": "image", "src": "media/happy-hour.jpg", "days": ["fri","sat"], "from": "17:00", "to": "20:00" }
```

If nothing is scheduled at a given moment, the screen shows a "Welcome to Pinky's HQ" slide, so it's never blank.

## Tips for this TV (1.5 GB RAM)

- Flyers: 1920×1080 JPG, under ~1 MB each.
- Videos: 1080p MP4 (H.264), under ~20 MB, short loops.
- No 4K files.
- `slides.json` must stay valid JSON (commas between slides, no comma after the last one). If you break it, the TV keeps playing the last good version and the small dot in the bottom-right corner turns amber.

## Remote / testing

- On the TV remote: Right = next slide, Left = previous.
- On your Mac: open the GitHub Pages link in Chrome to preview exactly what the TV shows.
