# Pictures

Nano Banana 3 (`gemini-nano-banana-3`), `resolution: "2K"`. The pictures lock the design, so take care here: every later step copies them. The exact calls are in `elevencreative.md`.

## Character sheet
Tool: `creative_generate_image`, `aspect_ratio: "16:9"`.
```
A clean character design sheet for an original 2D Japanese TV anime, wide 16:9, plain light warm-grey background. Hand-drawn anime: clean thin ink linework, crisp two-tone cel shading, glossy detailed eyes, hair in fine pointed strands with one glossy highlight band. Bright, saturated colours.

Left to right, each one full body, standing, facing us, with one larger close-up of the face above:
1. [NAME: age, build, skin, hair, eyes, clothes with colours, one small detail people remember.]
2. [...]
Bottom row, smaller: [the important objects], drawn from the side.

[N] characters only, all of them adults who look clearly grown up. Same drawing style and same light for everyone. Everyone is clearly different in hair shape, hair colour, height and main colour. Completely original designs that resemble no existing anime, game or film character. No text, no letters, no numbers, no logos, no watermark. Not 3D, not realistic, not a Western cartoon.
```

## Storyboard
Tool: `creative_edit_image`, `connect_from`: the sheet, `aspect_ratio: "16:9"`.
```
The reference picture is the character sheet. Use it only for the characters' faces, hair, clothes and colours, not for its layout.

Create a storyboard for an original 2D Japanese TV anime, wide 16:9: six panels in a grid of three by two, thin white gaps, every panel a finished full-colour frame in the same drawing style as the reference. The characters look exactly like the reference in every panel.

Panel 1: [the everyday place and the problem]
Panel 2: [the other side and their funny line]
Panel 3: [the hero tries, and it goes wrong]
Panel 4: [the turn: the hero's clever smile, very close]
Panel 5: [the impossible thing]
Panel 6: [the payoff]

Place: [the place, sunny, with its colours]. Bright sun, bright azure sky with fluffy white clouds. Faces are large. No text, no letters, no numbers, no speech bubbles, no logos, no watermark.
```

## Opening picture
Tool: `creative_edit_image`, `connect_from`: the sheet, and the `aspect_ratio` of the video.
```
The reference picture is the character sheet. Use it only for the characters' faces, hair, clothes and colours, not for its layout.

Create one single full-frame picture, the first frame of an original 2D Japanese TV anime, [wide 16:9 / tall 9:16]. [The opening shot, exactly as in the video prompt at 0.0 seconds.] The characters look exactly like the reference. [Place, light and colours.] No panels, no border, no text, no letters, no logos, no watermark.
```

## Changing a picture
Tool: `creative_edit_image`, `connect_from`: the picture you want to change.
```
Edit the provided image. Change only this: [the change]. Keep everything else exactly the same: faces, hair, clothes, colours, layout and light. Do not change the aspect ratio.
```
If a character changes, change the sheet first, then make the storyboard again from the new sheet.

## Several characters of one kind
Give each one a different hair shape, height and colour. In a group, never give two of them the same hair or glasses.
