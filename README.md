# 🧠 BrainHandler67

**BrainPath** — a browser-based practice tool for dyscalculia and dysgraphia.

**Live:** [rdsciv.github.io/BrainHandler67](https://rdsciv.github.io/BrainHandler67/)

## What it does

BrainPath generates randomized exercises across three modes:

| Mode | Exercises | Examples |
|------|-----------|----------|
| **Number Sense** | Comparison, estimation, sequences, place value | "Which is larger?", dot cloud counting, fill-in-the-missing-number |
| **Math Ops** | Addition, subtraction, multiplication | Arithmetic with multiple-choice answers |
| **Letters & Words** | Mirror letter ID, letter matching, word ordering, spelling | b vs d discrimination, sentence reconstruction, common misspelling detection |

Each session is 10 questions. Three difficulty levels (Easy / Medium / Hard) scale the number ranges, operation complexity, and word difficulty. Results are shown at the end with per-question breakdown.

## Stack

Single `index.html` file. No build step, no dependencies to install.

- React 18 (CDN)
- Babel Standalone (in-browser JSX transpilation)
- Google Fonts: Literata, DM Mono
- Hosted via GitHub Pages

## Run locally

```bash
git clone https://github.com/rdsciv/BrainHandler67.git
cd BrainHandler67
open index.html
# or: python3 -m http.server 8000
```

## Design notes

- Warm color palette (`#FFF8F0` background) designed to reduce visual fatigue
- Large touch targets (48px+ tap areas) for accessibility on mobile/tablet
- Immediate feedback on each answer with correct answer shown on miss
- Dot cloud estimation uses randomized positions and colors to prevent pattern memorization
- Word ordering uses drag-to-build sentence construction (tap-based)
- Mirror letter exercises target the most commonly confused pairs (b/d, p/q, m/w, n/u, 6/9, saw/was)

## License

No license specified.
