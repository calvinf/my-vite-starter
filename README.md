# My Vite Starter

A minimal, modern React + Vite starter template using Bun, TypeScript, Tailwind CSS, mise, and hk. Ideal for rapid prototyping and modern web development.

## Features

- ⚡️ Fast development with [Vite](https://vite.dev/) and [SWC](https://swc.rs/)
- ⚛️ [React 19](https://react.dev/) with [TypeScript](https://www.typescriptlang.org/)
- 🎨 [Tailwind CSS 4](https://tailwindcss.com/) for utility-first styling
- 🧹 [Bun](https://bun.sh/) `fmt`, `lint`, and `check` for formatting, linting, and type checking
- 🧪 [Bun](https://bun.sh/) for package management and testing

## Quick Start

```bash
# Install pinned Bun and hk via mise
mise install

# Install dependencies
bun install

# Start the development server
bun dev

# Run tests
bun test
```

## Main Component

- See [`src/App.tsx`](src/App.tsx) for the main application component and [`src/main.tsx`](src/main.tsx) for the entry point.

## Example Test

- See [`src/App.test.tsx`](src/App.test.tsx) for an example test using Testing Library and Bun's test runner.

## Scripts

- `bun dev` – Start the development server
- `bun run build` – Type-check with `bun check -b`, then build for production
- `bun test` – Run tests
- `bun lint` – Lint the codebase (`--allow-unsupported` keeps the existing `react/react-compiler` rule from failing the run)
- `bun fmt` – Format the codebase
- `bun check -b` – Type-check the project references
- `mise run check` – Format, lint, and type-check via [hk](https://hk.jdx.dev/)
- `mise run fix` – Auto-fix format and lint via hk

## Tooling

- **Tool versions:** [mise](https://mise.jdx.dev/) pins Bun 1.5.0 and hk 2.18.0 in `mise.toml`
- **Git hooks:** [hk](https://hk.jdx.dev/) runs `bun fmt`, `bun lint`, and `bun check` on commit/push (replaces husky + lint-staged). The `sync-hk-version` step rewrites `hk.pkl` from the `hk` pin in `mise.toml` and stages that file on commit
- **Dependency updates:** Renovate treats the `hk.pkl` package URLs and `min_hk_version` as the same `hk` release as `mise.toml`, so bot bumps update both files
- **Linting:** Uses `bun lint` with the existing [Oxlint](https://oxc.rs/docs/guide/usage/linter) config (`.oxlintrc.json`): correctness defaults with TypeScript, React, Unicorn, and Oxc plugins. `react/react-compiler` stays in the config; Bun 1.5.0 does not run that rule, so lint uses `--allow-unsupported`
- **Formatting:** Uses `bun fmt` with the existing [Oxfmt](https://oxc.rs/docs/guide/usage/formatter) config (`.oxfmtrc.json`)
- **Type checking:** Uses `bun check` in place of `tsc`
- **Testing:** Uses Bun's test runner with Testing Library and jest-dom matchers
- **Styling:** Tailwind CSS is imported globally via `src/index.css`
