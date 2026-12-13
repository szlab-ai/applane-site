# AppLane

Official bilingual product site for **AppLane**, a per-app routing utility for macOS and Windows.

- [English](https://szlab-ai.github.io/applane-site/en/)
- [简体中文](https://szlab-ai.github.io/applane-site/zh/)
- [Privacy Policy](https://szlab-ai.github.io/applane-site/en/privacy/)
- [Support](https://szlab-ai.github.io/applane-site/en/support/)

## Development

Requires Node.js 22.12 or later.

```sh
npm ci
npm run dev
npm run verify
```

The Astro site builds to `dist/` and is configured for the `/applane-site/` GitHub Pages base path. English and Simplified Chinese routes are generated under `/en/` and `/zh/`; the root route selects Chinese for a Chinese browser locale and otherwise uses English.

## Deployment

Pushes to `main` trigger the GitHub Pages workflow. The homepage includes macOS and Windows dashboard screenshots with simulated data in each language. The platform switch preserves the selected platform across language changes. The Mac link opens the App Store and the Windows link opens setup instructions. The site uses no analytics, cookies, advertising, or third-party runtime scripts.

Contact: **szlab.ai@outlook.com**
