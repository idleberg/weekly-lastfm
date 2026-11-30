# scrobbler

Posts my weekly top Last.fm artists with [social-scrobble](https://github.com/idleberg/social-scrobble) and publishes the latest post to GitHub Pages.

## Setup

1. Settings → Pages → Source: GitHub Actions
2. Secrets: `LASTFM_API_KEY`, `MASTODON_TOKEN`, `BLUESKY_APP_PASSWORD`
3. Variables: `LASTFM_USER`, `MASTODON_INSTANCE`, `BLUESKY_HANDLE`

The page is rebuilt only by the weekly workflow (or a manual run with dry-run off).

## Development

```sh
pnpm install
MESSAGE="♫ Hello" MASTODON_LINK=# BLUESKY_LINK=# pnpm dev
```
