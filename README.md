# Video Studio

I post AI videos of my dog Milo. Video Studio makes the clip, writes the text for each network and publishes it once I approve.

There are two versions. I use the local web app on my PC and phone. The Windows app is at version 2.0, still in testing.

The source code is private. This page describes the project. More details and screenshots: [cyrille-pillon.com/video-studio](https://cyrille-pillon.com/video-studio)

## What it does

- **Create**: write a prompt or pick one from a library with folders and search. Start from text, an image or a video.
- **Generate**: send the job to Google Flow (Gemini Omni), Agnes, or local models (Wan 2.2, LTX) through ComfyUI. When one engine runs out of free quota, the next one takes over.
- **Gallery**: reuse, download or delete clips. Add effects such as a product price tag, an LED sign or a countdown.
- **Write**: the AI reads the prompt and looks at three frames of the clip, then writes one caption per network and picks the hashtags.
- **AI auto-fill**: captions, titles, hashtags and the effect plan fill in by themselves. Every field stays editable.
- **Help mode**: a small (i) button turns on tooltips for every button and field.
- **Languages**: English, French and Swedish.

## How it publishes

- **Instagram, Facebook, YouTube**: posts go out at the planned time through the official APIs, with the AI label in the request. My PC has to be on.
- **TikTok**: the upload page opens with everything filled in, and I click Post.
- **Approval**: nothing goes out before I have watched the clip.
- **Product videos**: optional referral link, with the legal ad mention.

## Stack

Python for the local web app and the generation API. Tauri 2, React, TypeScript and Vite for the Windows app. Claude Code (Sonnet) or any OpenAI-compatible endpoint for text. Secrets stay in the Windows Credential Manager.

## Status

The first video went through all three APIs on 26 December 2026. Next, a list of video ideas that the studio makes when I have free credits. It's built, and I'm still testing it. Some parts of the Windows app still run on mock data.

## Author

Cyrille Pillon, Stockholm · [cyrille-pillon.com](https://cyrille-pillon.com)
