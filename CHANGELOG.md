# Changelog

## 2.2.2 (2026-12-08)

- The skill moved into `skills/mshmsh-study/`, where the Claude app looks for a plugin's skills. Before, the app installed the plugin but found no skill in it, so it couldn't be used there. Nothing in the skill changed.

## 2.2.1 (2026-12-02)

- The repo is also a Claude plugin (`.claude-plugin/plugin.json`), listed in the marketplace `mshmsh03/mshmsh-skills`. Added there in the Claude app with Sync automatically on, the skill updates itself on every change to main, with no zip to upload. The zip stays for anyone who prefers it. The plugin file sets no version on purpose: each commit is then a new version, so every change to main reaches people.

## 2.2.0 (2026-12-02)

The skill now runs in Claude Code on your own computer, not only in the Claude app.

- A new "Where you're running" section in SKILL.md. For Claude Code it says how to read slides when `pdftoppm`, `markitdown` or LibreOffice are missing (PyMuPDF, python-pptx, PowerPoint itself on Windows), to use `python` where `python3` isn't a command, what the browser check needs, and which Artifact tool actions take the place of the Claude app's publishing tools. Every command in it was run on Windows 11 first.
- Where a page can't be published at all, the student gets `index.html`, which runs opened from disk.
- First test cases for the skill itself, in `evals/`, and the results of their first run in the README.
- From that run: an unreadable slide is listed under `skip` as well as flagged; the right answer is spread over the option positions, because the blind file keeps the written order; an agent that answers its own blind file says so; practice built beside a graded assignment keeps off the assignment's numbers; and the chat-only walkthrough says what to use where there is no quiz widget.
- The description names more of the words students use ("help me study this", "quiz me on this lecture", "I have an exam tomorrow").
- `tests/flow_test.py` uses the computer's own Chrome when Playwright's Chromium isn't downloaded, as `check_lab.py` already did, so the tests run on a PC that only has Chrome.

## 2.1.1 (2026-11-20)

- When the skill's files are missing, Claude asks the student to install it again instead of downloading the engine from GitHub while it works. The skill never fetches code it then runs.

## 2.1.0 (2026-11-20)

SKILL.md is two thirds smaller (55 KB down to 19 KB), so the skill uses far fewer tokens each time it runs.

- The engine, its stylesheet and the checker moved out of SKILL.md into `assets/engine.js`, `assets/engine.css` and `scripts/check_lab.py`. Claude copies them into each lab without reading them. Their code is unchanged.
- The Claude app zip now includes `assets/` and `scripts/`. Upload the new zip in place of the old one. The old one keeps working until you do.

## 2.0.0 (2026-11-20)

Rewritten after studying the best study and quiz skills, then renamed from study-xoshaka to mshmsh-study.

- Every question and flashcard shows its slide. A slide Claude can't read gets a flag on the page.
- New practice: written answers with key points and a model answer, with an optional Check with Claude, and problem generators for calculation topics.
- New tabs: Mistakes, Sheet, spaced-repetition Flashcards, and a Final weighted toward weak topics.
- Reads PowerPoint speaker notes, photos and YouTube transcripts, and copies the lecturer's style from past papers.
- The engine, its stylesheet and a checker live inside SKILL.md, so every lab runs the same tested code.
- Before publishing: `check_lab.py`, then a blind answer-key check by a fresh agent.
- Tests in `tests/`, run by GitHub on every push.

## 1.0.0

study-xoshaka: a lecture turned into an interactive study page with diagrams, mini-games, quizzes, flashcards and a final challenge. Shared with a friend as a zip on 2026-11-11.
