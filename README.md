# Spezhe

Spezhe is an open-source macOS dictation app. Press a global hotkey, speak, and Spezhe transcribes your voice on-device with [WhisperKit](https://github.com/argmaxinc/WhisperKit). Audio and transcripts stay on your Mac.

The spezhe.com website is offline. This repository is the project's home.

## Download

Get the latest signed and notarized build from [GitHub Releases](https://github.com/hoyelam/Spezhe/releases).

## Build from source

Requirements: macOS 14.0 or later, Xcode 15 or later.

1. Open `spezhe.xcodeproj` in Xcode. Xcode resolves the Swift package dependencies.
2. Run the `spezhe` scheme.
3. When prompted, grant microphone and accessibility permissions.

See [CLAUDE.md](CLAUDE.md) for the project structure and architecture.

## Updates

Release builds check for updates with [Sparkle](https://sparkle-project.org). The feed is [`appcast.xml`](appcast.xml) in this repository. Builds from 2026.2 and earlier read the feed from spezhe.com, so they no longer find updates. Download a newer version from Releases instead.

## Privacy and terms

The [privacy policy](https://github.com/hoyelam/spezhe-site/blob/main/privacy.html) and [terms of use](https://github.com/hoyelam/spezhe-site/blob/main/terms.html) are kept in the archived [spezhe-site](https://github.com/hoyelam/spezhe-site) repository.
