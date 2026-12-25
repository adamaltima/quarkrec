# QuarkRec

A tiny screen recorder that just works. Free, offline, and open source.

**[QuarkRec 2.0.0](https://jeanribeiro.dev/quarkrec/)** is a native screen recorder for Windows and Linux, rewritten in Rust.

[Windows installer](https://github.com/jeeanribeiro/quarkrec/releases/download/v2.0.0/QuarkRec-Setup.exe) · [Windows portable](https://github.com/jeeanribeiro/quarkrec/releases/download/v2.0.0/QuarkRec.exe) · [Ubuntu 24.04 x64](https://github.com/jeeanribeiro/quarkrec/releases/download/v2.0.0/QuarkRec-amd64.deb) · [SHA-256 checksums](https://github.com/jeeanribeiro/quarkrec/releases/download/v2.0.0/SHA256SUMS.txt)

The binaries are unsigned. The macOS backend is available in source only. [Screen Recorder 1.0 for Electron](https://github.com/jeeanribeiro/quarkrec/releases/tag/v1.0.0) remains available for existing users.

<p><img src="docs/app/dark.png" alt="QuarkRec recorder in dark mode" width="330"> <img src="docs/app/settings.png" alt="Video settings with tabs for Audio and General" width="330"></p>

The new dark theme uses static translucent layers. Switch to [light mode](docs/app/light.png) in **Settings → General**. Existing theme preferences are preserved. Choose **Video** for output settings or **Audio** for inputs and volume. The quality summary on the home screen opens Video directly.

Choose a display, window or region. Enable the microphone and desktop sound separately. Press **Record** or use Ctrl+Shift+R (Command+Shift+R on macOS). Pause and resume from the recorder or the tray where supported. Stop to open the library. The app never uploads recordings, checks for updates in the background, or requires an account.

- Defaults to a 1080p ceiling, 30 fps, balanced quality and silent video. The capture keeps the source aspect ratio.
- English and Brazilian Portuguese, light and dark themes, cursor toggle, countdown, device and volume controls, output folder and keyboard shortcut.
- Local H.264 MP4 with optional 48 kHz AAC. The library can open, copy, rename or send a clip to the trash. GIF, WebM and manual MP4 conversion require a separate FFmpeg installation on PATH.
- Interrupted recordings appear in the recovery prompt. Recovery makes a copy from complete MP4 fragments and preserves the partial file. Very short recordings can have no playable fragments.

## Platform status

| Target | Capture and encoding | Validation so far |
| --- | --- | --- |
| Windows 10 22H2 / 11 x64 | Windows Graphics Capture, D3D11, Media Foundation, WASAPI | Windows 11 self-capture, crop, recovery and synthetic audio tested |
| Linux x64 | GStreamer with X11 or XDG Desktop Portal and PipeWire | Ubuntu 24.04 X11 tested under Xvfb. Wayland, hardware encoders and Flatpak pending |
| macOS 13+ | ScreenCaptureKit, AVFoundation, VideoToolbox | Swift bridge syntax checked. Native builds, permissions and both CPU architectures pending |

See [engineering measurements and outstanding hardware checks](docs/validation.md) for the scope of testing before 2.0.0.

## Build

Use a current stable Rust toolchain with Cargo and the platform SDK. The workspace uses Rust 2024 and Slint with Winit and the software renderer. The native app has no Electron or Node runtime.

**Windows** needs the MSVC x64 toolchain, Windows 10 or 11 SDK, and Media Foundation. Windows N editions need the Media Feature Pack. For an installer, install NSIS.

**macOS** needs Xcode with the macOS SDK, command line tools and Swift. Set `MACOSX_DEPLOYMENT_TARGET=13.0`. Grant screen recording and microphone access in System Settings when needed.

**Ubuntu 24.04** needs the following packages for building and testing.

```sh
sudo apt-get install build-essential pkg-config libfontconfig1-dev libgstreamer1.0-dev \
  libxkbcommon-dev libx11-dev libwayland-dev libdbus-1-dev libxdo-dev \
  libgtk-3-dev libayatana-appindicator3-dev libasound2-dev \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-x gstreamer1.0-pulseaudio \
  gstreamer1.0-pipewire xdg-desktop-portal xvfb xauth ffmpeg
```

For Wayland, use the portal backend for your compositor and a running PipeWire session. The system chooses the source. Region coordinates are relative to that source. Shortcut support depends on the portal. Some desktops need an extension to show tray icons.

```sh
cargo test --workspace --locked
cargo build --release --locked -p quarkrec
cargo run --release --locked -p quarkrec
```

See [packaging](RELEASING.md) and [contributor notes](CONTRIBUTING.md).

## Data and compatibility

QuarkRec keeps its own `QuarkRec/settings.json` under the OS configuration directory. On first launch it looks for compatible legacy settings, including frame rate, audio sources and the save directory. Recordings default to the system video folder under `Screen Recordings`. Existing WebM, MP4, GIF and `.screenrec` metadata are read in place. No batch conversion runs. The [original Electron source](https://github.com/jeeanribeiro/quarkrec/tree/v1.0.0) is preserved under the v1.0.0 tag.

During a take, `*.partial.mp4` and `*.journal` files are expected. Keep them together after a failure. Never delete a partial file until the recovered clip has been checked. An original partial may remain after recovery.

## License

QuarkRec's own code is [MIT licensed](LICENSE). The UI is built with [Slint](https://slint.dev) under its royalty-free license, which needs this badge on the public download page when the AboutSlint widget is not shown in the app.

[![Made with Slint](https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png)](https://slint.dev)

 Third-party crates, codecs, media frameworks and optional tools retain their respective licenses.
