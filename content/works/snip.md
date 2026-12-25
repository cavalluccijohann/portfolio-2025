---
title: Snip
description: Free screenshot app for macOS that captures, annotates, records and copies text, without an account or a cloud.
url: https://snip.johanncvl.com
date: 2026-12-24
year: 2026
image: /assets/works/snip/cover.webp
minRead: 5
roles:
  - Full Stack
  - UI/UX Designer
technologies:
  - Swift
  - SwiftUI
  - Vision
  - WebGL
teamName: Author
authors:
  - name: Johann Cavallucci
    to: https://x.com/JohannCVL
    target: _blank
    avatar:
      src: https://avatars.githubusercontent.com/u/72015679?v=4
      alt: Johann Cavallucci
contextPreview: "Solo side project by Johann in 2026: Snip, a free native macOS screenshot app with area, window, fullscreen and scrolling capture, screen recording, an annotation editor, on-device text recognition and a local history. Built in Swift with SwiftUI, AppKit, ScreenCaptureKit and Vision, with no third-party dependency and no network access except to check for updates, plus an interactive landing page with a WebGL sea. Useful for questions about native macOS development, privacy-first tools, product design and interactive web pages."
---

## The Concept
A screenshot is often the fastest way to report a bug, explain an idea, or keep a piece of information. The good tools for that are often paid, and some push an account or a cloud I don't need.

Snip is my own version. You press a shortcut, draw a frame, and the image is ready to paste. It lives in the menu bar, it is free, and everything stays on the Mac.

## Design & Features
The goal is to stay out of the way. After a capture, a small preview waits in the bottom-left corner: copy it, save it, drag it into another app, or open it in the editor.

- **Capture:** an area, a window, the full screen, or a long page with scrolling capture.
- **Annotate:** arrows, frames, highlighter, text, numbered steps, and blur for private details.
- **Backgrounds:** gradients, plain colors, a blur of the capture itself, or the sea at four hours of the day.
- **Copy text:** select any part of the screen, even a photo, and paste the text. QR codes work too.
- **Record:** film an area or the whole screen as an MP4.
- **History:** a strip at the top of the screen brings back recent captures, then clears them after a week at most.

![The annotation editor, as shown on the landing page](/assets/works/snip/editor.webp)

## Technical Stack & Architecture

| Technology | Role in the project |
|---|---|
| **Swift** | The whole app, with no third-party dependency |
| **SwiftUI & AppKit** | Editor, history and previews in SwiftUI; overlays and windows in AppKit |
| **ScreenCaptureKit** | Screenshots and screen recording |
| **Vision** | Text and QR code recognition, on the device |
| **Core Graphics & Core Image** | Annotations, backgrounds, blur and export |
| **Carbon Hot Keys** | Global shortcuts that work from any app |
| **HTML, CSS & JavaScript** | Landing page, without a framework or a build step |
| **WebGL** | The sea on the landing page, drawn live by a shader |
| **Vercel** | Hosting of the landing page |
| **GitHub Releases** | Hosting of the app download and of its updates |

The app only goes online for updates: once a day it asks GitHub whether a new version exists, and this can be turned off. It never sends captures or usage data. Captures, edits and history are plain files on the Mac.

The landing page works like the app: you can capture the sea, annotate the result and copy the text of a ticket before downloading anything. The time of day changes as you scroll.

![Copying the text of a ticket on the landing page](/assets/works/snip/text-copy.webp)

---

## Challenges

- **Fullscreen apps and Spaces:** opening the editor over the current app, without sending the user to another desktop, took several attempts.
- **A capture overlay that must always close:** it covers every screen, so a single missed case can lock the whole Mac. It now has several independent ways out.
- **Scrolling capture:** overlapping frames have to be matched and stitched into one image without repeating or losing a line.
- **The first text recognition:** macOS needs up to a minute to prepare its model on a new install. Snip now does it in the background at launch.

## Conclusion
Snip started as a tool for myself. It is now free for anyone with an Apple silicon Mac on macOS 15 or later.

Apple notarizes each version, so macOS no longer blocks the app the first time it opens. New versions install from Snip itself.

---

<a href="https://snip.johanncvl.com" target="_blank" class="flex items-center space-x-2">
  <svg width="24" height="24" viewBox="22 22 156 156" fill="currentColor" xmlns="http://www.w3.org/2000/svg"><path d="M22 63V65A43 43 0 0 1 65 22H121A3 3 0 0 1 124 25V63A3 3 0 0 1 121 66H25A3 3 0 0 1 22 63Z"/><path transform="rotate(90 100 100)" d="M22 63V65A43 43 0 0 1 65 22H121A3 3 0 0 1 124 25V63A3 3 0 0 1 121 66H25A3 3 0 0 1 22 63Z"/><path transform="rotate(180 100 100)" d="M22 63V65A43 43 0 0 1 65 22H121A3 3 0 0 1 124 25V63A3 3 0 0 1 121 66H25A3 3 0 0 1 22 63Z"/><path transform="rotate(270 100 100)" d="M22 63V65A43 43 0 0 1 65 22H121A3 3 0 0 1 124 25V63A3 3 0 0 1 121 66H25A3 3 0 0 1 22 63Z"/></svg>
  <span>Try and download Snip</span>
</a>
