# ClipKnife (素刀) — local media management and AI shot search for Windows

**English** · [简体中文](./README-zh.md)

**ClipKnife is a Windows desktop app for finding images, video shots and spoken passages in your own media.** Describe a shot, supply a reference image or search an interview transcript. A video result takes you back to the source file with the shot’s start and end timecodes. Your footage stays in its original folders.

This is the public documentation repository for the closed-source desktop app. Get the installer for your region from the official site. [International download](https://clipknife.net/download/) · [中国大陆下载](https://clipknife.cn/download/) · [User manual](https://clipknife.net/manual/) · [Release notes](https://clipknife.net/changelog/)

## What can I search for?

| What you remember | What to do | What to review |
| --- | --- | --- |
| A barista pouring milk into a cup | Enter a description in visual search | Matching photos and timecoded shots, even when the camera used numbered filenames |
| The composition of a shot | Search with a still or reference image | Visually similar pictures and shots in the indexed folders |
| Someone saying “we opened in March” | Enable transcription for video, wait for indexing, then search for the phrase | The matching passage in the interview, with enough context to check the quote |

## From a drive to the timeline

1. Add a folder on your PC, an external drive or a NAS share your Windows account can read. ClipKnife indexes files in place. Keep the drive accessible to preview or edit the originals.
2. Start with one shoot. Let the visual index finish. Audio and video transcription have separate switches, both off by default. Enable the one you need for dialogue search.
3. Preview a match at its timecode, check both ends and collect the shot in a group. You can export a clip or send one selected shot and its source range to an open editor timeline.

Jianying requires its companion draft service and an open draft. Premiere Pro requires the ClipKnife Connect (素刀连接) panel and an active sequence. The documented Jianying builds are 5.9.0.11632 and 11.6.0.14552. The Premiere integration requires Windows Premiere Pro 26.0 or later and plugin 0.2.0 or later. Version 26.0.0 is the tested Premiere build. [Editor setup](https://clipknife.net/scenes/send-shots-to-editors/)

## Frequently asked questions

### How does ClipKnife handle a large library?

The first scan and index take time and need space for thumbnails, model files and indexes. Add one folder first and check its tasks before indexing a whole drive. Visual search works from sampled frames. A brief detail can fall between samples, and a similar-looking shot can be a false match. [Shot search guide](https://clipknife.net/scenes/search-video-content/)

### Can I find an exact quote in an interview?

Search the locally indexed transcript and play the source at the returned time. Noise, accents or overlapping speakers can change the recognized words. For existing recordings, run the missing-transcript task after enabling the appropriate switch. [Dialogue search guide](https://clipknife.net/scenes/search-video-dialogue/)

### Does ClipKnife upload the footage?

Local indexing, shot detection, search and transcription keep original media on your machine. Online activation, license checks, updates and component downloads use the internet. If enabled, an external vision service receives selected images or sampled frames. LAN sharing can send queries, previews and requested files between paired devices. [Privacy and connectivity](https://clipknife.net/privacy/en/)

### What else can I do with a selected shot?

Group it for a project, export the selected range or send it to a compatible editor for the final cut. Optional creative tools include video analysis and highlights, text to speech, video enhancement and batch shot splitting. Their component and hardware requirements vary. [User manual](https://clipknife.net/manual/) · [Hardware requirements](https://clipknife.net/faq/#what-hardware-does-local-ai-require)

## Pricing

As of December 4, 2026, the **international license is USD 20.00**. The **mainland China license is CNY 49 on promotion** (regular price CNY 99). Both are one-time purchases. Each device can claim one free 7-day online trial per region. Orders and licenses are region-specific. Check the relevant store before buying. [International pricing](https://clipknife.net/purchase/) · [中国大陆价格](https://clipknife.cn/purchase/)

Requires **64-bit Windows 10 22H2 or Windows 11 and at least 16 GB of RAM**. ClipKnife is available for Windows only. Allow additional disk space for indexes and models. [Windows requirements](https://clipknife.net/#download)

## How ClipKnife compares

Checked December 4, 2026. “Unspecified” means the linked documentation does not describe that particular workflow. Plan prices and features can change.

| Tool and platform | Finding a shot inside a video | Finding dialogue | File handling | Pricing model | Sources |
| --- | --- | --- | --- | --- | --- |
| ClipKnife · Windows | Text or reference image returns shots with start and end timecodes | Search locally transcribed speech | Indexes original paths | One-time regional license | [Shot search](https://clipknife.net/scenes/search-video-content/) · [Pricing](https://clipknife.net/purchase/) |
| Eagle · Windows / macOS | Video preview and image similarity search. Shot-level retrieval is unspecified. | Unspecified | Copies imports into an Eagle library by default | One-time license | [Product](https://cn.eagle.cool/) · [Import behavior](https://cn.eagle.cool/support/article/how-to-import-files-into-eagle-without-copying-the-original-files) |
| Billfish · Windows / macOS | Image content and similarity search. Shot-level retrieval is unspecified. | Unspecified | Copy, move or index files in place | Free personal option | [Product](https://www.billfish.cn/) · [Import methods (Chinese)](https://clipknife.cn/compare/billfish/) |
| VideoButler (影库管家) · Windows | Semantic library search. Shot boundaries are unspecified. | Matches attached subtitles and jumps to the line | Scans existing media folders | CNY 99 one-time | [Manual](http://www.fire-tu.com/help.html) |
| Feiniu Seek (飞牛素材库) · fnOS / NAS | On-device AI locates a video frame and its time | Unspecified | Manages project folders on the NAS | Free personal tier. Team tier with visual search is currently CNY 299/year. | [Product](https://fnnas.cn/seek) · [Plans](https://fnnas.cn/seek-price) |
| ShotAI · Windows / macOS | Searches shots after AI analysis | Finds related spoken material. Review the source for the exact words. | Keeps originals locally and processes derived data in the cloud | Indexing per minute and search per query. The monthly Agent plan is currently free on promotion. | [Pricing](https://www.shotai.io/en#pricing) · [Search workflow](https://www.shotai.io/en/docs/ai-assistant) |
