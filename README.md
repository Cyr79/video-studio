# Video Studio

A Windows desktop app to make one AI short video a day and publish it to TikTok, YouTube Shorts, Instagram and Facebook.

The source code is private. This page describes the project.

## What it does

- **Create**: write a prompt or pick one from a library with folders and search. Start from text, an image or a video.
- **Generate**: send the job to Google Flow (Gemini Omni), Agnes, or local models (Wan 2.2, LTX) through ComfyUI. When one engine runs out of free quota, the next one takes over.
- **Gallery**: reuse, download or delete clips. Add effects such as a product price tag, an LED sign or a countdown.
- **Publish**: one caption per network, hashtags from the clip and from current trends, scheduling, and an optional product and referral link with the legal ad mention.
- **AI auto-fill**: captions, titles, hashtags and the effect plan fill in by themselves. Every field stays editable.
- **Help mode**: a small (i) button turns on tooltips for every button and field.
- **Languages**: English, French and Swedish.

## Stack

Tauri 2, React, TypeScript, Vite. Local Python API for generation. Claude Code (Sonnet) or any OpenAI-compatible endpoint for text. Secrets stay in the Windows Credential Manager.

## Status

Version 2.0, in testing. Some backend features still run on mock data.

## Author

Cyrille Pillon, Stockholm · [cyrille-pillon.com](https://cyrille-pillon.com)
