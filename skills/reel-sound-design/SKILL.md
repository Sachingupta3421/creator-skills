---
name: reel-sound-design
description: Use when designing or mixing audio for reels, shorts and vlogs - voice-over, music, ambience, sound effects, ducking and loudness.
---
# Reel sound design
## Layers, in priority order
1. Voice: cut low rumble (high-pass near 80 Hz), reduce noise gently, compress lightly.
2. Ambience: real location sound (wind, traffic, snow, crowd). Fade between places.
3. Effects: only on something seen or a real turn in the story.
4. Music: under the voice, change or drop it at the story's turn.

## Moves
- A brief silence or ambience-only beat before the reveal.
- J-cut: let the next location's sound start slightly before the picture.
- Duck music while the voice plays, roughly 10 to 15 dB below it.

## Finish
Normalize, then listen on a phone speaker. Common social target: -14 LUFS, true peak -1 dB.

    ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1:LRA=11 -ar 48000 -c:v copy out.mp4
