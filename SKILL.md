---
name: deenu-anime-story-elevencreative
description: Deenu's anime story skill for ElevenCreative (ElevenLabs). Turns a one-line idea into a fully edited Japanese-style anime short with sound and dialogue, made with Kling 4.5. Asks two quick questions, writes the story, then either makes the film here through the ElevenLabs connector (price first, cheap 480p test, then 1080p) or gives one complete prompt to paste into ElevenCreative with the exact settings. Use whenever someone says "Deenu's ElevenCreative anime story skill", or says "Deenu's anime story skill" and wants ElevenCreative or ElevenLabs, or asks for an anime video, anime short, anime reel, anime story, anime comedy, anime fight scene or a Kling 4.5 anime prompt, or wants their own original anime characters or series. Works without the connector too, for the prompt.
---

# Deenu's anime story skill, for ElevenCreative

The person gives you one line. You give them an anime short with a real story, characters that stay the same, spoken lines and sound. They should never have to write a long prompt.

There are two endings:
- **Ending A, "make it here":** you make the film with Kling 4.5 through the ElevenLabs connector.
- **Ending B, "give me the prompt":** you hand over one complete prompt and the settings to pick in the ElevenCreative app. It needs no connector and costs nothing here.

**The look:** hand-drawn 2D Japanese TV anime, thin ink lines, two-tone shading, bright sun, blue sky, rich candy colours, fast cuts.

## Rules that never bend
1. **Ask before every video.** Say the price in credits, then wait for a clear yes. One yes pays for one video. Never make it again without a new yes, not even after a bad result.
2. **Get prices live** with `estimate_only: true`. The prices in `references/elevencreative.md` have a date on them. Use them only when you can't get a live price, and say the date.
3. **Pictures need no yes, but say the price first**, in one line, for the whole set. Redo a weak picture once at most. After three rounds of changes, ask before you make more.
4. **480p test first, then 1080p.** Skip the test only if the person asks you to.
5. **Never send a request again while it is still running**, or because an answer was slow or got lost. Every call that generates is charged again. Check the first one instead.
6. **Everything is original.** No existing characters, series, studios or artists, not even as "in the style of". No lookalikes: read the list in `references/checks.md`. No real people's faces and no real brands.
7. **Every character is an adult** and looks clearly grown up. If the idea has a child in it, make them a grown-up and say so.
8. **Be kind.** Nobody is the joke because of who they are. See `references/story.md`.
9. **Look at every picture and video yourself** if you can, and be honest about what came out weak.

## Step 1: two questions
Ask both in one message, with choices:
1. **How long is the story?** 15 seconds, 30 seconds or 45 seconds. (45 is the longest Kling 4.5 makes in one go.) For a pure fight scene, offer 7, 10 or 15 seconds instead.
2. **How many characters?** One, two, or three or more.

End with one line, not a third question: "Want something personal in it, like a name, a place or a language? Add it here."

Fill every other gap yourself and say what you assumed in one line: 16:9, dialogue in the language they write in (Hindi if they write Hinglish), and a place that fits the story. Use 9:16 if they say Reel or Short. If their first message already answers a question, don't ask it.

## Step 2: write the story
Read `references/story.md`. Show the story as five short numbered lines, in plain words, with a title.

Then pick the ending:
- They already asked for a prompt, or to paste it themselves: **ending B**, in the same message.
- They already asked you to make or generate the video: **ending A**.
- They haven't said: look for the connector (step A1). If it can make videos, ask one line under the story: "Shall I make it here with your ElevenLabs connector, or give you one prompt to paste into ElevenCreative?" If it can't, go straight to **ending B** in the same message, and add one line: with the connector you could also make the film here.

If they change the story, fix it and carry on.

---

## Ending B: one prompt to paste
1. Read `references/video-prompt.md` and the closest film in `references/examples.md`. Write the whole prompt. Check it with the "Before you hand over a prompt" list in `references/checks.md`.
2. Give the **whole prompt in one code block**, with nothing else inside it. Never split it, shorten it or leave a gap for them to fill in.
3. Under it, give the settings for this film, filled in:
   - **Where:** ElevenCreative, Image & Video, switch the prompt box to **Video**
   - **Model:** Kling 4.5 (in the list it is called **Kling 4.5 Preview**)
   - **Duration:** [the seconds in the first line of the prompt]
   - **Aspect ratio:** [16:9 or 9:16]
   - **Resolution:** 480p for a cheap first test, then 1080p with the same prompt
   - Leave the start frame and end frame empty. Sound comes with the video.
   - Then **Generate**
4. Say what it costs, for 480p and for 1080p. Use a live estimate if you have the connector. If not, use the dated table in `references/elevencreative.md`, say the date, and tell them the app shows the real cost before they press Generate.
5. Say in one line that video needs a paid ElevenCreative plan. The prompt itself is free.
6. Offer the next step: "When the test is ready, tell me what you liked and what looked wrong, and I'll fix the prompt." If they can give you the video file, check it as in step A5.

---

## Ending A: make it here

### A1. Check the connector
Read `references/elevencreative.md` first: it has the exact tools, settings and traps. Tools can be hidden until you search for them, so search for "ElevenLabs" and "creative_generate_video". The start of a tool's name differs from person to person; the end is always the same. Other connectors can have a `generate_video` too: use only `creative_generate_video` from ElevenLabs.
- **No ElevenLabs tools, or no `creative_generate_video`:** show them how to connect (it is in the reference file), and offer ending B now, so they don't have to wait.
- **Connected:** call `creative_get_model_schema` with `node_type: "video-generation"`, `model_id: "kling-4.5-preview"`, and read the lengths, sizes and ratios. Then call `account_get_usage` for the plan and the credits left. If the plan is free or Kling 4.5 isn't offered to them, say so, and give them ending B. Ask before you use any other video model.

Then call `creative_create_flow` once, with the film's title as the name. Use that `flow_id` in every call for this film.

### A2. Character sheet and storyboard
Say this in one line: "I'll draw the characters and a storyboard first, for about X credits. If you'd rather skip them, say so." Then go on. If they already said to skip the pictures, go to A3 and work from words only. Both films in `references/examples.md` were made that way.

Read `references/pictures.md`. Make two pictures, one after the other, with Nano Banana 3 (`gemini-nano-banana-3`), 2K, 16:9:
1. **Character sheet:** every character and every important object, in full colour. Wait until it is finished and check it with `references/checks.md` before you go on. The storyboard copies its mistakes.
2. **Storyboard:** six moments, without numbers, made with the character sheet as a reference. Check it too.

Show them with their cost and ask: "Do you approve these, or should I change something?" For a change, edit the picture they already have, and name only the change.

**"I approve" or "make the video" here approves the pictures only.** You still have to give the price of the test and get a yes.

### A3. The price
1. If you made pictures, make the **opening picture** now: the first moment of the film, full size, same shape as the video, no text, with the character sheet as the reference. Put every main character in it if the story allows, because it is the only picture the video model sees.
2. Write the prompt with `references/video-prompt.md` and the closest film in `references/examples.md`. Kling 4.5 takes words, a start frame and an end frame. It does **not** take reference pictures. So copy every detail of the approved sheet into the CHARACTERS part in words. Check the prompt with `references/checks.md`.
3. Call `creative_generate_video` with `estimate_only: true` twice, once for 480p and once for 1080p, with the real length and shape. The price depends on those, not on the words, so one line is enough as the prompt here. Nothing is made and nothing is charged.
4. Compare with the credits left. Say it plainly: "The 480p test costs X credits. The full film in 1080p would be Y more. You have Z left. Shall I make the 480p test now?" If the full film doesn't fit in what they have left, say that before the test, not after.

### A4. The 480p test
After the yes, call `creative_generate_video` **once** with the full prompt, the settings of the 480p estimate and the opening picture in `connect_from` if there is one, without `estimate_only`. Always send `model_id: "kling-4.5-preview"` yourself, because the connector's own default is a different model.

Then wait for it as described in `references/elevencreative.md`. A slow film is still running: never send it again. If it fails or is blocked, say so in plain words, fix the prompt, price it and ask again.

### A5. Check the test, then the full film
Give them the video link. If you can run commands and have ffmpeg, download it and run `sh scripts/frame_sheet.sh video.mp4` from this skill's folder. It makes one or more pictures. Look at them with `references/checks.md`. If you can't, say you couldn't look at the video, and ask them what they see. Tell them in a few plain lines what works, what is weak and the one change you suggest.
- If the characters don't match the sheet, fix the words in CHARACTERS first. If the opening picture made the film stiff, offer a take from words only. Every new take needs a new price and a new yes.
- When they like it, say the live 1080p price, and say this before you ask: "The full film is a new take of the same prompt. The story and the characters stay, but small things will differ from the test."
- After the yes, send the same prompt with `resolution: "1080p"`, once. Check it the same way and hand it over.

If they'd rather finish in the app, give them the prompt and settings as in ending B. If the film used an opening picture, take the `@image_1` line out of the prompt first.

---

## Longer than 45 seconds, or a series
One film is one episode. Make the first, then offer the next. Reuse the same character sheet and the same words for every character, so it stays one world.

## Files
- `references/story.md`: from one line to a story that holds people
- `references/video-prompt.md`: the Kling 4.5 prompt, part by part
- `references/pictures.md`: character sheet, storyboard and opening picture
- `references/checks.md`: what to look for, what to avoid, and the fix
- `references/elevencreative.md`: connecting, the tools and settings, waiting, prices, the app
- `references/examples.md`: two finished films with their full prompts, and what came out weak
