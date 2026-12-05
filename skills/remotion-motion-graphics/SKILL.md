---
name: remotion-motion-graphics
description: Use when making titles, lower thirds, day counters, map labels or other motion graphics with Remotion for vertical or horizontal video.
---
# Remotion motion graphics
- Vertical: 1080x1920. Horizontal: 1920x1080. Match the footage frame rate.
- Put text, colours and timing in props so one composition serves many videos.
- Drive all motion from `useCurrentFrame()` with `interpolate` (clamp both ends) or `spring`. CSS transitions do not render reliably.
- Vertical safe area: keep text clear of the top 14%, bottom 20% and right-side buttons.
- One font, one accent colour, one entrance style per video.
- For overlays, render with alpha (ProRes 4444) and place them in the editor.
- Render one still first to check layout before the full render.

    npx remotion still <entry> <CompositionId> check.png --frame=30
