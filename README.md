# ESE EE Prelims PYQ Simulator

A browser-based practice simulator for UPSC Engineering Services Examination (ESE) Electrical Engineering Prelims questions. It runs as a static site; no build step or package installation is required.

## Features

- Practice mode with answer checking and explanations when available
- Exam mode with a three-hour timer and OMR-style submission summary
- Year, subject, and response-status filters
- Sequential or randomized question sets
- Question palette, review flags, and keyboard shortcuts
- Import question banks and answer keys from JSON
- Export OMR responses as JSON
- Saves imported questions and attempt progress in browser storage

The master bank in [`data/ese_master_pyq.json`](data/ese_master_pyq.json) contains 1,200 questions from 2019–2026. On startup, the app loads this bank unless a question bank has already been saved in the browser.

## Run locally

Serve the project directory over HTTP (the app uses `fetch()` to load the question bank; opening `index.html` directly as a file will not work reliably).

From the project directory, run:

```powershell
py -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Deploy with GitHub Pages

1. In the repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)` folder, then save.

The site is static and can also be hosted by any web server that serves the project files. Tailwind CSS, KaTeX, and Inter are loaded from external CDNs.

## Importing data

Use **Import Questions** to replace the current bank or append/merge questions by UID. A question record can use this shape:

```json
[
  {
    "uid": "2026_001",
    "year": 2026,
    "number": 1,
    "paper": "Paper II",
    "subject": "Control Systems",
    "question": "Question text",
    "image": null,
    "options": {
      "A": "Option A",
      "B": "Option B",
      "C": "Option C",
      "D": "Option D"
    },
    "correct_option": "A",
    "explanation": "Optional explanation"
  }
]
```

Use **Import Key** to load answer keys separately. Keys can be mapped by UID (for example, `{"2026_001":"A"}`) or by question number for a selected year (for example, `{"1":"A"}`).

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `A`–`D` or `1`–`4` | Select an answer |
| `←` / `→` | Previous / next question |
| `M` | Mark or unmark the current question |
