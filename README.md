<h1 align="center">GitHub Stories</h1>

<p align="center">
  <a href="https://github.com/alliecatowo/gh-stories/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/alliecatowo/gh-stories/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/alliecatowo/gh-stories/actions/workflows/security.yml"><img alt="Security" src="https://github.com/alliecatowo/gh-stories/actions/workflows/security.yml/badge.svg"></a>
  <a href="https://github.com/alliecatowo/gh-stories/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/alliecatowo/gh-stories"></a>
  <a href="https://github.com/alliecatowo/homebrew-tap"><img alt="Homebrew" src="https://img.shields.io/badge/homebrew-alliecatowo%2Ftap-orange"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p align="center"><strong>Stories for GitHub. Yes, those Stories.</strong></p>

<p align="center">
Photos, videos, selfies, concerts, cats, food, memes, screenshots, shitposts.<br/>
They expire after 24 hours. They appear on avatars you already know — and in your terminal.
</p>

<p align="center">
  <img src="docs/media/browser-pr-story.png" alt="Story viewer open over a GitHub pull request" width="820">
</p>

GitHub already has identities, avatars, follows, profiles, and a dashboard. GitHub Stories adds a Story ring to those avatars. Clicking a ring on a pull request opens someone's photo or video; closing it puts you right back in the code review. Running `gh stories` shows the same Story inside an actual terminal.

> **Independent project:** GitHub Stories is not affiliated with, endorsed by, or sponsored by GitHub.

## Visual tour

|                                         Browser avatar rings                                          |                                         Terminal TUI (`gh stories`)                                         |                                                           Story composer                                                           |
| :---------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------: |
| <img src="docs/media/browser-rings.png" alt="Story rings on GitHub pull request avatars" width="320"> | <img src="docs/media/terminal-story.png" alt="Terminal Story viewer rendering an image inline" width="320"> | <img src="docs/media/browser-composer.png" alt="Browser extension composer with crop, caption, and audience controls" width="320"> |
|                             Rings on reviewers, comments, and dashboards                              |                                 Inline rendering + video playback in kitty                                  |                                           Rotate, crop, caption, alt text, and audience                                            |

## Install

**CLI** and **browser extension** artifacts are published on the [latest release](https://github.com/alliecatowo/gh-stories/releases/latest). The browser extension is a **manual install** — it is not in the Chrome Web Store, and there is no signed Firefox add-on.

```bash
gh extension install alliecatowo/gh-stories
gh stories setup     # explains and offers: gh alias set story stories
gh stories doctor    # tells you what is and is not configured
```

> **Hosted service status:** A hosted GitHub Stories service runs on Google Cloud Run, and release binaries default to it. It has not been verified end to end with real identities across clients yet, so treat it as experimental. You can also self-host and point the clients at your own instance:
>
> ```bash
> export GHS_SERVICE_URL=https://your-service.example
> gh stories login
> gh stories
> ```
>
> Running your own service requires a container, PostgreSQL, and an S3-compatible bucket — see the [self-hosting runbook](docs/runbook.md). Remaining external gates are listed in [docs/blockers.md](docs/blockers.md).

`gh stories` is the canonical command namespace. Everything documented works under `gh stories` with no setup. `gh stories setup` additionally offers the singular alias so `gh story post cat.jpg` works; it never clobbers an existing alias or a real `gh` command.

Full instructions, the platform/renderer support matrix, and an interactive demo:
**[alliecatowo.github.io/gh-stories](https://alliecatowo.github.io/gh-stories/)**

## Quick CLI usage

```bash
gh stories                      # open the full-screen Story viewer
gh stories @alice               # view one person's Stories
gh stories post photo.jpg       # publish an image (or video) Story
gh stories reply @alice "nice"  # send a private reply
gh stories inbox                # check replies and reactions
```

## What it does

| Area             | Capabilities                                                                                                                                |
| :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| **Identity**     | Real GitHub OAuth. Account switching, logout, and revocable Stories sessions.                                                               |
| **Social graph** | Opt-out import of who you follow on GitHub, then independent Stories follows. Unfollow, mute, block.                                        |
| **Stories**      | Image and video uploads with captions and accessibility descriptions. Each item expires 24 hours after _it_ was published.                  |
| **Privacy**      | People I follow · My followers · Mutuals · Custom list · Public. Hide from specific people; turn replies and reactions off.                 |
| **Browser**      | Dashboard row, avatar rings across GitHub, viewer, composer, inbox, settings, and a toolbar that works even if the page integration breaks. |
| **Terminal**     | A full-screen TUI that renders the actual picture — and plays video inline in kitty — plus posting, replies, reactions, and viewer lists.   |

Both clients talk to the same service, so read state, follows, privacy, replies, reactions, and deletions stay in sync.

## Repository layout

| Path                 | Role                                                                         |
| :------------------- | :--------------------------------------------------------------------------- |
| `cli/gh-stories`     | Go `gh` CLI extension and terminal Story TUI                                 |
| `apps/api`           | Go HTTP API server and auth endpoints                                        |
| `apps/worker`        | Media transcoding worker                                                     |
| `apps/web-extension` | WXT/TypeScript browser extension (viewer, composer, GitHub page rings)       |
| `apps/site`          | Astro documentation and demo site                                            |
| `internal/`          | Shared domain, store, object storage, media, and terminal rendering packages |

## Develop

[mise](https://mise.jdx.dev) is the entry point (see [mise.toml](mise.toml)). Ensure you have the external tools mise cannot install for you: a container engine, `ffmpeg`, and a graphical terminal.

```bash
mise install          # pinned Go, Node, pnpm
mise run doctor       # what's present, what's missing, what's misconfigured
mise run bootstrap    # dependencies + local configuration
mise run demo         # full local product with sample accounts and media
```

Other tasks: `mise tasks`.

## Documentation

- [Design decisions](docs/decisions.md)
- [Privacy and retention](https://alliecatowo.github.io/gh-stories/docs/privacy/)
- [Self-hosting runbook](docs/runbook.md)
- [Support matrix](docs/support-matrix.md)
- [Acceptance matrix](docs/acceptance-matrix.md)
- [Visual verification report](evidence/visual-report.md)
- [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

## License

MIT — see [LICENSE](LICENSE).
