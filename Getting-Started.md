# Getting Started

The Pages showcase is static HTML/CSS and needs no build step. Learning examples vary by upstream project and may use Python, JavaScript, notebooks, databases, containers, or hosted model APIs.

## Basic tools

- Git and a GitHub account.
- A current Python 3 release for Python examples.
- Node.js for JavaScript and Next.js examples.
- A code editor and terminal.
- JupyterLab or another notebook interface for notebook lessons.

Use each upstream project's own setup instructions and supported version ranges. This bootcamp does not prescribe one global dependency set for all external examples.

## Safe credentials and data

- Keep provider keys in environment variables or a local ignored .env file.
- Never commit API keys, access tokens, wallet secrets, private datasets, or personal information.
- Review data handling and provider costs before running an example.
- Prefer local or mock providers for early experiments when available.

## Preview the showcase locally

From the repository root, run:

    python -m http.server 8000 --directory site

Then open http://localhost:8000 in a browser.

## Canonical setup notes

This page is extracted from [docs/SETUP.md](https://github.com/CodesbyFebin/-AI-BOOTCAMP-2026/blob/main/docs/SETUP.md). See the [main repository](https://github.com/CodesbyFebin/-AI-BOOTCAMP-2026) and [[Home]].
