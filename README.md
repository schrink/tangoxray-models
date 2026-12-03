# TangoXray RX downloads

Public downloads for TangoXray RX, the AI noise-reduction receiver app for ham radio SSB.

- **App releases** (installers for macOS, Windows, Linux, plus `latest.json` for the in-app
  updater): see [Releases](../../releases). The newest app release is always "Latest";
  the in-app updater reads `releases/latest/download/latest.json`.
- **Speech models** for Live Transcript are published as pre-releases (`v2b`, ...), downloaded
  on demand by the app and checked against the SHA-256 below.

The app's source code is not in this repository.

## ggml-small-ham-v2b-q5_1.bin

- Base: [OpenAI Whisper small](https://github.com/openai/whisper) (MIT), whisper.cpp GGML format, Q5_1.
- Fine-tuned for amateur-radio SSB voice: encoder only, decoder (language model) left as in Whisper,
  so it hears better through HF noise without inventing text.
- Training data: synthetic QSOs (many TTS voices) plus read speech, passed through a simulated
  HF receiver chain with real band noise.
- Size 190,085,487 bytes. SHA-256 `3995387e4e12b85f5c6219eaa3589f20c9927bd1b5e92db1749a85fb1f44015e`.

Usable with any whisper.cpp build (`whisper-cli -m ggml-small-ham-v2b-q5_1.bin ...`).

## License

MIT, same as the Whisper weights it is derived from. See LICENSE.
