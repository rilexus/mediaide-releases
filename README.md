# Mediaide

Mediaide is a desktop app for macOS and Windows that works on [Threads](https://www.threads.com),
Instagram, and LinkedIn for you. An AI assistant finds and likes posts, drafts replies, and writes
and schedules posts when you ask it to. By default, it asks you before it publishes anything.

## Download

[Download the latest version of Mediaide](https://github.com/rilexus/mediaide-releases/releases/latest),
and choose the file for your computer:

| System | File |
| --- | --- |
| macOS, on Apple silicon | `Mediaide-<version>-arm64.dmg` |
| Windows, 64-bit Intel or AMD | `Mediaide-Setup-<version>.exe` |

The app isn't signed yet, so macOS and Windows warn you when you first open it.

### Open the app on a Mac for the first time

1. Open the `.dmg` file, and drag Mediaide to your **Applications** folder.
1. Open Mediaide, and close the warning.
1. Go to **System Settings > Privacy & Security**, scroll down to the message about Mediaide, and
   click **Open Anyway**.
1. Confirm that you want to open it.
1. If macOS asks for access to your keychain, enter your Mac password, and click **Always Allow**.
   Mediaide uses the keychain to encrypt your DeepSeek API key.

### Open the app on Windows for the first time

If Microsoft Defender SmartScreen shows a warning, click **More info**, and then click
**Run anyway**.

## What you need

- [Google Chrome](https://www.google.com/chrome/). The app opens its own Chrome window, where you
  sign in to each platform once.
- A DeepSeek API key, which you enter in **Settings**. The key is encrypted and stays on your
  computer.

## Demo and full version

Without a license key, the app runs as a free demo, with up to 5 likes, 2 replies, and 1 post or
thread in 24 hours. With a license key, you can set each limit up to 500. To unlock the full
version, paste your key under **Settings > License**.
