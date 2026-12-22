# Meta AI Saver

**English** | [Polski](README-Pl.md)

A Tampermonkey userscript for [meta.ai](https://www.meta.ai/) that captures your questions and the AI's answers live, shows them in a floating preview panel, and exports them to TXT, Markdown, HTML, PNG, PDF or JSON.

It handles more than plain text: attachments, AI-generated images and videos, weather/finance/places/product widgets, social post carousels, maps, SVG/Canvas charts, tables, task lists, code blocks and LaTeX math.

> This is an unofficial tool and is not affiliated with Meta.

 <img width="1920" height="1078" alt="Zapis Meta AI" src="https://github.com/user-attachments/assets/79eac3f6-67a7-4a8f-9dc5-241ac21aca95" />

## Features

- **Live capture** of questions (text, photos, video, file attachments) and answers, including answers that later disappear from the chat (marked with 🛡 as "rescued").
- **Floating panel** you can drag, resize and minimize. Position, size and view settings are remembered.
- **Rich rendering**: Markdown, headings, nested lists, task checkboxes, tables, code blocks, collapsible details and LaTeX math rendered with KaTeX, including wrapping of long equations.
- **Widgets recreated in the panel**: weather forecast, finance card with chart, places with a map, product grids, social post carousels and file cards. Map and chart snapshots (Canvas/SVG) are captured as images.
- **Media thumbnails** for user attachments and AI-generated images/videos, also embedded in PNG/PDF exports.
- **Deduplication and merging** of repeated scans, so scrolling a virtualized chat list does not duplicate or lose entries and icons.
- **Automatic UI language**: Polish or English, detected from the Meta AI interface language, with the browser language as a fallback. Switching the Meta AI language switches the panel live.
- **Debug mode** (🐞) with a copyable JSON report and DOM diagnosis, useful when reporting capture problems.

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser.
2. Open the userscript file from this repository and click **Raw**. Tampermonkey should offer to install it.
   - If that does not happen, open the Tampermonkey dashboard, create a new script, paste the file contents and save.
3. Open [meta.ai](https://www.meta.ai/). A **⋮⋮ AI Saver (0)** button appears in the bottom-right corner. The number is the count of captured entries.

### Permissions used

| Declaration | Why |
| --- | --- |
| `@match https://www.meta.ai/*` | The script only runs on Meta AI. |
| `@run-at document-start` | Hooks must be installed before the page creates its network calls and map canvas. |
| `@require` KaTeX (jsDelivr) | Rendering LaTeX math. |
| `unsafeWindow` | Capturing the page's Fetch/XHR (GraphQL/JSON) responses and hooking the map canvas. |
| `GM_xmlhttpRequest` + `@connect` | Downloading media thumbnails past CORS limits so they can be embedded in exports. Media hosts vary, hence `@connect *`. |

## Usage

Click the **⋮⋮ AI Saver** button to open the panel. Drag the panel by its header, drag the button itself to move it, and resize the panel from its corner.

| Control | Action |
| --- | --- |
| `<` `>` | Previous / next captured entry |
| `⟳` | Load history from the currently open chat (use after opening an existing conversation) |
| `↕` | Expand collapsed code lines in the page (e.g. "1 line hidden") and refresh |
| `🗑` | Clear the current chat from the list |
| `🐞` | Debug mode: network and image diagnostics |
| **All: On/Off** | Show the whole conversation joined into one view |
| **Q: On/Off** | Show or hide question bubbles |
| **Format: On/Off** | Formatted view vs. raw source text |
| Wrap icon | Wrap long lines and long equations |
| **Copy** | Copy the source text (Markdown) |
| **Jump to:** | Pick an entry from the list; **Delete** removes only that entry |

Tips:

- When you open an older conversation, scroll through it first so Meta AI loads the messages, then click `⟳`.
- If an answer contains collapsed code, click `↕` before loading so no lines are missing.
- The panel has its own vertical and horizontal scrollbars; the horizontal one helps with wide tables and raw text.

## Exports

Exports cover the currently selected entry, or the whole conversation when **All** is on.

| Button | Result |
| --- | --- |
| **TXT** | Plain text, widgets converted to text |
| **MD** | Markdown source, widgets converted to text, media as `[AI Image #N]` markers |
| **HTML** | Standalone web page with the formatted view |
| **PNG** | One long image with thumbnails embedded |
| **PDF** | Multi-page A4 document with thumbnails embedded |
| **PRINT** | Vector print via the browser print dialog (also "Save as PDF") |
| **JSON** | Cleaned captured data and history, without duplicates |

Videos are represented by thumbnails in image/PDF exports.

## Language

There is no language setting. The script detects the language in this order:

1. The page language (`<html lang>`), i.e. the Meta AI interface language.
2. The browser languages (`navigator.languages`).
3. English as the fallback.

Polish gives the Polish UI, anything else falls back to English. Changing the Meta AI language switches the panel, widgets and exports live, without reloading.

Text stored in the history (media markers such as `[AI Image #1]`, generic placeholders such as `[Files]`) is written in the current language and parsed back in both languages, so chats captured with the Polish UI still display and export correctly in English, and vice versa.

## How it works

- The script starts at `document-start` and hooks the page's Fetch/XHR stream to capture GraphQL/JSON payloads, plus a DOM scanner that serializes the visible chat (messages, widgets, cards, media) to Markdown.
- Both sources are merged and deduplicated, which also covers content that only exists in the DOM, such as map snapshots. The map canvas is hooked with `preserveDrawingBuffer` so snapshots are not blank.
- Captured history is kept per chat in the tab's `sessionStorage`; panel position, size and toggles are kept in `localStorage`.

## Privacy

- Everything runs locally in your browser. There is no server and nothing is uploaded.
- Network access is limited to loading KaTeX from the jsDelivr CDN and downloading media thumbnails from Meta's CDNs when an export needs them embedded.
- Chat history lives in `sessionStorage`, so closing the tab clears it. Export anything you want to keep.
- A debug report can contain fragments of your conversation. Review it before sharing it in an issue.

## Limitations

- Meta AI's page structure and payloads change over time; capture or a widget type may break until the script is updated. The `⟳` reload and the debug report help diagnose this.
- Very long conversations with many images make PNG/PDF exports heavy, because thumbnails are embedded as Base64.
- Only content that was loaded in the page can be captured; scroll older chats before loading them with `⟳`.

## Reporting issues

Open the panel, enable debug mode (🐞), click **Copy debug report (JSON)** and attach the report to your issue after removing anything private. The report includes the detected UI language (`language`, `languageSource`, `languageRaw`), a summary of captured entries, the last DOM scan and recent network packets.

