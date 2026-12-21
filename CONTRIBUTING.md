# Contributing to ARA 2984 — Home Guardian · Reading at Home

Thank you for helping improve this local-first, trilingual home reading agent.

## Ground rules
- **Local-first:** works from `index.html` with no account, backend, tracking, or required network. Care notes stay in `localStorage` under `ara2984:`, with export/clear controls.
- **i18n parity:** every user-visible string in EN, PT-BR, and ES with the same keys; update all three READMEs together.
- **Accessibility:** semantic HTML, visible focus, contrast, keyboard operation, labelled controls.
- **Small, specific changes:** one concern per commit; name the care situation it helps (light, humidity, dust, handling, storage).

## Develop and test
1. Open `index.html` or serve the folder statically.
2. Try EN, PT, and ES, including persistence and clearing data.
3. Run:

```sh
node tests/run.mjs
```

CI runs the same command. Never commit secrets, personal home details, or generated files.

## Pull requests
Explain the change, why it helps a Home Guardian, your testing, and confirm EN/PT/ES parity plus `node tests/run.mjs` passing.
