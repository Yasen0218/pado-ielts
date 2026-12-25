# pado EILTS · Web Guide

**Try it online: https://pado-ielts.app.workbuddy.host/?sharecode=QUW3L5YEBI**

![pado EILTS one-minute feature demo](demo.gif)

pado EILTS is a front-end IELTS practice and diagnosis web app. All features run in the hosted version. This guide uses a demo GIF, screenshots, and plain text to show how to get started and how it differs from typical practice sites.

---

## Quick Start

**Requirements**: a recent version of Chrome or Edge with internet access.

**Three steps to begin**:

1. Open the online link above (or download this repository and double-click `open-pado.url` / `launch-pado.html` to be redirected).
2. Sign in with WeChat QR code. No registration, no API key, no secrets to fill in.
3. Open **Question Bank** and pick a Cambridge Part, or click **Diagnostic Test** for an assessment. New accounts are suggested to take the test first, but it is optional.

![Question bank and practice screen](assets/guide/02-bank-exam.png)

> The bank is ordered from Cambridge 21 down to Cambridge 10 with color-coded bands. Inside any Part, the passage is on the left and the questions on the right, matching the real exam layout.

---

## How It Differs from Other IELTS Sites

![Comparison with typical IELTS practice sites](assets/guide/01-compare.png)

| Typical practice sites | pado EILTS |
| --- | --- |
| Bring your own API key before using AI | WeChat sign-in unlocks AI immediately; quota covered by the site owner |
| Questions and answers only, no full passage side by side | Cambridge 10–21 full set + original listening audio + complete passages |
| Grading stops at right/wrong; you guess why | Click a wrong answer to jump to its answer sentence, with per-question AI explanation |
| Records stay in one browser | History and vocabulary sync across devices via your WeChat account |

---

## Features

- **Question bank**: Cambridge 10–21 in reverse order, Chinese topic labels, filter by book / Test / Part
- **Practice**: passage and questions side by side for Reading and Listening, auto-play audio, adjustable font size, automatic grading on submit
- **Full-screen review**: green/red marking, click a wrong question to highlight and scroll to its answer sentence, personal highlights preserved, AI explanation per question
- **AI overall diagnosis**: aggregates all history, groups mistakes by question type, outputs only error causes and concrete fixes
- **Intensive reading / listening**: Chinese topic labels, no timer, double-click word lookup, one-click full Chinese translation
- **Vocabulary notebook**: right-click any word while answering to save it with its original sentence
- **Diagnostic test**: 6-step assessment with an estimated band score and weak areas
- **Account sync**: WeChat sign-in, practice history and vocabulary synced in the cloud

---

## Usage Guide

### 1. Practicing and automatic grading

![Question bank and practice](assets/guide/02-bank-exam.png)

1. Open **Question Bank** or **Overview** and pick a Cambridge book, Test, and Part.
2. Passage on the left, questions on the right. Listening audio plays automatically; use `A` in the top right to adjust font size.
3. Submit for automatic grading: full tests give a band score, single Parts give an accuracy rate.
4. **Right-click any word** to add it to your vocabulary notebook with the original sentence. Highlighting and notes still work as usual.

### 2. Full-screen review: understanding every mistake

![Answer sentence highlighted in the left passage](assets/guide/03-review.png)

Open any finished set from **Practice History** to enter full-screen review:

- Same layout as the practice screen, with right/wrong marked in green/red.
- **Click a wrong question**: the answer sentence in the left passage gets an orange highlight and a `Qn Answer` badge, and the page scrolls to it.
- Your own highlights are **fully preserved** and never overwritten.
- The question-number bar at the bottom lets you jump directly without scrolling.

![Per-question AI explanation panel](assets/guide/04-analysis.png)

Click the question again for the AI panel: the exact source sentence, why you got it wrong, and what to do next time. The panel sits on the right and does not cover the highlighted sentence on the left.

### 3. AI diagnosis of all history

![Overall AI diagnosis across all practice records](assets/guide/05-diagnosis.png)

**pado Diagnosis** on the Practice History page aggregates **all** your records:

- Cumulative accuracy and mistake counts by question type, sorted to surface the biggest loss area.
- Each cause comes with its own "Cause" and "Fix" — not a repeated generic line.
- No book titles, test numbers, or question IDs; only what helps you improve.

AI quota is covered by the site owner: first 30 calls use the standard model, then automatically switch to a free model, with a daily cap of 100 calls.

### 4. Intensive reading / listening and right-click vocabulary

![Intensive reading and vocabulary notebook](assets/guide/06-intensive.png)

Go to **More → Intensive Reading / Listening**:

- Each passage has a Chinese topic summary (e.g. "Tasmanian Tiger", "Musical Talent") — pick what interests you.
- No timer, for distraction-free reading. **Double-click a word** for AI definition; toggle **full Chinese translation** with one click.
- **Right-click a word** during practice or intensive reading to save it to your vocabulary notebook with the source sentence.

### 5. WeChat sign-in and cross-device sync

![WeChat sign-in and cloud sync](assets/guide/07-sync.png)

- WeChat QR sign-in does two things: unlocks keyless AI, and syncs practice history and vocabulary to the cloud.
- Open the same hosted link on your computer and phone with the same WeChat account — your records follow you, independent of browser-local storage.

---

## FAQ

**Do I need to configure my own API key?**
No. Sign in with WeChat and use AI directly; the quota is covered by the site owner.

**Why can't I just double-click `index.html` after downloading this repository?**
The cloud sign-in API validates the Origin on the server side, so GitHub Pages, `127.0.0.1`, and `file://` are all rejected. The repository also contains no source code or question bank. It only provides the introduction, launchers, guides, and feedback entry point; all features live in the hosted app.

**Will I lose my records if I change devices or clear my cache?**
No. With WeChat sign-in, history and vocabulary sync to the cloud. Settings also supports exporting and importing a full JSON backup.

**What happens when the daily AI quota runs out?**
The first 30 calls use the standard model, then it automatically switches to a free model, with a total daily cap of 100 calls that resets the next day.

**Where do I report a question error or request a feature?**
Open an [Issue](https://github.com/Yasen0218/pado-ielts/issues) in this repository.

---

## License & Feedback

See [LICENSE](LICENSE) for rights and licensing. Cambridge IELTS exam materials remain the copyright of their respective rights holders. If you are a rights holder and want material removed, contact us via Issue and it will be handled immediately.
