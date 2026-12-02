---
name: "accessible-color-review"
description: "Review UI, chart or design colors for accessibility: computed WCAG 2.x contrast ratios, color-blind safety, not relying on color alone, and compliant replacement colors. Use for contrast checks."
---

# Accessible Color Review

Check that text, controls and data visuals are readable for people with low vision or color-vision deficiencies, using computed numbers rather than eyeballing.

## Gather the colors
- From CSS/Tailwind/theme files: foreground/background pairs for body text, headings, links, buttons (all states: default, hover, focus, disabled), form borders, focus rings, icons, chart series.
- From an image or screenshot: sample pixel colors (e.g. Python Pillow `getpixel`) and say they're approximate.
- Check both light and dark themes if both exist.

## WCAG 2.x thresholds

| Element | AA | AAA |
|---|---|---|
| Normal text (< 18pt, or < 14pt bold) | 4.5:1 | 7:1 |
| Large text (≥ 18pt / 24px, or ≥ 14pt / ~18.7px bold) | 3:1 | 4.5:1 |
| UI components and graphical objects (borders of inputs, icons, focus indicators, chart marks needed to understand the data) | 3:1 against adjacent colors | — |

Disabled controls and pure decoration are exempt, but say so explicitly.

## Compute contrast
```python
def lum(hex_):
    h = hex_.lstrip('#'); r, g, b = (int(h[i:i+2], 16) / 255 for i in (0, 2, 4))
    f = lambda c: c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4
    return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b)

def ratio(fg, bg):
    a, b = sorted((lum(fg), lum(bg)), reverse=True)
    return (a + 0.05) / (b + 0.05)

print(round(ratio('#767676', '#ffffff'), 2))  # 4.54
```
For semi-transparent colors, blend over the actual background first.

## Fix failures
For each failing pair, adjust lightness (keep hue and saturation) in small steps until it passes, and give the nearest passing hex. Prefer darkening text over changing brand backgrounds. Show before → after with ratios.

## Beyond contrast
- **Color alone**: links distinguishable from body text without color (underline), errors marked with icon/text not just red, chart series distinguishable by label, pattern or position.
- **Color-vision deficiency**: avoid red/green as the only distinction; check palettes under protanopia, deuteranopia and tritanopia simulation if a tool is available; prefer palettes with lightness differences between adjacent series.
- **Focus visibility**: focus ring meets 3:1 against both the component and its background.
- **Text over images**: add a scrim or solid backing; measure against the lightest area behind the text.

## Report
Table of pairs: element, foreground, background, ratio, required, pass/fail, suggested fix. Then the color-alone and color-blindness notes, and a short list of the highest-impact fixes first.

Note: WCAG 3 (APCA) is still a draft; report against WCAG 2.x unless the user asks otherwise.