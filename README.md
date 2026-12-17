<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="Hushscribe icon">
</p>

<h1 align="center">Hushscribe</h1>

<p align="center">
  <b>Offline transcription for Android.</b> Record or import audio, get text you can edit and export.<br>
  It all runs on your phone. Nothing is uploaded.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.soakout.hushscribe"><b>Get it on Google Play</b></a> ·
  App Store: coming soon ·
  <a href="https://hushscribe.soakout.com">Website</a> ·
  <a href="https://hushscribe.soakout.com/privacy">Privacy</a>
</p>

<p align="center">
  <img src="assets/01-library.png" width="200" alt="Recordings list">
  <img src="assets/02-editor.png" width="200" alt="Transcript editor with playback">
  <img src="assets/03-export.png" width="200" alt="Export as .txt or .srt">
  <img src="assets/05-privacy.png" width="200" alt="Your audio never leaves this phone">
</p>

---

## What it does

- **Record or import.** Record a class, a meeting or a voice memo; it keeps recording with the screen locked. Or bring in audio and video from your files or another app's Share menu: m4a, mp3, wav, ogg, opus, amr, mp4 and more.
- **Transcribe on device.** An open-source Whisper model runs on the phone. Transcription keeps going while you use other apps.
- **Edit and export.** Tap any line to hear that moment again, fix a word, and it saves as you type. Export plain text or `.srt` subtitles with timestamps, edits included.

Made for lectures, interviews and subtitles for your own videos. 100 languages, detected automatically.

## Privacy

- No account, no cloud, no upload. No analytics, ads or tracking: the Google Play data safety section declares no data collected or shared.
- The only network use is the one-time model download (57 MB for Fast, 181 MB for Accurate) and the Google Play purchase.
- After that it works in airplane mode.

## Free and paid

The first 3 transcriptions are free, export included. Then **$7.99 once** for unlimited transcriptions. No subscription, no per-minute fees. On a new phone, restore your purchase from Settings with the same Google account.

## Requirements

Android 7.0 or later. An iPhone version is coming soon.

## Feedback

Found a bug or want a feature? [Open an issue](../../issues/new). For anything private, write to [hi@soakout.com](mailto:hi@soakout.com).

---

Hushscribe is closed source. This repository holds the public issue tracker and release notes, and mirrors the
two Whisper model files the app downloads (release [models-v1](../../releases/tag/models-v1)), for networks that
cannot reach Hugging Face.
This Hushscribe is `com.soakout.hushscribe` on Google Play. Other apps with the same name are not ours.
Speech recognition uses [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and OpenAI Whisper model weights, both MIT licensed.
