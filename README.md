# AI Video Editing API

Edit existing videos with prompt-guided video-to-video models. Compare the supported edit workflows and source-video requirements on the Muapi hub.

[Muapi AI Video Editing API landing page](https://muapi.ai/ai-video-editing-api) · [API reference](https://muapi.ai/docs/api-reference) · [Playground](https://muapi.ai/playground) · [Create an API key](https://muapi.ai/access-keys)

## Related Projects

- [AI Video Editing API on Hugging Face](https://huggingface.co/Muapi/AI-Video-Editing-API)
- [Watermark-Remover-API](https://github.com/Anil-matcha/Watermark-Remover-API)
- [Video-Face-Swap-API](https://github.com/Anil-matcha/Video-Face-Swap-API)
- [AI-Video-Effects-API](https://github.com/Anil-matcha/AI-Video-Effects-API) — 160+ video effect, VFX and camera-move presets applied to a still image.
- [Muse-Video-API](https://github.com/Anil-matcha/Muse-Video-API) — Meta Muse Video 2 examples: text, image and reference to video, plus edit and extend, with native audio ([landing page](https://muapi.ai/muse-video)).

## What this API covers

Use the endpoint that matches the task and input media. The routes below are enabled Muapi model IDs checked against the current model catalog; availability, request fields, and pricing can change, so verify the linked landing page and endpoint schema before production use.

| Endpoint | Purpose | Category |
|---|---|---|
| `runway-aleph-v2v` | Aleph Video to Video | `Video to Video` |
| `seedance-2.5-video-edit` | Video Edit | `Video to Video` |
| `vidu-q4-video-edit` | Vidu Q4 Video Reference Edit | `Video to Video` |

## Quick start

Muapi uses an asynchronous REST contract. Submit a JSON request with your API key, save the returned `request_id`, then poll the result endpoint. Replace sample URLs with files you control and fields with values supported by the selected endpoint.

```bash
curl -X POST https://api.muapi.ai/api/v1/runway-aleph-v2v \
  -H "Content-Type: application/json" \
  -H "x-api-key: $MUAPI_API_KEY" \
  -d '{
    "prompt": "Transform this samurai cliff scene into a neon cyberpunk style, glowing city skyline in the distance, rain-soaked ground with light reflections.",
    "video_url": "https://example.com/replace-with-your-file"
  }'
```

### Request fields in this example

| Field | Requirement | Notes |
|---|---|---|
| `prompt` | Required | Text prompt describing the video. |
| `video_url` | Required | URL of the input video. |

### Poll for the result

```bash
curl "https://api.muapi.ai/api/v1/predictions/$REQUEST_ID/result" \
  -H "x-api-key: $MUAPI_API_KEY"
```

Poll until the task status is `completed` or `failed`. Read the response’s output URLs on completion; download outputs you need to retain, since provider-hosted URLs may expire.

## Vidu Q4 Video Reference Edit

Carry the motion and camera movement of reference videos over to your own subjects. The endpoint generates a new 4–15 second clip from 1–3 videos and 1–9 images, with an optional prompt and audio. [Try it in the playground](https://muapi.ai/playground/vidu-q4-video-edit).

```bash
curl -X POST https://api.muapi.ai/api/v1/vidu-q4-video-edit \
  -H "Content-Type: application/json" \
  -H "x-api-key: $MUAPI_API_KEY" \
  -d '{
    "prompt": "Make the paper boat in image 1 follow the motion in video 1.",
    "videos_list": ["https://example.com/replace-with-your-motion.mp4"],
    "images_list": ["https://example.com/replace-with-your-reference.png"],
    "resolution": "720p",
    "duration": 5,
    "audio": true
  }'
```

| Field | Requirement | Notes |
|---|---|---|
| `videos_list` | Required | 1–3 MP4 or MOV clips, 2–15 seconds each, up to 50 MB, 15 seconds combined. |
| `images_list` | Required | 1–9 JPG, PNG, WebP or HEIC images, up to 30 MB each. |
| `audios_list` | Optional | Up to 3 WAV or MP3 clips, 2–15 seconds each, up to 15 MB, 15 seconds combined. |
| `prompt` | Optional | Up to 7000 characters. Refer to inputs by order. |
| `resolution` | Optional | `540p`, `720p` (default), `1080p`, `2k`, `4k`. |
| `duration` | Optional | 4–15 seconds, default 5. |
| `audio` | Optional | Generate sound, default `true`. |

Images, videos and audio clips can total at most 12. Price per output second: $0.045 (540p), $0.08 (720p and 1080p), $0.16 (2K), $0.32 (4K). Reference files are not billed separately.

## Choosing an endpoint

Compare supported inputs and output behavior first, then resolution, duration, quality controls, latency, and price for your use case. Similar names do not guarantee interchangeable request schemas. This repository lists representative routes; the canonical landing page contains the current task-specific explanation, examples, and pricing context.

## Errors and production notes

- Keep the API key in an environment variable; do not commit credentials.
- Validate inputs against the selected endpoint’s current schema.
- Handle non-success HTTP responses and failed task states explicitly.
- Retry only when appropriate for the error; avoid submitting duplicate billable jobs after a timeout without checking the original `request_id`.
- Confirm current pricing and availability on the Muapi page before estimating production cost.
