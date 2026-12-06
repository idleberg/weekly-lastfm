# weekly-scrobbler

> [!IMPORTANT]
> You need [Last.fm Pro](https://www.last.fm/pro). Since 1 December 2026, a Last.fm API key only works if your Last.fm account has an active Pro subscription. Without it, the weekly run fails with “Pro Required”. See the [Last.fm announcement](https://support.last.fm/t/api-keys-will-require-pro-from-1st-december/121030).

Share what you've been listening to. Every Sunday night, this repo posts your top Last.fm artists of the week to Mastodon and Bluesky, then publishes the post on a small GitHub Pages site.

It runs on GitHub Actions with [social-scrobble](https://github.com/idleberg/social-scrobble). There's no server to run and nothing to install.

## Make it yours

1. Click **Use this template** to create your own copy of the repo.
2. Under **Settings → Pages**, set the source to **GitHub Actions**.
3. Under **Settings → Secrets and variables → Actions**, add the following:

   | Name                   | Type     | What it is                                                                                    |
   | ---------------------- | -------- | --------------------------------------------------------------------------------------------- |
   | `LASTFM_API_KEY`       | Secret   | A read-only API key from [last.fm/api/account/create](https://www.last.fm/api/account/create) |
   | `LASTFM_USER`          | Variable | Your Last.fm username                                                                         |
   | `MASTODON_INSTANCE`    | Variable | Your instance URL, e.g. `https://mastodon.social`                                             |
   | `MASTODON_TOKEN`       | Secret   | An access token with the `write:statuses` scope                                               |
   | `BLUESKY_HANDLE`       | Variable | Your handle, e.g. `you.bsky.social`                                                           |
   | `BLUESKY_APP_PASSWORD` | Secret   | An [app password](https://bsky.app/settings/app-passwords). Never use your main password here |

   Only on one network? Leave out the other network's secret and variable, and the workflow will skip it.

## Try it out

Open **Actions → Weekly scrobble → Run workflow**. Dry-run is on by default, so the post is only printed to the log. Once it looks right, run it again with dry-run off to post for real and publish the page.

After that, the workflow runs on its own every Sunday at 23:59 Vienna time. To use a different schedule or time zone, edit the `cron` and `timezone` lines in [.github/workflows/weekly.yml](.github/workflows/weekly.yml).

The page is updated only by real runs, either the scheduled one or a manual run with dry-run off.
