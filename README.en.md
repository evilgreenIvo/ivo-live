<p align="center"><a href="https://ivolive.com/en/"><img src="docs/capa-3d-en.jpg" alt="IVO LIVE: live streaming, screen recording and video editing app for Android" width="100%"></a></p>

<h1 align="center">IVO LIVE: live stream and record games on Android, like OBS</h1>

<p align="center"><a href="README.md">Português</a> · <b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center">
  <a href="https://github.com/evilgreenIvo/ivo-live/releases/latest"><img src="https://img.shields.io/github/v/release/evilgreenIvo/ivo-live?label=version&color=00C853&style=for-the-badge" alt="Latest IVO LIVE version"></a>
  <a href="https://github.com/evilgreenIvo/ivo-live/releases"><img src="https://img.shields.io/github/downloads/evilgreenIvo/ivo-live/total?label=downloads&color=0B2E14&style=for-the-badge" alt="IVO LIVE downloads"></a>
  <img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 10 or newer">
  <img src="https://img.shields.io/badge/free-for%20a%20limited%20time-00C853?style=for-the-badge" alt="Free for a limited time">
</p>

<h3 align="center"><a href="https://github.com/evilgreenIvo/ivo-live/releases/latest">⬇️ Download the latest APK</a></h3>
<p align="center">🌐 <a href="https://ivolive.com/en/"><b>ivolive.com</b></a></p>
<p align="center">Everything is free for now. Some features will be paid in the future.<br>No ads · no account needed to record or stream · 13 languages</p>

**IVO LIVE** does on your phone what OBS does on a PC. Build scenes with your game, camera, text, chat and alerts, mix the audio, then **stream to YouTube, Twitch, Kick and TikTok** or record your screen. Edit the video in the same app with **IVO CUT**. No computer and no root needed.

<table align="center"><tr><td align="center"><img src="docs/en/principal.jpg" width="230" alt="IVO LIVE main screen with preview, scenes and sources"><br><sub>Preview, scenes and sources</sub></td><td align="center"><img src="docs/en/fontes2.jpg" width="230" alt="Stream sources: camera, chat, browser, avatar and another phone"><br><sub>Stream sources</sub></td><td align="center"><img src="guias/img/cut-en-05.webp" width="230" alt="IVO CUT video editor timeline on Android"><br><sub>IVO CUT editor</sub></td></tr></table>

## What's new

**0.89** (January 2, 2027)
- Long streams and recordings: the sound no longer drifts away from the picture over time.
- Prepare without showing: edit another scene while the audience keeps seeing the one on air.
- IVO CUT: Portal transition, with keyframes, and the Aberration, Stretch and Focus effects.
- In the community: Inventory, a free spin every 12 hours and double XP on weekends.
- New Year theme.

**0.88:** rebuilt, lighter video engine, and stream comments next to the floating bubble, over the game.<br>
**0.87:** the microphone AI uses almost half of what it used to, and the avatar works with the rear camera.<br>
**0.85:** IVO 3D, 3D editing inside IVO CUT.<br>
**0.84:** 2D VTuber, and a stream dropped by a bad connection comes back by itself.

[See the latest releases](https://github.com/evilgreenIvo/ivo-live/releases)

## Contents

- [Streaming and recording](#streaming-and-recording)
- [Scenes and sources](#scenes-and-sources)
- [PNGtuber and VTuber](#pngtuber-and-vtuber)
- [Stream chat](#stream-chat)
- [Audio and microphone AI](#audio-and-microphone-ai)
- [IVO CUT: video editor](#ivo-cut-video-editor)
- [Two phones, OBS on PC and iPhone](#two-phones-obs-on-pc-and-iphone)
- [Community](#community)
- [How to install](#how-to-install)
- [FAQ](#faq)
- [Guides](#guides)
- [Privacy](#privacy)

## Streaming and recording

- **YouTube:** sign in and the app creates the stream on your channel, with title, description and thumbnail. You can still use a stream key instead.
- **Twitch and Kick:** paste your stream key.
- **TikTok:** through Restream. The app finds your stream and key, and a guide shows what TikTok asks for.
- **Other targets:** any RTMP or SRT server, or OBS on your PC over your home network.
- **Horizontal and vertical at the same time:** 16:9 for YouTube and Twitch, 9:16 for Shorts, Reels and TikTok, each with its own layout.
- **Recording:** up to 1440p, and up to 120 FPS on phones that can handle it. H.264, H.265 or AV1, depending on the device.
- **Stream and record together**, with separate buttons.
- **Weak internet:** quality goes down and back up by itself. If the connection drops, the app keeps trying for 5 minutes.
- **Screen off:** you can lock the phone without ending the stream.

> [!WARNING]
> Two videos at once is heavy. It is meant for high-end phones (Galaxy S22/S23 or better, Snapdragon 8 Gen 1 or newer), ideally with a cooler. On simpler phones, use one video at a time.

## Scenes and sources

A scene is a screen layout: "Playing", "Be right back", "Just chatting". Switch with a tap, or let the app switch based on which app is open.

| Source | What it adds to the stream |
|---|---|
| Game (screen) | Your phone screen |
| Camera | Front or rear, with the background blurred, replaced or removed |
| Avatar | PNGtuber, 2D VTuber or 3D VTuber |
| Stream chat | Twitch and YouTube messages |
| Browser | Donation and subscriber alerts, counters |
| Image, video or GIF | Logo, frame, animated background |
| Text | Ready-made styles, your own .ttf/.otf font and a countdown |
| Another phone | Screen, camera or sound from a second device |
| Speedrun timer | Splits and personal bests |
| Meter | FPS, processor and temperature |

In the preview you drag, rotate, crop and tilt in 3D. Filters include chroma key, luma key, color correction, sharpness and shadow, and transitions can use your own photo, video or GIF.

## PNGtuber and VTuber

- **PNGtuber:** talks with your voice, blinks and makes faces. Create one with AI from a drawing, a photo or a description.
- **2D VTuber:** layered Inochi2D characters (.inp and .inx) that follow your face and voice. Two are ready to download.
- **3D VTuber:** VRM models that follow your face and hands through the phone camera.

<table align="center"><tr><td align="center"><img src="docs/en/avatar-criar.jpg" width="230" alt="Create a PNGtuber avatar with AI on Android"><br><sub>Create the avatar</sub></td><td align="center"><img src="docs/en/empe.jpg" width="230" alt="Vertical 9:16 stream layout on a phone"><br><sub>Vertical stream</sub></td><td align="center"><img src="docs/en/controle.jpg" width="230" alt="Remote control settings: use a phone as a Stream Deck"><br><sub>Remote control</sub></td></tr></table>

## Stream chat

- Twitch and YouTube with no login: type the channel and the chat shows up.
- With Restream, the Kick, Facebook, YouTube and Twitch chats come together.
- Ready-made themes, emotes, highlighted Super Chats, and an option to hide commands and bots.
- Comments over the game, next to the floating bubble.
- A voice can read the chat and say who wrote it.

## Audio and microphone AI

- **AI noise reduction**, running on the phone: removes fans, keyboards and street noise.
- **Mixer** with volume, mute and meter for game, microphone, another phone and sound effects. Each scene keeps its own volumes.
- Compressor, equalizer, limiter, noise gate and LUFS metering.
- **Stream with a Discord or WhatsApp call** on the same phone, with a 2-step guide.
- **Record only your voice** as an MP3.

## IVO CUT: video editor

A full editor inside the app that saves with **no watermark**, in up to 4K.

- Cuts, layers, music, text, filters, effects and 20 transitions.
- **Automatic captions** with AI, made on the phone.
- **Smooth slow motion** with AI.
- **Moments:** mark a play during the stream and find it later. The editor also shows sound peaks and silences.
- **IVO 3D:** videos, photos and text in a 3D scene, with camera, light and shadow. It has 9 ready-made templates.
- Vertical video ready for TikTok, Reels and Shorts.

## Two phones, OBS on PC and iPhone

- **Phone as a webcam or second screen**, over Wi-Fi or USB, at 1080p and 60 FPS.
- **Phone as a Stream Deck:** buttons for scenes, recording, mute and sound effects, plus the chat to read.
- **OBS on PC:** control OBS from your phone, or use the phone camera as a source in it. A Stream Deck on the PC can control IVO LIVE too.
- **iPhone on your stream:** [IVO Mirror](https://github.com/evilgreenIvo/ivo-mirror), free and open source, receives the iPhone screen on an Android phone.

## Community

**IVO CREATORS** lives inside the app and is optional. Post questions and tips, chat in private, talk directly to the developer, and level up by streaming, recording and editing.

## How to install

1. Download the `.apk` from the [latest release](https://github.com/evilgreenIvo/ivo-live/releases/latest).
2. Open the file. If Android asks, allow installing apps from this source.
3. On first launch, the phone test suggests the right quality for your device.

The app tells you when a new version is out and updates with one tap. Your scenes stay.

## FAQ

**Is there OBS for Android?** OBS Studio has no Android version. IVO LIVE is an independent app built on the same idea: scenes, sources, mixer, filters and transitions.

**Do I need root?** No. Root or Shizuku unlocks a few extras.

**Do I need a PC?** No. The stream goes out straight from the phone.

**Does it work on iPhone?** The app is Android only. An iPhone screen can join the stream through IVO Mirror.

**Is it open source?** No. This page holds the downloads, the website and the credits. IVO Mirror is open source.

## Guides

- [OBS for Android: what to use instead](https://ivolive.com/en/obs-for-android.html)
- [Stream on Twitch from your phone](https://ivolive.com/en/stream-on-twitch-from-phone.html) and [on Kick](https://ivolive.com/en/stream-on-kick-from-phone.html)
- [Go live on YouTube without 50 subscribers](https://ivolive.com/en/go-live-without-50-subscribers.html)
- [Stream vertical and horizontal at the same time](https://ivolive.com/en/stream-vertical-and-horizontal.html)
- [Stream lagging on your phone: how to fix it](https://ivolive.com/en/stream-lagging-on-phone.html)
- [Be a VTuber on your phone](https://ivolive.com/en/vtuber-on-phone.html)
- [Control OBS from your phone](https://ivolive.com/en/control-obs-from-phone.html)
- [Video editor on your phone with no watermark](https://ivolive.com/en/video-editor-on-phone-no-watermark.html)

## Privacy

- Recordings, scenes and stream keys stay on your phone.
- The app sends anonymous usage data (stream length, FPS, phone model, errors), with no name, channel or content. You can turn it off in the **About** tab of the settings.
- The community stores on the server what you post there. You only have an account if you choose to join.

[Full privacy policy](https://ivolive.com/en/privacy.html)

## Found a problem?

In the app, send the report through the chat with the developer in IVO CREATORS. Or [open an issue here](https://github.com/evilgreenIvo/ivo-live/issues).

Like it? A ⭐ on this page helps other people find the app.

---

<sub>Credits and third-party licenses: <a href="NOTICE.md">NOTICE.md</a>. "OBS", "Stream Deck", "YouTube", "Twitch", "Kick", "TikTok", "Restream", "Discord", "WhatsApp" and "iPhone" are trademarks of their owners. IVO LIVE is not affiliated with them.</sub>
