<p align="center"><img src="images/icon.png" width="128" alt="Ikon GG Stream"></p>

<h1 align="center">GG Stream</h1>

<p align="center">Studio rekam layar dan live streaming yang ringan untuk Windows dan macOS, ditulis dengan Rust.<br>
<em>A lightweight native recording and live streaming studio for Windows and macOS, written in Rust.</em></p>

![Cuplikan GG Stream](images/promo.gif)

[Tonton video promo (MP4)](images/promo.mp4)

## Fitur

- **Rekam dan live.** Layar, jendela, webcam, gambar, teks, dan halaman web dalam beberapa scene. Streaming ke YouTube, Twitch, Kick, atau server RTMP/RTMPS lain.
- **Subtitle langsung.** Ucapan ditulis saat Anda berbicara, dengan nama dan warna berbeda untuk tiap orang. Suara diproses di komputer sendiri: memakai pengenal suara macOS, atau whisper.cpp di Windows.
- **Chat dari beberapa platform.** Chat YouTube, Twitch, dan TikTok (lewat TikFinity) dalam satu layer yang tampilannya bisa diubah.
- **VTuber dan studio 2D/3D.** Maskot, avatar, dan objek yang bereaksi pada pintasan, chat, menang, atau kalah.
- **Transisi dari animasi sendiri.** Pakai MP4, MOV, GIF, WebP, APNG, atau folder gambar, dan atur kapan scene berganti.
- **Banner dan papan skor.** Banner gambar atau video, skor, serta banner menang dan kalah.
- **Streaming yang tahan gangguan.** RTMP/RTMPS, CBR, interval keyframe, sambung ulang otomatis, delay, dan multistream ke beberapa tujuan sekaligus.
- **Pintasan global.** Mulai/hentikan rekaman, jeda, replay buffer, mute mic, dan skor dari keyboard.
- **12 bahasa.** Termasuk Bahasa Indonesia, Inggris, Jepang, dan Portugis (Brasil).

## Tampilan

| | |
|---|---|
| ![Rekam dan live dalam satu jendela](images/previews/preview-1.png) | ![VTuber dan studio 2D/3D](images/previews/preview-2.png) |
| ![Transisi dari animasi sendiri](images/previews/preview-3.png) | ![Streaming ke banyak platform](images/previews/preview-4.png) |
| ![Papan skor dan banner hasil](images/previews/preview-5.png) | ![Pintasan global](images/previews/preview-6.png) |

Gambar 1–3 diambil dari GG Stream di macOS. Gambar 4–6 diambil dari antarmuka yang sama yang dijalankan di komputer uji. Animasi maskot di video adalah hasil render studio GG Stream sendiri.

## Teknologi

Rust 2024 · egui/eframe · Media Foundation & Direct3D 11 (Windows) · ScreenCaptureKit & VideoToolbox (macOS) · whisper.cpp / pengenal suara macOS · MediaPipe (pelacakan wajah, tangan, badan) · lebih dari 570 tes otomatis, uji fuzz untuk penulis MP4, dan CI di Windows dan macOS.

## Unduh

Belum ada versi yang diterbitkan. Nanti versi Windows dan macOS tersedia di halaman [Releases](https://github.com/qalvinahmad/ggstream/releases), dan GG Stream memeriksa pembaruan dari sana.

## Kebutuhan sistem

- macOS 13 atau lebih baru
- Windows 64-bit

## Tentang repo ini

Repo ini adalah etalase dan tempat rilis GG Stream. Kode sumbernya ada di repo privat dan bisa diperlihatkan atas permintaan.

GG Stream dikembangkan dari [Obs Lite](https://github.com/25Dark25/ObsLite) (Lisensi MIT, Copyright © 2026 Darkk).
