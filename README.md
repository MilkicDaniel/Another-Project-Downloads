# Another Project — Downloads

Another Project is a project-based code editor for Java and Apex, with a built-in AI assistant,
live preview and Salesforce tools.

This repository holds the **downloads only**. Get the latest build from the
[**Releases**](https://github.com/MilkicDaniel/Another-Project-Downloads/releases/latest) page.

## Download

**Windows 10/11 (x64):** download `Another-Project-Setup-2026.12.17-r1.exe` and run it. It needs the WebView2
Runtime and .NET Framework 4.8 (normally already present). The installer is not code-signed, so Windows may show
"Windows protected your PC" — choose **More info → Run anyway**.

**macOS (Apple Silicon):** download `Another-Project-macOS-2026.12.17-r1.zip`, unzip it, and move
**Another Project.app** to Applications. It is signed ad-hoc, so the first time macOS blocks it: open it once, then
go to **System Settings → Privacy & Security → Open Anyway** (or run
`xattr -dr com.apple.quarantine "/Applications/Another Project.app"`).

Checksums for each release are in its `Another-Project-SHA256SUMS-<version>.txt`. The Windows and macOS builds are in testing.

## Screenshots

### Start a project
![New Project](screenshots/01-new-project.png)

### Edit with live preview
![A web page in a Preview tab beside its HTML and CSS files](screenshots/02-live-preview.png)

### AI assistant that plans before it edits
![AI assistant plan](screenshots/03-ai-assistant.png)

### The ticket board
![Ticket board](screenshots/06-ticket-board.png)

### Tickets the assistant proposes and works through
![Tasks board](screenshots/04-tasks-board.png)

### Review every change, step by step
![Walk Through](screenshots/05-walk-through.png)

### Chat and ticket history
![Chat history](screenshots/07-chat-history.png)

## Features

**Projects**
- Java, Maven, Salesforce DX, web page, web app and Vite starters, plus an empty project the assistant sets up for any language
- Save any project as a reusable template, export and import templates
- Project Brief and Open/Close steps, kept with the app

**Editor**
- Syntax highlighting and code intelligence for Java and Apex — completions, go to definition, find usages, rename, parameter hints
- Minimap, code folding, multi-tab editing, inline color swatches, a command palette and find/replace
- Markdown preview, tables, and paste-aware language detection

**AI assistant**
- Works with Claude Code, Codex or your own API key
- A chat per file or project, with a tasks board of tickets the assistant works through
- Teams: several agents share one ticket as a lead and helpers
- Plans, review comments, a guided Walk Through of changes, and "Why Is This Here?" to trace who wrote a line
- Checks a reply's changes for new errors, and continues on its own after a usage-limit pause

**Live preview**
- Preview web pages and Salesforce pages in a tab, with dark mode and element picking
- Record a preview, compare versions, and reload only when the page actually changes

**Salesforce**
- Org tabs, deploy and retrieve, SOQL, Apex tests, debug logs and the Apex replay debugger

**Build, run and version control**
- Run configurations, an integrated terminal, a git panel, a debugger and a JavaScript test runner

**Plugins**
- Sandboxed plugins add commands, panels, settings and AI tools — review their code before they run

**Updates**
- Checks once a day for a newer release; nothing about you is sent
