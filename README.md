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

### Upgrade from Threads 0.4.0 or earlier

Mediaide used to be called Threads. To upgrade:

1. Quit the old Threads app before you open Mediaide. On first start, Mediaide moves your
   conversations, settings, and Chrome sign-in to its own folder.
1. If Mediaide asks for your DeepSeek API key, enter it again.
1. After you check that everything is there, delete the old app.

## What you need

- [Google Chrome](https://www.google.com/chrome/). The app opens its own Chrome window, where you
  sign in to each platform once.
- A DeepSeek API key, which you enter in **Settings**. The key is encrypted and stays on your
  computer.

## Features

### Threads, Instagram, and LinkedIn

- On Threads, the assistant can find posts, like and reply to them, and publish posts and threads.
- On Instagram, the assistant can search, read posts and profiles, like posts, and publish posts
  with 1 to 10 JPEG or PNG images.
- On LinkedIn, the assistant can like posts and publish text posts.
- To sign in, ask the assistant to open the platform, and then sign in in its Chrome window.

### Scheduled posts and recurring tasks

- Ask the assistant to publish a Threads post or thread, or an Instagram post, later, such as
  "tomorrow at 9". You approve the post and the time first.
- Ask for regular work, such as "every morning, find five new posts about a topic and draft
  replies". Nothing is published until you allow it.
- Review the drafts from recurring tasks in the **Pending** view, one at a time or all at once.
- Change, pause, or cancel what's planned in the **Scheduled** tab.

Scheduled posts and recurring tasks run only while Mediaide is running. You can close the window,
but don't quit the app.

### Knowledge base and memory

- The assistant can keep Markdown files about your business and use them when it writes. Choose
  the folder in **Settings**.
- The assistant can remember facts you tell it. To see or delete them, go to **Settings**.
- The assistant can search your earlier conversations.
- Give the assistant a link to a web page, and it can turn the page into a post or thread.

### Browser

You can choose which Chromium browser the assistant uses under **Settings > Browser**. Mediaide is
tested only with Google Chrome.

## Demo and full version

Without a license key, the app runs as a free demo, with up to 5 likes, 2 replies, and 1 post or
thread in 24 hours. With a license key, you can set each limit up to 500. To unlock the full
version, paste your key under **Settings > License**.
