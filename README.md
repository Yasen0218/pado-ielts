# pado EILTS · IELTS Practice & Diagnosis

**Try it online: https://pado-ielts.app.workbuddy.host/?sharecode=QUW3L5YEBI**

![pado EILTS feature demo](demo.gif)

**One-minute feature video: [Watch / Download](https://github.com/Yasen0218/pado-ielts/releases/tag/v1.0)**

**Quick Start Guide: [QUICKSTART.md](QUICKSTART.md)** (5 steps, text + screenshots)

**Full Web Guide: [WEB_GUIDE.md](WEB_GUIDE.md)** (complete feature walkthrough)

## Downloads

- **Download all repository materials (ZIP)**: https://github.com/Yasen0218/pado-ielts/archive/refs/heads/main.zip
- **Download the one-minute intro video (MP4)**: https://github.com/Yasen0218/pado-ielts/releases/download/v1.0/pado-intro.mp4

This repository is for project introduction and feedback only. **No source code and no downloadable application are published here.**
All features are available in the hosted web app linked above: Cambridge IELTS 10–21 Reading and Listening question bank, practice by Part, diagnostic tests, practice history, full-screen mistake review, vocabulary notebook, intensive reading/listening, and AI score reports.

## One-Click Launch

After downloading this repository, double-click a launcher to open the hosted web app directly — no local server is started:

- **Windows**: double-click `open-pado.url` to open the hosted app in your default browser.
- **macOS / Linux / any browser**: double-click `launch-pado.html` to be redirected to the hosted app.

Both launchers contain only the hosted URL. They include no source code, question bank, or local runtime scripts.

## How to Start

1. Open the online link above, or double-click one of the launchers.
2. Sign in with WeChat QR code. No registration, no API key, no setup.
3. Start practicing. New accounts are suggested to take a diagnostic test first, but it is optional.

## Why There Is No Source Code Here

The hosted app is already open to anyone. A GitHub copy cannot reuse the hosted sign-in session: the cloud API validates the Origin on the server side, so GitHub Pages, `127.0.0.1`, and `file://` are all rejected.
Publishing the source here would only leave people stuck at sign-in after downloading it.

This repository keeps only the introduction, launchers, guides, and feedback entry point, so nobody mistakes it for a self-contained local product.

## Feature Overview

- **Overview**: Reading Part 1–3 / Listening Part 1–4, browse the bank or practice randomly
- **Question bank**: filter by Part, with Chinese topic labels
- **Diagnostic test**: 6-step assessment with an estimated band score and weak areas
- **Practice history**: Reading / Listening stat cards, Part and question-type accuracy, AI overall diagnosis
- **Intensive reading / listening**: Chinese topic labels, full translation toggle, double-click word lookup, right-click to save vocabulary
- **Listening**: auto-plays audio on entry, full-screen review, green/red marking; clicking a wrong answer highlights and scrolls to the answer sentence in the left passage, keeping your own highlights, with AI explanation per question
- **AI diagnosis**: aggregates all history, groups mistakes by question type, and outputs only error causes and concrete fixes
- **Account**: WeChat sign-in, practice history and vocabulary synced across devices, AI quota covered by the site owner

## AI Quota

AI explanations and cloud audio storage are covered by the site owner. Per user per day: the first 30 calls use the standard model, then automatically switch to a free model, with a daily cap of 100 calls.

## Feedback

Report bugs, suggestions, or question errors by opening an [Issue](https://github.com/Yasen0218/pado-ielts/issues) in this repository.

## License & Copyright

See [LICENSE](LICENSE) for rights and licensing. Cambridge IELTS exam materials remain the copyright of their respective rights holders. If you are a rights holder and want material removed, contact us via Issue and it will be handled immediately.
