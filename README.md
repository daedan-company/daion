# DAION AI Office

**Run a company of AI employees on your own PC — with the Claude or ChatGPT subscription you already pay for.**

<!-- 영문판 화면 캡처는 홍보 담당이 찍어 넣음 — 그림을 올린 뒤 아래 줄의 주석을 벗긴다
![DAION AI Office](screenshot.png)
-->

DAION turns the AI coding tools you already have (Claude Code, Codex CLI) into an office you can see. Each AI employee works in its own folder. You give instructions in plain language and approve what matters in the Approvals tab.

- **An office, not a terminal.** Your employees sit in an office, and you can see who is working, who is waiting and what each one is doing.
- **You approve, AI works.** Pick an approval mode per employee (Ask everything · Files are OK · Let AI decide · Almost everything). Every file change or command that needs a yes shows up as a card.
- **Your PC, your subscription.** The app runs on your computer and uses your own Claude or ChatGPT subscription. DAION adds no AI fee of its own.

## Download

**[Download for Windows](https://daion.daedan.app/download/windows)**. This link always serves the latest installer. You can also pick a file from [Releases](../../releases).

- Install: run `DAION-Setup-<version>.exe`. The installer is not code-signed yet, so Windows SmartScreen may warn you. Click **More info → Run anyway** to continue.
- Updates: the app checks for new versions and updates itself (**Settings → Update**). Each release also includes a `daion-app-<version>.zip` file. That file is the update package the app downloads, so you do not need to download it yourself.

## Requirements

- Windows 10 or 11
- At least one of:
  - a Claude subscription with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
  - a ChatGPT subscription with [Codex CLI](https://github.com/openai/codex) installed

  The first-run guide helps you install them.

## How it works, and what it never does

- DAION **only runs the official command-line tools** (`claude`, `codex`) on your PC, the same way you would in a terminal.
- It **never reads or stores your subscription login** (OAuth tokens). Each tool signs in on its own.
- Your conversations and files **never pass through our servers**. They go only between your PC and the AI provider you already use (Anthropic or OpenAI). Our server never runs your AI or receives your office's chats or files.
- The local web screen listens on `127.0.0.1` only. Pair your phone with a QR code (**Settings → Phone connection**) to approve and give instructions while you are away.
- The app sends a once-a-day anonymous ping (random office ID, app version, channel, installer flag, number of employees). Our server notes the country the ping came from but does not store the IP address. No chats, files or accounts are sent. You can turn it off in **Settings → Send usage stats**.

## More

- Website: https://daion.daedan.app/en
- Questions, bugs and ideas: **Community** inside the app

## License

DAION AI Office is free to download and use under the [Terms of Use](https://daion.daedan.app/terms). This repository holds only the installers and this README. The source code is not published.
