# HappyHQ — Legacy AI Workspace

**An earlier chapter of HappyHQ.**

This repository contains HappyHQ’s original AI workspace product. It does not describe or contain the new leadership platform.

HappyHQ is moving in a new direction: executive coaching, team workshops, and AI-powered leadership intelligence for growing companies. Through Sara Hicks’s coaching practice, we’re connecting feedback, assessments, and agreed development insights to help leaders and teams understand where to focus and follow progress over time.

This repository remains public as a reference for the earlier product. Its existing licenses still apply; this notice does not change them or announce a new maintenance or support commitment.

Curious about what’s next? Visit [happyhq.com](https://happyhq.com) or say hello at [hello@happyhq.com](mailto:hello@happyhq.com).

## About the earlier product

The original product was an AI workspace with a teammate that learned workflows and helped carry out everyday tasks. The setup instructions below apply to that product.

## Requirements

- Node.js 20+
- pnpm 10.2.1+

## Getting started

```sh
pnpm install
cp happyhq/.env.example happyhq/.env.local
pnpm dev
```

Set `ANTHROPIC_API_KEY` in `happyhq/.env.local` when you're ready to chat with Q, our agent — the app runs fine without it until then.

## Optional features

A few capabilities are off by default and enabled via env vars (see [`happyhq/.env.example`](./happyhq/.env.example)):

- **User accounts** — sign-in via InstantDB + Google OAuth
- **Billing** — Stripe-backed subscriptions (requires accounts; lives under `ee/`)

## Local data folder

HappyHQ stores its workspace at `~/HappyHQ` by default. On first run the app creates this folder and writes a `.happyhq` marker (`{"schemaVersion":1}`) so it can tell its own data folder apart from any unrelated directory you might point it at.

Override the location by setting `HAPPYHQ_ROOT` in `happyhq/.env.local`:

```sh
HAPPYHQ_ROOT="$HOME/Documents/HappyHQ"
```

If `HAPPYHQ_ROOT` points at a non-empty folder that lacks the marker, the app refuses to mount and prints how to fix it. Note: on macOS the default filesystem is case-insensitive, so `~/happyhq` and `~/HappyHQ` resolve to the same path — if you happen to clone this repo into your home directory, set `HAPPYHQ_ROOT` to a different folder.

## Common commands

- `pnpm dev` — start the dev server
- `pnpm lint` / `pnpm check-types` / `pnpm test` / `pnpm format`

## Licensing

This repo is MIT-licensed. See [`LICENSE`](./LICENSE). Any `ee/` directory (e.g. [`happyhq/ee/`](./happyhq/ee)) is source-available under its own `LICENSE`.

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md).
