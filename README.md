# mshmsh-study

[![skills.sh](https://skills.sh/b/mshmsh03/mshmsh-study)](https://skills.sh/mshmsh03/mshmsh-study) [![Check](https://github.com/mshmsh03/mshmsh-study/actions/workflows/check.yml/badge.svg)](https://github.com/mshmsh03/mshmsh-study/actions/workflows/check.yml)

A Claude skill that turns lectures, slides and notes into one interactive study page, a "lab", for the night before a quiz or exam. Every question and flashcard shows the slide it came from, so you can check anything against the lecture.

A lab has:

- **A tab per topic.** A visual that fits the content (a matrix, a diagram, a timeline, a step-by-step trace), the traps that are easy to mix up, and practice that fits your exam: a quiz, written answers with key points and a model answer, and calculation problems with new numbers every time.
- **Flashcards.** A card you know comes back after 1, 3, 7 and then 14 days.
- **Mistakes.** Every question you miss comes back until you get it right twice in a row.
- **Sheet.** Every card and trap on one page, for the last 15 minutes.
- **Final.** 20 questions from all topics, weighted toward your weak ones, with a timer.

It reads PDFs, PowerPoint files with their speaker notes, photos of slides or notes, and YouTube transcripts. It asks how your exam works, and it copies your lecturer's style when you share past papers. Kurdish and Arabic text runs right to left.

## Install

**Claude app, updating itself:** go to Customize > Plugins > Add > Add marketplace, enter `mshmsh03/mshmsh-skills`, turn on Sync automatically, and install mshmsh-study from it. Every new version arrives by itself. It shows up as `mshmsh-study:mshmsh-study`.

**Claude app, by hand:** download [mshmsh-study.zip](https://github.com/mshmsh03/mshmsh-study/releases/download/latest/mshmsh-study.zip) and upload it in your skill settings. To update, upload the new zip in place of the old one. Use one way or the other, not both, so the skill doesn't load twice.

**Claude Code, as a plugin:**

```bash
claude plugin marketplace add mshmsh03/mshmsh-skills
claude plugin install mshmsh-study@mshmsh-skills
```

Then turn on updates for it once: type `/plugin`, open the Marketplaces tab, pick mshmsh-skills and turn auto-update on. It is off by default for marketplaces outside Anthropic's. Without it, `claude plugin update mshmsh-study@mshmsh-skills` gets the newest version.

**Claude Code, as a plain skill:**

```bash
npx skills add mshmsh03/mshmsh-study
```

Then type `/mshmsh-study`, or ask Claude to turn a lecture into a study page. To update, run the install command again.

**Renamed:** this skill was called `study-xoshaka` until 2026-11-20. If you have the old one, remove it after installing this one so the two don't both load. In the Claude app, delete study-xoshaka. In Claude Code, run `npx skills remove study-xoshaka -g`.

## How it works

1. **Read everything** and index the slides. A slide it can't read gets a flag on the page, never a guess.
2. **Outline 5 to 8 topics** in the lecture's order: definitions, counts, names and dates, formulas, traps, and what the lecturer stressed.
3. **Pick a visual** for each topic from the shape of its content.
4. **Write the practice.** Questions have one defensible answer and real distractors, each flashcard holds one fact, and problem generators use the lecture's method and rounding.
5. **Build one HTML page.** Claude copies the engine, its stylesheet and the checker from the skill folder into the lab, so every lab runs the same tested code.
6. **Check it.** `check_lab.py` checks the data, slide coverage, answer keys and generators, then clicks through the page at phone and desktop width looking for errors and overlapping labels. A fresh agent then answers the quiz blind from the lecture, and every disagreement with the key gets fixed.
7. **Publish** it as a page you can open on your phone.

## What you need

Claude has all of this in its own workspace in the Claude app. To build labs in Claude Code on your own computer you need Python 3 and Node.js, plus Playwright for Python for the browser check (`python -m pip install playwright`). It uses the Chrome you already have when Playwright's own Chromium isn't downloaded.

Reading slides uses `pdftoppm`, LibreOffice and `markitdown` when they're installed. When they aren't, the skill falls back to PyMuPDF, python-pptx and, on Windows, PowerPoint itself. SKILL.md's "Where you're running" section has the commands, and says which tools publish the page in Claude Code.

## What is in this folder

| Path | What it is |
| --- | --- |
| `skills/mshmsh-study/SKILL.md` | The workflow |
| `skills/mshmsh-study/assets/engine.js` | The lab engine: quiz, written answers, practice problems, games, flashcards, mistakes, sheet and final |
| `skills/mshmsh-study/assets/engine.css` | The engine's stylesheet, which each lab restyles to match its look |
| `skills/mshmsh-study/scripts/check_lab.py` | The checker every lab passes before it's published |
| `tests/run.py` | Runs all the tests |
| `tests/sample/lab.html` | A sample lab (Operating Systems, CPU scheduling) written the way the skill says |
| `tests/flow_test.py` | Clicks through every part of a built lab |
| `tests/bad/` | A page full of planted mistakes the checker has to catch |
| `evals/` | Test cases for the skill itself, in the format `claude plugin eval` reads |
| `CHANGELOG.md` | What changed in each version |
| `.github/` | The tests GitHub runs on every push, and the job that builds the release zip |

## Tested

`python3 tests/run.py` copies the engine with the skill's own command, builds the sample lab, then checks that:

- `check_lab.py` passes it, browser check included
- 31 feature checks pass: quiz scoring, mistakes clearing after two right answers, keys 1 to 6 and Enter, practice problems with two tries, written answers with and without Check with Claude, steps, the game, reveal cards, flashcards with spaced repetition, the final and the sheet
- `check_lab.py` catches all 18 mistakes planted in `tests/bad`

GitHub runs the tests on every push.

**The skill itself** has three cases in `evals/`: a lab built from a 12-slide lecture where one slide is a picture with no text and the lecture disagrees with the textbook twice; a graded assignment whose answers must not be given; and a quick walkthrough in chat with no page. Run them from this folder with Claude Code: `claude plugin eval . --allow-tools Write,Edit,Bash --scaffold`. On Windows the runner refuses cases that get a shell, because it has no sandbox there: run those on Linux or macOS.

In the first run (2.2.0, one run per case on Sonnet, SKILL.md followed directly in Claude Code on Windows, each answer read by hand against the written checks) the lab case passed 7 of 7 checks and the chat case 5 of 5. The assignment case was stopped before the page was built and passed its 4 checks up to there. That run shows the cases work and that the skill runs in Claude Code on Windows. It was not compared with Claude working without the skill.

## Ideas from

- [Microsoft study-flashcards](https://github.com/microsoft/cat-agent-skills): a slide reference on every item, and following the source when it disagrees with common knowledge
- [Anthropic law-student flashcards](https://github.com/anthropics/claude-for-legal): one fact per card, and fewer cards rather than wrong ones
- [mattpocock/teach](https://github.com/mattpocock/skills): options of equal length, and learning by recalling and spacing out review
- [roundtable02/tutor](https://github.com/roundtable02/tutor-skills): no hints hidden in the options
- [examprep-ai](https://github.com/sickn33/agentic-awesome-skills): calculation and written practice, and past papers
- [Learn Anything](https://github.com/makeit-run/learn-anything): a fixed, tested engine where Claude only writes the content

## Licence

MIT. See [LICENSE](LICENSE).
