# AWS Certified AI Practitioner (AIF-C01) study guide and practice drills

Free revision material for the AIF-C01 exam. It is plain HTML with no build step and no accounts, so anyone can use it.

| Page | What it is |
|---|---|
| `index.html` | Study guide: all five exam domains, an ML and statistics deep dive with a confusion-matrix calculator, service picker, comparison tables, flashcards and a quiz |
| `drills.html` | Practice drills: 7 topic sets of 20 questions (140 total), a mixed random set and a 65-question, 90-minute mock exam. The mock exam is weighted across all 7 topics like the real exam domains, holds all marking until you submit (or time runs out), then shows your score, a breakdown by topic and explanations for every miss |
| `questions.js` | The drill question bank. Add a set or a question here and it appears in `drills.html` |

Each drill has its own shareable link, for example `drills.html#security`, `drills.html#ml-stats` or `drills.html#mock`.

## Hosting

Turn on GitHub Pages (Settings → Pages → Deploy from a branch → this branch, `/ (root)`). The site is then served at `https://<user>.github.io/<repo>/`. To run it locally, open `index.html` in a browser.

## Adding questions

Each question in `questions.js` is `[question, [four options], index of the correct option, explanation]`. Options are shuffled when shown, so the correct option can be in any position.

These are original practice questions written against the public exam guide. They are not real exam questions and are not affiliated with AWS.
