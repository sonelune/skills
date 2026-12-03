---
name: sonelune-audio
description: Check Sonelune credits, estimate the cost of a batch, generate narrated audio, retrieve word-level captions, find library items and manage the listening queue.
---

Use the personal key in the environment variable `SONELUNE_API_KEY`. The user can create or revoke it in their Sonelune account menu under **Personal API keys**. Send it only as a Bearer header to `https://api.sonelune.com`. Omit the header when fetching a returned media URL. API methods, parameters and response schemas are available at [OpenAPI v1](https://api.sonelune.com/v1/openapi.json).

## Generate and retrieve

For “How many credits do I have?”, read `balance` from `GET /v1/credits/balance`. It already accounts for holds on in-flight tasks. For “Can I generate all of these notes?”, quote each note separately. Sum `credits` for the estimated total cost and sum `required_credits` for the balance needed to submit them all before any finish. Compare the latter with `balance`. A quote or balance check reserves nothing. If the batch exceeds the available balance, report the shortfall for submitting them together. For sequential generation, check the balance again after each task settles. Only submit tasks when the user asks to generate audio.

1. Keep the requested text intact unless the user wants editing. The limit is 9,000 Unicode code points. Use `GET /v1/tts-voices` to select a voice when a language or voice is requested. Speed can be `gentle`, `normal` or `brisk`. For a cost estimate, send the same JSON to `POST /v1/tasks/text-to-speech/quote`. Generation spends the user's Sonelune credits.
2. For each new generation, save the exact request JSON, a random UUID v4 and the start time locally **before** submitting `POST /v1/tasks/text-to-speech`. Send the UUID as `Idempotency-Key`. A timeout or lost response within 24 hours can be retried with this same key and input. After 24 hours, search the library and ask before creating another paid copy if the outcome is unknown. A 409 conflict means the key was used for a different request.
3. Save the returned task ID. Poll `GET /v1/tasks/text-to-speech/{id}` with increasing intervals while pending or processing. If the current run must end, return the ID so the user can resume. On failure, report the returned message. On completion, return the personal player link in `web_url`; the audio is already in the user's library. Use `output.audio_url` for an explicitly requested MP3 and the subtitles endpoint for word times in milliseconds.

## Find and queue

Use `GET /v1/tasks?task_type=text_to_speech&q=...` to search title and full text, with URL-encoded query and limit/offset pagination. The list contains a text preview. Read details by ID for the original. Use creation time when the user specifies a date range. Library and queue entries include an optional `web_url`. Return that link directly for each requested match. If it is absent, return the task ID.

Read the queue with `GET /v1/listen-queue`. Add completed items with `PUT /v1/listen-queue/{task_id}` and remove queue entries with `DELETE` on that same path. Removing a queue entry keeps its audio in the library.
