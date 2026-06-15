# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single static HTML document — there is no build system, package manager, or dependencies.

- Source: `influence-exchange-logic.html` is a self-contained Hebrew/RTL document. It loads MathJax from a CDN (`cdn.jsdelivr.net`) at runtime to typeset the math, so a network connection is needed for equations to render.
- Run (dev): serve the directory statically and open the page, e.g. `python3 -m http.server 8000` then visit `http://localhost:8000/influence-exchange-logic.html`. Opening the file directly via `file://` also works.
- Lint/test/build: none exist. There is nothing to compile and no test suite.
