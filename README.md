<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/hero-dark.svg">
  <img src="public/images/hero-light.svg" width="100%" alt="Swash. Voice agents that finish the job.">
</picture>
</p>

<p align="center">
<a href="https://github.com/semisurf/swash/commits/main"><img src="https://img.shields.io/github/last-commit/semisurf/swash?style=flat-square&labelColor=17140a&color=b38a00" alt="Last commit"></a>
<a href="https://nextjs.org"><img src="https://img.shields.io/badge/Next.js-16-b38a00?style=flat-square&labelColor=17140a" alt="Built with Next.js 16"></a>
</p>

**Swash** is open-source infrastructure for self-managing voice AI agents capable of autonomous task execution, outcome verification and failure recovery.

> [!NOTE]
> Just getting started. This repository currently holds the web app scaffold. The sections below describe what is being built, not finished features.

## Quick start

Requires Node.js 20.9 or later.

```bash
git clone https://github.com/semisurf/swash.git
cd swash
npm install
npm run dev
```

Then open http://localhost:3000.

## What we're building

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/voice-dark.svg">
  <img src="public/images/voice-light.svg" width="410" alt="Voice agents: Open infrastructure for AI agents that hold a real spoken conversation.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/tasks-dark.svg">
  <img src="public/images/tasks-light.svg" width="410" alt="Finish real tasks: Agents carry a task through from the request to the result, on their own.">
</picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/verify-dark.svg">
  <img src="public/images/verify-light.svg" width="410" alt="Check the outcome: A task counts as done once the result has been verified, not once the agent says so.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/recover-dark.svg">
  <img src="public/images/recover-light.svg" width="410" alt="Recover from failure: When a step breaks, the agent notices, tries another way and carries on.">
</picture>
</p>

## How it will work

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/flow-dark.svg">
  <img src="public/images/flow-light.svg" width="100%" alt="Planned flow: listen to the caller, act on the task, verify the outcome, then done and reported. If verification fails, recover and act again.">
</picture>
</p>

## Development

| Command         | Description              |
| --------------- | ------------------------ |
| `npm run dev`   | Start the dev server     |
| `npm run build` | Build for production     |
| `npm start`     | Run the production build |
| `npm run lint`  | Run ESLint               |

Built with Next.js, React, TypeScript and Tailwind CSS. The app lives in `app/`.

---

More from semisurf: [Coral](https://github.com/semisurf/coral) · [Atlantis](https://github.com/semisurf/atlantis) · [Sonar](https://github.com/semisurf/sonar)
