# Contributing to Climora

Thank you for considering a contribution to Climora! 🎉

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)

---

## Code of Conduct

Please be respectful and constructive. Harassment of any kind will not be tolerated.

---

## How to Contribute

1. **Fork** the repository.
2. **Create a branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bug-description
   ```
3. **Make your changes** in `weather.html`.
4. **Test** your changes in at least one modern browser (Chrome or Firefox recommended).
5. **Commit** with a clear, descriptive message:
   ```bash
   git commit -m "feat: add precipitation probability to hourly chart"
   git commit -m "fix: compass needle not rotating on iOS Safari"
   ```
6. **Push** your branch and **open a Pull Request**.

---

## Development Setup

No build tools are needed. Simply open `weather.html` in a browser.

For the best development experience (especially for the GPS feature), serve the file over HTTP:

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

**API Key**: Create your own free key at [openweathermap.org](https://openweathermap.org/api) and replace `API_KEY` in `weather.html`. Do **not** commit real API keys.

---

## Pull Request Process

1. Ensure the app works without any console errors in Chrome and Firefox.
2. Describe your changes clearly in the PR description.
3. Reference any related issues using `Closes #123` or `Fixes #456`.
4. Screenshots or screen recordings are very welcome for UI changes.
5. A maintainer will review and merge your PR.

---

## Style Guidelines

Since the entire project lives in one HTML file, follow these conventions:

### CSS
- Add new CSS variables to the `:root` block at the top.
- Use existing CSS custom properties (`var(--accent)`, `var(--surface)`, etc.) rather than hard-coded colours.
- Keep CSS sections separated by the existing `/* ====== SECTION ====== */` banner comments.

### JavaScript
- Use `async/await` over `.then()` chains.
- Use `const` and `let`; avoid `var`.
- Add a `// === Section Header ===` comment for any new logical block.
- Format strings with template literals.

### General
- Keep the file self-contained — no external JS libraries unless absolutely necessary.
- Optimise for performance: avoid unnecessary DOM reflows.

---

## Reporting Bugs

Open a [GitHub Issue](../../issues/new) with:
- A clear title describing the problem.
- Steps to reproduce.
- Expected vs. actual behaviour.
- Browser & OS version.
- Console errors (if any).

---

## Suggesting Features

Open a [GitHub Issue](../../issues/new) with the `enhancement` label and describe:
- What you'd like to see.
- Why it would be useful.
- Any implementation ideas you have.

---

Thank you for helping make Climora better! 🌤
