# Website

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

## Installation

```bash
npm install
```

**Note**: feel free to use the package manager of your choice.

## Local Development

```bash
npm run start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
npm run build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Deployment

Production hosting on Vercel is driven by GitHub Actions (Vercel CLI). See [DEPLOYMENT.md](./DEPLOYMENT.md) for required secrets, cutover steps, and workflow behavior.

The legacy `npm run deploy` command still targets GitHub Pages if you use that flow locally; it is not used for `www.smt.sh`.
