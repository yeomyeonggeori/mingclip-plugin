---
name: video-promo
description: Create and check a short MingClip promotional video when the user wants to turn a public website into an MP4.
---

Use get_credits to check the connected wallet. Get the public page URL and the user’s preferred aspect, palette and music. Do not send private pages, credentials or recovery codes. Explain that a 20-second video costs one credit. Call create_video once when the user has authorized that spend. Show the returned job ID and studio URL. Use get_video_status for that ID if asked to check progress. A pending job is not a completed video. If the user asks to stop it, call cancel_video with the same ID. Open completed videos in the browser used to authorize MingClip. The link requires the user’s session. Download within 24 hours.
