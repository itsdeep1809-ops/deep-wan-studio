# Contributing to Deep Wan Studio

Thanks for your interest! This is a small, mobile-first, single-file web app
maintained by Deepak Kumar (@itsdeep1809-ops). Contributions of all sizes are
welcome: bug reports, preset ideas, documentation, translations and code.

## Before you start

- Search existing [issues](https://github.com/itsdeep1809-ops/deep-wan-studio/issues)
  first to avoid duplicates.
- For a new feature, open an issue describing the problem it solves before
  writing code.
- **Never commit tokens, API keys or passwords.** The app is designed so each
  user brings their own free Hugging Face token, stored only in their browser.

## Running locally

No build step:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Test on a real phone browser if you can — this project targets iPhone Safari
and other mobile browsers first. Note in your pull request what device/browser
you tested on, and be honest about what you did not test.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep changes focused; the app is intentionally a single `index.html`.
3. Do not claim a backend works unless you actually generated a clip through
   it — this project's README documents backend status honestly, and that
   standard applies to contributions too.
4. Update `CHANGELOG.md` under "Unreleased".
5. Open the pull request and fill in the template.

## Reporting bugs

Use the bug report template. Include your device, browser, the backend you
selected, and the exact error message. Screenshots help. Never include your
Hugging Face token in an issue.
