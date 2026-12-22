# Neon Pill

A small, dependency-light Vite page demonstrating a glowing pill button and its CSS reflection.

## Requirements

- Node.js 20 or newer
- pnpm 9 or newer (the lockfile uses format version 9)

Check your installed versions with `node --version` and `pnpm --version`. If pnpm is not installed, enable Corepack with `corepack enable`, then run `corepack prepare pnpm@latest --activate`.

## Run locally

```sh
pnpm install
pnpm dev
```

Open the local URL printed by Vite. To create a production build, run `pnpm build`; use `pnpm preview` to serve that build locally.

## Customize

The page markup is in `index.html`. The button's appearance and hover effect are in `src/style.css`. Change the `--neon-color` custom property on `.neon-pill` to choose another glow color.
