# Sample

An Nx workspace with a React and TypeScript app in `apps/app`, built with Vite.

## Getting started

With Node.js 24, install dependencies and start the development server.

```sh
npm ci
npx nx dev app
```

Open [http://localhost:4200](http://localhost:4200).

## Continuous integration

GitHub Actions runs build, lint, type checking, and unit tests as four independent jobs on pull requests and pushes to `main`.

Run the same checks for projects affected by your changes relative to `main`.

```sh
npx nx affected -t build lint typecheck test
```
