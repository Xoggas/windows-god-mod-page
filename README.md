# WindowsGod Mod Page

A single-page site for WindowsGod2, the main character of a Friday Night Funkin' mod. It covers the mod's history, the character's appearance, personality, abilities and stats, a sprite gallery, a soundtrack download, and the mod's releases pulled from GitHub.

Live site: https://xoggas.github.io/windows-god-mod-page/

## Features

- Banner that switches between landscape and portrait images to fit the screen orientation
- Sprite gallery with arrow and dot navigation
- Download button for the bundled `chromatics.mp3` track
- Releases section that loads releases from the GitHub API at runtime and lists each release's assets as download buttons; releases without a name or without assets are skipped
- Footer with Gmail, YouTube and Discord links set through environment variables

## Tech stack

- Vue 3.4 with Vue Router 4.3
- Vite 5.2 with `@vitejs/plugin-vue` 5
- GitHub Actions deployment to GitHub Pages (Node 20)

## Getting started

```sh
npm install
npm run dev        # dev server
npm run dev:host   # dev server exposed on the local network
npm run build      # production build to dist/
npm run preview    # preview the production build
```

## Configuration

Settings are read from `.env.development` and `.env.production`:

| Variable | Purpose |
| --- | --- |
| `BASE` | Vite base path (`/windows-god-mod-page/` in production) |
| `VITE_GMAIL_LINK` | `mailto:` link in the footer |
| `VITE_YOUTUBE_CHANNEL_LINK` | YouTube channel link in the footer |
| `VITE_DISCORD_SERVER_LINK` | Discord invite in the footer |
| `VITE_GITHUB_PROFILE_NAME` | GitHub owner of the releases repository |
| `VITE_GITHUB_REPOSITORY_NAME` | Repository the releases are loaded from |

`VITE_GITHUB_REPOSITORY_NAME` is empty in `.env.production`. Set it to the name of the repository where the mod's releases are published: just the name after the `=` sign, without quotes.

## Deployment

`.github/workflows/deploy.yml` runs on every push to `main` (or manually): it runs `npm ci` and `npm run build`, then publishes `dist/` to GitHub Pages.

## Structure

```text
src/
  views/Index.vue          Page layout
  views/parts/             Header (banner), Main (content sections), Footer
  components/              Block, Gallery, DownloadButton, Social
  components/github/       Releases and Release (GitHub releases list)
  components/icons/        SVG icon components
  assets/                  Images, sprites, audio, styles
```

## License

[MIT](LICENSE)
