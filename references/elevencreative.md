# ElevenCreative: connecting, tools, prices

Checked on 26 December 2026 against ElevenLabs' own pages and the connector's own schemas. Things change: when a tool says something different, believe the tool.

## Connect it to Claude
1. In Claude, open **Customize**, then **Connectors** (in some versions: Settings, then Connectors).
2. Choose **Add custom connector**.
3. Name: `ElevenCreative`. Address: `https://api.elevenlabs.io/v1/mcp-creative`
4. Sign in with the ElevenLabs account, choose the workspace, leave **Image & Video Generation** allowed, and authorize. No key is needed.
5. Start a new session, so the tools load.

**The ready-made ElevenCreative connector in Claude's directory can't make images or videos.** Only the custom connector with the address above can. If someone has ElevenLabs tools but no `creative_generate_video`, this is probably why.

Workspaces with data residency (EU, India, Singapore) have their own address: see https://elevenlabs.io/docs/eleven-creative/mcp

## Who can make videos
- Video needs a paid ElevenCreative plan, Starter or higher. The free plan has pictures only, three a day.
- On 26 December 2026, ElevenLabs' page for Kling 4.5 Preview said it isn't available to users in the United States.
- Monthly credits that day: Starter 30,000, Creator 121,000, Pro 600,000. A 30-second film in 1080p costs more than a whole month of Starter. Current numbers: https://elevenlabs.io/pricing

## Kling 4.5 (`kling-4.5-preview`)
| Setting | Name in the tool | Values |
|---|---|---|
| Length | `duration_secs` | any whole number from 3 to 45 (default 10) |
| Shape | `aspect_ratio` | `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`, `auto` |
| Size | `resolution` | `480p` or `1080p` (default is 1080p, so set 480p for a test) |

- Inputs: a prompt of up to 22,000 characters, a start frame, an end frame. No reference pictures.
- With a start frame, the picture decides the shape of the video. Call it `@image_1` in the prompt.
- Sound is always on. There is no switch for it. For a silent film, mute the file afterwards.
- One take per call.
- The model guide in the connector is written for all Kling models. It says to stay under 300 words and 8 seconds. Don't cut the prompt for that: both films in `examples.md` used about 1,100 words for 32 seconds, and every spoken line came out right.

## The tools
| Job | Tool | What to send |
|---|---|---|
| Credits left | `account_get_usage` | nothing. Left = `character_limit` minus `character_count` |
| One place for the film | `creative_create_flow` | `name` |
| Character sheet | `creative_generate_image` | `model_id: "gemini-nano-banana-3"`, `model_parameters: {"aspect_ratio": "16:9", "resolution": "2K"}`, `flow_id`, `prompt` |
| Storyboard, opening picture, changes | `creative_edit_image` | the same, plus `connect_from: ["<node_id of the picture to copy from>"]` |
| Look at a picture | `creative_get_generations` | `flow_id`, `generation_ids` (they are in the answer of `creative_get_flow_run_status`) |
| Price of a film | `creative_generate_video` with `estimate_only: true` | the same as for the film; one short line is enough as the `prompt` |
| The film | `creative_generate_video` | `model_id: "kling-4.5-preview"`, `model_parameters: {"duration_secs": 30, "aspect_ratio": "16:9", "resolution": "480p"}`, `flow_id`, `prompt`, and `connect_from: ["<node_id of the opening picture>"]` if there is one |
| Is it ready? | `creative_get_flow_run_status` | `flow_id`, `session_ids` |

Always set `model_id`. The defaults of both tools are other models.

One picture in `connect_from` becomes the start frame by itself. Connect only the opening picture, never the sheet or the storyboard.

## Traps
- **An estimate leaves an empty node** on the canvas, with its own `node_id`. It has no picture in it. Never use the `node_id` of an estimate in `connect_from`: the price goes up, because the empty picture is counted too. Use the `node_id` from the call that really made the picture.
- **Calling twice pays twice.** If an answer gets lost, look with `creative_get_flow` and `creative_get_flow_run_status` before you do anything else.
- **Different flows can't be connected.** Keep one `flow_id` for the whole film.

## Waiting
A real run returns `flow_id`, `node_id` and `session_ids`. Keep them.
- If the chat shows its own progress view, let it run and don't check in a loop.
- If not, call `creative_get_flow_run_status`, then wait the number of seconds it gives in `poll_after_seconds` (or 60 to 120 for a film) before the next look. Stop when `all_completed` or `has_failures` is true.
- When it is ready, give the person the `download_url` from `generation_links`. The link expires, so tell them to save the file. The film also stays in their ElevenCreative history.

## Prices on 26 December 2026
In credits, from live estimates on a paid plan. **Only a guide: always ask for a live estimate when you can.**

| Kling 4.5 | 480p test | 1080p film |
|---|---|---|
| 15 seconds | 4,454 | 17,907 |
| 30 seconds | 8,908 | 35,815 |
| 45 seconds | 13,362 | 53,722 |

That is about 297 credits a second in 480p and 1,194 in 1080p. The start frame costs nothing extra once the picture exists.

Nano Banana 3 in 2K: 305 for a picture from words, 458 for a picture made from another picture. So the sheet, the storyboard and the opening picture come to about 1,220.

## In the app (ending B)
1. Open ElevenCreative at https://elevenlabs.io/app and go to **Image & Video**.
2. Switch the prompt box to **Video**.
3. Pick **Kling 4.5 Preview** in the model list.
4. Paste the whole prompt.
5. Set the duration, the aspect ratio and the resolution. Leave the frames empty.
6. Look at the cost, then press **Generate**.
7. The film appears in **History**, where it can be downloaded.
