<p align="center">
  <img src="icon.png" width="128" height="128" alt="tinyasr Android logo" />
</p>

# tinyasr Android

Lightweight on-device speech recognition for Android, wrapping the prebuilt WebAssembly engine from [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr).

## Features

- **75 languages** via on-demand quantized INT4 Zipformer models (~30–38 MiB each, cached locally after first download)
- **Tiny APK (~3.8 MB)** — models are fetched on demand rather than bundled
- **On-device & private** — audio never leaves your device; transcription runs locally in WebAssembly (`tinyasr.wasm` / `tinyasr-relaxed.wasm`)
- **Live microphone recording** with runtime `RECORD_AUDIO` permission handling
- **Audio file transcription** via Android's native file picker
- **Automatic punctuation, capitalization, timestamps & Silero VAD** powered by upstream `tinyasr`

## Build from source

```bash
gradle assembleDebug --no-daemon
```

> On Termux/ARM64, `gradle.properties` overrides `android.aapt2FromMavenOverride` to use the local ARM64 `aapt2`.

## License

Apache-2.0 (same as upstream [tinyasr](https://github.com/dkaraush/tinyasr)).
