# Mediaide

Mediaide is a desktop app for macOS and Windows that works on [Threads](https://www.threads.com),
[Instagram](https://www.instagram.com), [LinkedIn](https://www.linkedin.com), [X](https://x.com), and
[Reddit](https://www.reddit.com) for you. An AI assistant finds and likes posts, drafts replies, and
writes and schedules posts when you ask it to. What it can do depends on the platform: see
[Platforms](#platforms). By default, it asks you before it publishes anything.

For an overview in English, German, or Russian, see the
[Mediaide website](https://mediaide-website.vercel.app).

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
   Mediaide uses the keychain to encrypt your API key.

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
- An API key for DeepSeek, Anthropic, OpenAI, or Google Gemini, or a server with an
  OpenAI-compatible API, such as Ollama. Choose the provider and enter the key under
  **Settings > AI model**. The key is encrypted and stays on your computer.

## Features

### Platforms

| Action | Threads | Instagram | LinkedIn | X | Reddit |
| --- | --- | --- | --- | --- | --- |
| Search | Yes | Yes | Yes | Yes | Yes |
| Read profiles | Yes | Yes | Yes | No | No |
| Like posts | Yes | Yes | Yes | Yes | Yes, as upvotes |
| Reply to posts | Yes | Yes, as comments | Yes, as comments | Yes | No |
| Publish posts | Yes | Yes, with at least one image | Yes | Yes | Yes, in a community |
| Publish threads of several posts | Yes | No | No | No | No |
| Schedule posts | Yes | Yes | Yes | No | No |

- A post can have up to 10 images, or up to 4 on X. Instagram takes JPEG and PNG images.
- A LinkedIn post can have one video instead of images. The other platforms take only images so far.
- On Reddit, the assistant can't post yet in communities that require a flair.
- Sign in to each platform you use in the app's Chrome window. For Threads, Instagram, and LinkedIn,
  you can ask the assistant to open the platform first.

### Images and videos

- Keep images for your posts in the **Media** section, or attach them to a message, and ask the
  assistant to post them.
- To post a video on LinkedIn, add it in the **Media** section first. It can be an MP4, MOV, WebM, or
  MKV file of up to 5 GB.

### Scheduled posts and recurring tasks

- Ask the assistant to publish a post on Threads, Instagram, or LinkedIn, or a thread on Threads,
  later, such as "tomorrow at 9". You approve the post and the time first.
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
