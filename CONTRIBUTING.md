# Contributing to Adaptive RAG Frontend

Thanks for your interest in contributing! This guide covers the workflow, coding conventions, and how to get a change merged cleanly.

## Code of Conduct

Be respectful, constructive, and patient. Assume good intent. Critique ideas, not people.

## Ways to Contribute

- Report bugs or unexpected behavior by opening an issue.
- Propose new features or UX improvements.
- Improve documentation, examples, or typing accuracy.
- Submit pull requests for fixes, refactors, or new capabilities.

## Development Setup

1. Fork the repo and clone your fork:

   ```bash
   git clone https://github.com/<you>/adaptive-rag-frontend.git
   cd adaptive-rag-frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create your env file:

   ```bash
   cp .env.example .env.local
   ```

4. Start the dev server:

   ```bash
   npm run dev
   ```

You'll also need the [RAG backend](https://github.com/Ujk768/rag-pipeline-backend) running locally on port 8000 for most features to work end-to-end.

## Branching & Commits

- Branch off `main`. Use descriptive names: `fix/upload-race-condition`, `feat/kmeans-visualizer`.
- Keep commits focused. Write imperative, present-tense subjects: `add MMR score histogram`, not `added histograms`.
- Prefix commits when helpful: `fix:`, `feat:`, `docs:`, `refactor:`, `chore:`.

## Coding Conventions

- **TypeScript strict mode.** Don't introduce `any` without a comment explaining why.
- **Path alias:** import from `@/...` (configured in `tsconfig.json`).
- **Components:** functional, hooks only. Keep state local unless it clearly belongs in the parent.
- **Styling:** Tailwind utility classes. Use the custom palette tokens (`moss`, `clay`, `cream`, `charcoal`) rather than hex values where possible.
- **API layer:** all backend calls go through `src/lib/api.ts`. Don't `fetch` directly from components — add a typed helper instead.
- **DTOs:** mirror backend schemas exactly. If the backend changes a field, update `api.ts` first.

## Linting

Before submitting a PR:

```bash
npm run lint
npm run build
```

Both must pass. Fix warnings you introduce.

## Pull Request Checklist

- [ ] Code builds (`npm run build`).
- [ ] Lint is clean (`npm run lint`).
- [ ] New behavior is documented in `README.md` (or component-level comments).
- [ ] No committed secrets or `.env` files.
- [ ] Screenshots included for visible UI changes.
- [ ] PR description explains *why*, not just *what*.

## Opening an Issue

Include:

- What you expected vs. what happened.
- Steps to reproduce (minimal if possible).
- Browser, OS, Node version.
- Relevant console errors or network responses.

## Questions

Open a discussion or issue — happy to chat through the architecture before you sink time into a big change.
