# Security Policy

## Supported versions

Only the latest release / current `main` branch is supported.

## Reporting a vulnerability

Please do **not** open a public issue for security problems, and never paste
tokens, API keys or passwords into an issue, pull request or screenshot.

Report privately to the maintainer, Deepak Kumar, via GitHub
([@itsdeep1809-ops](https://github.com/itsdeep1809-ops)) or email
itsdeep1809@gmail.com. Include steps to reproduce and the impact you see.
You should receive a response within a few days.

## Design notes

- The app has no server and no API key in code.
- Each user's free Hugging Face token is stored only in their own browser's
  localStorage and is sent only to `*.hf.space` origins.
- Backend video URLs returned by Spaces are escaped/validated before use.
- If you find a way a token could leak to another origin, that is exactly
  the kind of report this policy exists for — thank you.
