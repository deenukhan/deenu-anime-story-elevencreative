# Deenu's anime story skill, for ElevenCreative

**Type one line. Get an anime short with a story, characters, voices and sound.**

A free skill for Claude. Tell it something like *"My neighbour borrows sugar every day and never gives it back"*. It asks two quick questions, writes the story, and then you choose:

- **A. Claude makes the film for you** with Kling 4.5, through the ElevenLabs connector. You approve the characters, see a cheap 480p test, then get the full film.
- **B. Claude gives you one complete prompt** and the exact settings. You paste it into ElevenCreative and press Generate.

You never write a long prompt.

<p>
<img src="media/toffee-palm.webp" width="32%" alt="Anime: a shopkeeper puts a red toffee in a customer's hand instead of change">
<img src="media/banana-swap.webp" width="32%" alt="Anime: a banana takes the place of the TV remote on a sleeping father's belly">
<img src="media/toffee-wave.webp" width="32%" alt="Anime: one toffee on a counter becomes a giant wave of toffees">
</p>

*From two films Deenu made in ElevenCreative with Kling 4.5. The previews are small and silent; the real films have voices, music and sound. He made them before this skill existed, and the skill is built from what worked. Their full prompts, and what came out weak, are in [`references/examples.md`](references/examples.md).*

## What you need
| | A. Claude makes it | B. You paste the prompt |
|---|---|---|
| **Claude Code**, in the Claude desktop app (Code tab) or the terminal | yes | yes |
| **ElevenLabs connector** in Claude | yes | no |
| **Paid ElevenCreative plan** (Starter or higher) | yes | only to generate the video |

On a free ElevenCreative account you can still use B: Claude writes the story and the full prompt. You need a paid plan only when you want to turn it into a video.

On 26 December 2026, ElevenLabs said [Kling 4.5 Preview](https://elevenlabs.io/video/kling-45-preview) wasn't available to users in the United States. Check that page if you're there.

## Start
**1. Connect ElevenLabs** (for A; skip it for B). In Claude, open Customize, then Connectors, then **Add custom connector**. Name it `ElevenCreative`, paste the address below, and sign in. Leave Image & Video Generation allowed.
```
https://api.elevenlabs.io/v1/mcp-creative
```
Don't use the ready-made ElevenCreative connector from Claude's directory for this: it can't make videos. More help is in [ElevenLabs' guide](https://elevenlabs.io/docs/eleven-creative/mcp).

**2. Install the skill.** In the Claude desktop app, open the **Code** tab and paste this:
```
Install this skill for me: https://github.com/deenukhan/deenu-anime-story-elevencreative
```

**3. Tell it your story.** Start a new session and paste one of these:
```
Use Deenu's ElevenCreative anime story skill. My neighbour borrows sugar every day and never gives it back. Make the video.
```
```
Use Deenu's ElevenCreative anime story skill. My neighbour borrows sugar every day and never gives it back. Just give me the prompt.
```

Answer the two questions: how long, and how many characters. Add a name, a place or a language if you want it to feel like yours.

**If Claude makes it,** look at the characters and the storyboard, and reply the way you would to a person: *"Make her saree green. The rest is perfect."* Claude then tells you the price of the 480p test and waits for your yes.

**If you paste it yourself,** open ElevenCreative, go to Image & Video, switch to **Video**, pick **Kling 4.5 Preview**, paste the prompt, set the duration, shape and resolution Claude gave you, and press **Generate**.

## What it costs
The skill is free. The pictures and videos use your ElevenLabs credits. Claude checks the live price, and waits for your yes before every video. These were the prices on 26 December 2026:

| Kling 4.5 | 480p test | 1080p film |
|---|---|---|
| 15 seconds | 4,454 credits | 17,907 credits |
| 30 seconds | 8,908 credits | 35,815 credits |
| 45 seconds | 13,362 credits | 53,722 credits |

The three pictures add about 1,220 credits. So one 30-second story with pictures, a test and the full film is about 46,000 credits.

**Check your plan first.** That day, Starter had 30,000 credits a month and Creator 121,000. On Starter, a 30-second test fits, but a 30-second film in 1080p doesn't. A 15-second one does. See [ElevenLabs' pricing](https://elevenlabs.io/pricing).

## More to try
```
Use Deenu's ElevenCreative anime story skill. The lift in our building always stops for everyone except me.
```
```
Use Deenu's ElevenCreative anime story skill. A grandmother and a champion wrestler want the last samosa. 15 seconds, for a Reel.
```
```
Use Deenu's ElevenCreative anime story skill. A 10-second fight between two unarmed fighters on a frozen waterfall.
```

## Good to know
- One film can be 3 to 45 seconds long. For a longer story, make episodes with the same characters.
- The 1080p film is a new take of the same prompt. It won't match the 480p test exactly.
- AI video is not perfect. Claude checks the result where it can, and tells you what came out weak.
- Both example films are comedies made from words only. Fight scenes, and starting from a picture, follow the same method but have no finished example here yet. That's what the cheap test is for.
- Make your own characters. The skill won't copy existing anime characters, series or studios, and every character is an adult.

## If you're Claude: how to install this skill
When someone asks you to install this skill from this link:

0. If you can't run commands on their computer, you are probably in the normal Claude chat. Tell them to open the Code tab in the Claude desktop app and paste the same line there.
1. Put it in their skills folder. The folder name must be exactly `deenu-anime-story-elevencreative`.
   - macOS/Linux: `git clone --depth 1 https://github.com/deenukhan/deenu-anime-story-elevencreative.git ~/.claude/skills/deenu-anime-story-elevencreative`
   - Windows (PowerShell): `git clone --depth 1 https://github.com/deenukhan/deenu-anime-story-elevencreative.git "$env:USERPROFILE\.claude\skills\deenu-anime-story-elevencreative"`
   - No git? Download https://github.com/deenukhan/deenu-anime-story-elevencreative/archive/refs/heads/main.zip, unzip it, and rename `deenu-anime-story-elevencreative-main` to `deenu-anime-story-elevencreative` in the same skills folder.
   - Already there? Update it with `git -C ~/.claude/skills/deenu-anime-story-elevencreative pull`
2. Check that `SKILL.md` is directly inside that folder.
3. Check whether `creative_generate_video` from ElevenLabs is available. If not, tell them how to add the connector (step 1 above), and that they can already use the skill to get a prompt.
4. Say it's installed. If they want a story right now, read `SKILL.md` and follow it.

## What's inside
| | |
|---|---|
| `SKILL.md` | the steps Claude follows |
| `references/` | story shape, prompt parts, pictures, checks, ElevenCreative settings and prices, two finished films with their full prompts |
| `scripts/frame_sheet.sh` | turns a video into sheets of frames, so Claude can check it (needs ffmpeg) |

Made by Deenu, [@neuraltech.ai](https://www.instagram.com/neuraltech.ai/). Deenu is an ElevenCreative Creator Partner. This is his own skill, not an official ElevenLabs product. Kling 4.5 is made by Kling and Nano Banana 3 by Google; both run in ElevenCreative.
