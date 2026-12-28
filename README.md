[![test](https://github.com/ts-templates/node22-esm/actions/workflows/test.yml/badge.svg)](https://github.com/ts-templates/node22-esm/actions/workflows/test.yml)

# @ts-templates/node22-esm

Template for TypeScript project using Node.js v22 (ESM)

## ✨ Features

- Test by [Node.js's test runner](https://nodejs.org/docs/latest-v22.x/api/test.html)
  - Run on Pull request by GitHub Actions
- Manage Node.js version by [nvm](https://github.com/nvm-sh/nvm)
- Manage dependency updates by [Renovate](https://renovatebot.com/)

## 📖 Usage

1. [Create repository](https://github.com/ts-templates/node22-esm/generate) using template
2. Replace provisional string with actual string
    - `https://github.com/ts-templates/node22-esm` => your repository URL
    - `@ts-templates/node22-esm` => your package name
    - `Template for TypeScript project using Node.js v22 (ESM)` => your package description
3. Implement `src/main.ts`

## Local development

Local development and CI use the Corepack bundled with Node.js to run the npm version pinned in `package.json`. CI runs `corepack enable npm` before invoking npm.

Keep Node.js and `@types/node` on the same minor release. Use npm 11 with Node.js 22.20 because npm 12 requires at least Node.js 22.22.2 on the 22.x line.

```sh
nvm install
nvm use
corepack npm ci
corepack npm test
```

Review new dependency install scripts with `corepack npm approve-scripts --allow-scripts-pending`. Deny unnecessary scripts in `allowScripts` and approve only reviewed, exact package versions.
