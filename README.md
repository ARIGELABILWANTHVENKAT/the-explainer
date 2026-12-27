# The Explainer

Understand any PDF or question, step by step.

**Live demo:** https://theexplainer.netlify.app/

The Explainer is a single-page web app for studying difficult material. Open a PDF to get a plain-language breakdown, or type or photograph a question and work through the solution one step at a time.

## Features

**Study a PDF**
- Summary, key takeaways and flashcards for difficult terms
- Step-by-step walkthrough linked to page numbers
- Idea map and multiple-choice quiz
- Chat about the document, or about text you select
- "What to do" checklist of tasks, deadlines and warnings for letters, bills, contracts and forms
- Search inside the PDF
- Page-by-page explanation for scanned PDFs

**Solve a question**
- Type a question or upload a photo of it
- Hints before each step, and feedback on your own attempt
- Graphs for functions of x
- A similar question for practice

**Learning and accessibility**
- Spaced-repetition review of saved and missed cards
- Choice of answer language and explanation level
- Read aloud, larger text and inverted colours
- Download notes and solutions as Markdown

## Tech stack

- HTML, CSS and vanilla JavaScript, with no framework or build step
- [PDF.js](https://mozilla.github.io/pdf.js/) to render PDFs and extract text
- [MathJax](https://www.mathjax.org/) to display equations
- Google Gemini API, called from a Netlify Function

## How it works

```mermaid
flowchart LR
    A[Browser: PDF.js] -->|text or image| B[Netlify Function /api/explain]
    B -->|API key added here| C[Google Gemini]
    C --> B --> A
```

- The API key stays on the server and is never sent to the browser.
- The function rejects requests from other origins, limits request size, and sets a rate limit of 15 requests per minute.
- If a model is unavailable or too slow, the function tries the next one.

## Run locally

You need Node.js, the [Netlify CLI](https://docs.netlify.com/cli/get-started/) and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/ARIGELABILWANTHVENKAT/the-explainer.git
cd the-explainer
npm install -g netlify-cli
cp .env.example .env    # then add your key to .env
netlify dev
```

## Deploy

1. In Netlify, import this repository.
2. Add `GEMINI_API_KEY` under **Project configuration > Environment variables**.
3. Redeploy so the key takes effect.

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Your Gemini API key |
| `GEMINI_MODEL` | No | Model to try first |

## Project structure

```
public/index.html                 App interface and logic
netlify/functions/explain.mjs     Server-side Gemini proxy
netlify.toml                      Netlify configuration
```

## Privacy

The PDF file is opened in your browser. Its extracted text, page images and question photos are sent to Google Gemini when needed for an answer. Summaries, review cards and recent questions are saved in your browser's local storage, and you can erase them from Settings.

## Limitations

- Long documents are shortened before being sent, so some details can be missed.
- AI answers can be wrong. Check important facts, dates and amounts against the source.

## Author

**Arigela Bilwanth Venkat**, B.Tech CSE, SRM University AP · [GitHub](https://github.com/ARIGELABILWANTHVENKAT)

## License

[MIT](LICENSE)
