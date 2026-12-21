<p align="center"><img src="images/icon.png" width="128" alt="GG Stream icon"></p>

<h1 align="center">GG Stream</h1>

<p align="center">A lightweight native recording and live streaming studio for Windows and macOS, written in Rust.</p>

![GG Stream preview](images/promo.gif)

[Watch the promo video (MP4)](images/promo.mp4)

## Features

- **Record and go live.** Screen, window, webcam, image, text and web page sources across several scenes. Stream to YouTube, Twitch, Kick or any other RTMP/RTMPS server.
- **Live captions.** Speech is written out as you talk, with a different name and colour for each speaker. Audio is processed on your own computer: the macOS speech recogniser, or whisper.cpp on Windows.
- **Chat from several platforms.** YouTube, Twitch and TikTok (through TikFinity) chat in one layer whose look you can change.
- **VTuber and 2D/3D studio.** Mascots, avatars and objects that react to shortcuts, chat, wins or losses.
- **Transitions from your own animations.** Use MP4, MOV, GIF, WebP, APNG or an image folder, and set when the scene switches.
- **Banners and scoreboard.** Image or video banners, a score, and win and loss banners.
- **Resilient streaming.** RTMP/RTMPS, CBR, keyframe interval, automatic reconnect, delay, and multistreaming to several destinations at once.
- **Global shortcuts.** Start/stop recording, pause, replay buffer, mic mute and score from the keyboard.
- **12 languages.** Including Indonesian, English, Japanese and Brazilian Portuguese.

## Screens

| | |
|---|---|
| ![Record and go live in one window](images/previews/preview-1.png) | ![VTuber and 2D/3D studio](images/previews/preview-2.png) |
| ![Transitions from your own animations](images/previews/preview-3.png) | ![Streaming to many platforms](images/previews/preview-4.png) |
| ![Scoreboard and result banners](images/previews/preview-5.png) | ![Global shortcuts](images/previews/preview-6.png) |

Images 1–3 were captured from GG Stream on macOS. Images 4–6 were captured from the same interface running on a test machine. The mascot animation in the video was rendered by GG Stream's own studio.

## Built with

Rust 2024 · egui/eframe · Media Foundation and Direct3D 11 (Windows) · ScreenCaptureKit and VideoToolbox (macOS) · whisper.cpp / macOS speech recogniser · MediaPipe (face, hand and body tracking) · more than 570 automated tests, fuzz tests for the MP4 writer, and CI on Windows and macOS.

## Download

No version has been published yet. Windows and macOS builds will be on the [Releases](https://github.com/qalvinahmad/ggstream/releases) page, and GG Stream checks for updates there.

## System requirements

- macOS 13 or later
- 64-bit Windows

## About this repository

This repository is the GG Stream showcase and release page. The source code lives in a private repository and can be shown on request.

GG Stream is built on [Obs Lite](https://github.com/25Dark25/ObsLite) (MIT License, Copyright © 2026 Darkk).
