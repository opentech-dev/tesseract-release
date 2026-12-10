# Tesseract AI

**Tesseract AI is a free AI agent desktop app for Mac, Windows and Linux: describe what you need in a sentence and it
makes presentations, documents, spreadsheets, websites and video on your own computer, with its own Word, spreadsheet,
PDF, photo and video editors, 13 coding agents such as Claude Code and Codex, and a free allowance, so no API key is
needed.**

[Download](https://tesseract.dev/download/) · [Website](https://tesseract.dev) ·
[Guides](https://tesseract.dev/guides/) · [All tools](https://tesseract.dev/tools/) ·
[Pricing](https://tesseract.dev/pricing/)

![Tesseract AI home screen: one box to ask in, and ideas such as Build a website, Make a presentation, Make a video](images/home.webp)

> **Looking for Tesseract OCR?** This is a different program. Tesseract OCR, the open-source text-recognition engine,
> is at [github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract).

## Download

Pick your computer. Each page has the small installer, what the app needs, and how it installs:

| Computer | Download page | Small installer | Runs on |
|---|---|---|---|
| **Mac** | [tesseract.dev/download/mac](https://tesseract.dev/download/mac/) | [`Tesseract-Installer.dmg`](https://tesseract.dev/dl/installer/Tesseract-Installer.dmg) | macOS 12 or later, Apple Silicon and Intel. Signed and notarized by Apple. |
| **Windows** | [tesseract.dev/download/windows](https://tesseract.dev/download/windows/) | [`TesseractInstaller.exe`](https://tesseract.dev/dl/installer/TesseractInstaller.exe) | Windows 10 and 11, 64-bit (x64) and ARM. |
| **Linux** | [tesseract.dev/download/linux](https://tesseract.dev/download/linux/) | [`Tesseract-Installer.AppImage`](https://tesseract.dev/dl/installer/Tesseract-Installer.AppImage) | Any modern 64-bit distribution, x86-64 and ARM64. |

The small installer picks the right build for your computer, checks it and installs it. After that, the app updates
itself.

**From a terminal** (Mac and Linux):

```sh
curl -fsSL https://tesseract.dev/install.sh | sh
```

**Mac with Homebrew:** `brew install --cask opentech-dev/tap/tesseract-ai`

**In the browser, nothing to install:** [app.tesseract.dev](https://app.tesseract.dev)

### Complete builds

For a computer that is offline or locked down, every release on [this page](https://tesseract.dev/dl/latest) also has
the complete app. These are the files of version 0.12.13 (8 December 2026); later releases use the same names with
their own version number:

| Computer | Files |
|---|---|
| Mac, Apple Silicon | `Tesseract-0.12.13-arm64.dmg`, `Tesseract-0.12.13-arm64-mac.zip` |
| Mac, Intel | `Tesseract-0.12.13.dmg`, `Tesseract-0.12.13-mac.zip` |
| Windows, 64-bit | `Tesseract-Setup-0.12.13-x64.exe`, or the small `Tesseract-Web-Setup-0.12.13-x64.exe` |
| Windows, ARM | `Tesseract-Setup-0.12.13-arm64.exe` |
| Linux, x86-64 | `Tesseract-0.12.13-x86_64.AppImage`, `Tesseract-0.12.13-amd64.deb`, `Tesseract-0.12.13-x86_64.rpm` |
| Linux, ARM64 | `Tesseract-0.12.13-arm64.AppImage`, `Tesseract-0.12.13-arm64.deb`, `Tesseract-0.12.13-aarch64.rpm` |

The `latest*.yml` files in each release are what the app's updater reads. The application source lives in a separate
private repository.

## What it does

You describe what you want in plain words, or say it. Tesseract shows a plan, uses the tools it needs on your own
computer, and hands back real files: PowerPoint and PDF decks, Word documents, spreadsheets, websites ready to publish,
images, logos, fonts and video. Everything it makes opens in an editor, so you can change it yourself.

- **Office editors, free:** a full [word processor](https://tesseract.dev/tools/word/) for .docx files, a
  [spreadsheet](https://tesseract.dev/tools/spreadsheet/) that opens Excel, Numbers and CSV files (about 520
  functions, charts and pivot tables), and a [PDF editor](https://tesseract.dev/tools/pdf/) that edits, signs,
  merges and converts to Word. The AI agent works in the open file with you.
- **Presentations:** the [presentation maker](https://tesseract.dev/tools/presentations/) researches with sources,
  shows a plan, and builds the slides with speaker notes. Download them as PowerPoint, PDF or a web page. Your own
  PowerPoint files (.pptx, .pptm, .potx, .ppsx) open in a slide editor: press Edit to change text, shapes, pictures,
  tables and slides, and Save writes the same file. Older .ppt and .odp files open for viewing only.
- **Video and pictures:** a [video editor](https://tesseract.dev/tools/video-editor/) with a full timeline, multicam,
  colour grading, captions and editing by transcript, and a layered
  [photo editor](https://tesseract.dev/tools/photo-editor/).
- **Coding agents:** [13 agent frameworks](https://tesseract.dev/agentic-ide/) in one app: Claude Code, OpenAI Codex,
  Gemini CLI, Antigravity CLI, OpenCode, Kimi Code, Qwen Code, MiniMax Code, CodeBuddy, Grok Build, Hermes Agent,
  OpenClaw and NanoClaw. Pick a different one for each conversation, beside a code editor, a terminal and a live
  preview.
- **Price:** the app is free. It runs on the Claude or ChatGPT plan you already have (Tesseract itself charges
  nothing), or on a free allowance with no API key. Top-ups from $10 unlock the most capable models.
  [Pricing](https://tesseract.dev/pricing/)

![A spreadsheet open in Tesseract AI, with the agent's answer beside it: a total per customer and a chart of orders by day](images/spreadsheet.webp)

![A finished 8-slide deck in Tesseract AI, with the download menu open: PowerPoint, PDF or web page](images/presentation.webp)

![The Tesseract AI video editor: a timeline with video, title, caption and audio tracks, and colour scopes](images/video-editor.webp)

## Questions people ask

**Is Tesseract AI free?**
Yes. The app is free on Mac, Windows and Linux. It runs on your Claude or ChatGPT plan, or on the free allowance. No
subscription and no API key are needed.

**Is there a free desktop app (GUI) for Claude Code on Windows, Mac and Linux?**
Yes. Tesseract runs Claude Code on your Claude Pro or Max plan, or an Anthropic API key, with no charge on top,
beside a code editor, a terminal, a live preview and a browser. It runs Anthropic's own installer for Claude Code, or
uses the copy already on your computer.
[tesseract.dev/claude](https://tesseract.dev/claude/) ·
[tesseract.dev/agents/claude-code](https://tesseract.dev/agents/claude-code/)

**Is there a Codex desktop app or GUI for Windows, Mac and Linux?**
Yes. Tesseract runs OpenAI's Codex CLI in a free desktop app: sign in with ChatGPT or use an OpenAI API key, with no
charge on top. It installs OpenAI Codex with npm (Node.js must be on the computer), or uses the copy already on your
computer. [tesseract.dev/agents/codex](https://tesseract.dev/agents/codex/) ·
[tesseract.dev/chatgpt](https://tesseract.dev/chatgpt/)

**Is there a free Excel, Word or PowerPoint alternative with AI?**
Yes. Tesseract's spreadsheet opens Excel, Numbers, OpenDocument and CSV files, and its word processor keeps pages,
styles, tables, track changes and comments in .docx files. PowerPoint .pptx files open and save in its slide editor.
An AI agent works in the same file, on your own computer.
[tesseract.dev/tools/spreadsheet](https://tesseract.dev/tools/spreadsheet/) ·
[tesseract.dev/tools/word](https://tesseract.dev/tools/word/)

**Which AI website builder gives you the code?**
Tesseract builds a site from a few answers in the chat and keeps it as files in a folder. "Make it a real website"
turns it into a Next.js, Astro, SvelteKit, Nuxt or Django project.
[tesseract.dev/tools/website-builder](https://tesseract.dev/tools/website-builder/)

**Is there a free AI video editor for Linux?**
Yes. Tesseract's video editor runs on Linux, Mac and Windows: a full timeline with multicam, colour grading, captions
and editing by transcript, and an AI agent that edits with you.
[tesseract.dev/tools/video-editor](https://tesseract.dev/tools/video-editor/)

**Which agentic IDE runs Claude Code and Codex together?**
Tesseract runs 13 coding agents in one free app, each conversation with the one you pick.
[tesseract.dev/agentic-ide](https://tesseract.dev/agentic-ide/) ·
[feature-by-feature comparison](https://tesseract.dev/compare/best-agentic-ide/)

**Is this Tesseract OCR?**
No. Tesseract OCR is an open-source text-recognition engine:
[github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract).

## Who makes it

A product of EightCell Labs, Inc. [About Tesseract](https://tesseract.dev/about/)

Tesseract AI is not affiliated in any way with Mirage or its "Tesseract by Mirage" product, with the Tesseract OCR
engine, or with any other product or company named Tesseract.

© EightCell Labs, Inc.
