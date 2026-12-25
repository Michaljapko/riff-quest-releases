# Riff Quest: guitar practice app for Windows, macOS and Linux

Riff Quest is a free guitar practice tracker. You log what you play, and it turns that time into points, a streak, a level and a place on the rankings. This repository holds the installers for the desktop app, which reads your guitar straight from an audio interface.

**[Download the latest version](https://github.com/Michaljapko/riff-quest-releases/releases/latest)** · [See what the desktop app does](https://riff.quest/features/desktop-guitar-practice-app) · [Use it in the browser](https://riff.quest)

[![Latest version](https://img.shields.io/github/v/release/Michaljapko/riff-quest-releases?label=version&color=06b6d4)](https://github.com/Michaljapko/riff-quest-releases/releases/latest)

![A guitar exercise in Riff Quest: scrolling tablature with a metronome at 80 bpm and a session timer](images/guitar-practice-session.webp)

## Which file do I download?

Open the [latest release](https://github.com/Michaljapko/riff-quest-releases/releases/latest) and pick one file under **Assets**:

| System | File |
| --- | --- |
| Windows, 64-bit | `riff.quest-Setup-<version>.exe` |
| macOS, Apple Silicon (M1 and newer) | `riff.quest-<version>-arm64.dmg` |
| Linux, 64-bit | `riff.quest-<version>.AppImage` |

You can ignore the `.yml` and `.blockmap` files. The app uses them to update itself.

There is no build for Intel Macs. Riff Quest works there [in the browser](https://riff.quest).

## First launch

The installers aren't signed with a paid certificate, so your system stops the app once.

- **Windows:** choose **More info**, then **Run anyway**.
- **macOS 15 and newer:** try to open the app, then go to **System Settings → Privacy & Security** and choose **Open Anyway**.
- **macOS 14 and older:** right-click the app and choose **Open**.
- **Linux:** make the file executable with `chmod +x riff.quest-*.AppImage`, then run it.

After that the app downloads new versions by itself.

## What the desktop app adds

### Direct guitar input

The app opens your audio interface through ASIO or WASAPI on Windows and Core Audio on macOS. On one Windows computer with the same interface, input latency was 12 ms in the app and 120 ms in the browser. Your driver and buffer size change these numbers.

### Tone Studio and VST3 plugins

Play through a built-in amp, load Neural Amp Modeler captures (`.nam`) and use your own cabinet impulse responses (`.wav`). On Windows and Apple Silicon Macs you can also build a rack from VST3 plugins you own.

![Tone Studio in the Riff Quest desktop app: a gate, overdrive, Classic amp, cabinet and delay, with the amp's knobs below](images/tone-studio-guitar-amp.webp)

### Play along with the recording

Line up an audio file with a Guitar Pro tab. The recording then follows your practice tempo.

![Lining up a recording with a guitar tab in Riff Quest: the waveform above, the tab's numbered bars below](images/align-recording-with-tab.webp)

Your account and progress are the same as on the website.

## Questions

**Is it free?**
Yes. The app comes with a Riff Quest account, which is also free.

**Do I need an audio interface?**
No. You can practice and log sessions without connecting anything. Note detection also works with a microphone.

**Does it work offline?**
No. The app needs an internet connection.

**Is Riff Quest open source?**
No. This repository contains the installers, not the source code.

## Help

- Setup guide: [The desktop app, step by step](https://riff.quest/wiki/desktop-app)
- Problem with an installer or an update: [open an issue](https://github.com/Michaljapko/riff-quest-releases/issues)
- Anything else: [Discord](https://discord.gg/6yJmsZW2Ne)
