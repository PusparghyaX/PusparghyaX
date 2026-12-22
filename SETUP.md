# Setup

This repo is named exactly the same as the GitHub username
(`github.com/PusparghyaX/PusparghyaX`), so its README shows on the profile.
The repo must stay public, or the SVG assets will not load.

## Realtime updates

| workflow | schedule | produces |
|---|---|---|
| Metrics | every 6 hours | `assets/metrics.*.svg` on `main` |
| Snake | every 12 hours | snake SVGs on the `output` branch |
| Charts and cards | daily | `assets/radar*.svg`, `assets/card-*.svg` on `main` |

Snake and Charts use the built-in `GITHUB_TOKEN`. Workflow permissions must
allow writing: repo Settings, Actions, General, Workflow permissions,
Read and write permissions.

## Metrics token

`lowlighter/metrics` works best with its own token. The workflow falls back
to the built-in `GITHUB_TOKEN` and its steps are `continue-on-error`, so a
missing secret never breaks the profile, but for the full isometric calendar,
languages and achievements:

1. https://github.com/settings/tokens, Generate new token (classic)
2. Scope: `read:user` (add `repo` too if private repos should count)
3. Repo Settings, Secrets and variables, Actions, New repository secret,
   name it `METRICS_TOKEN`, paste the value

## Tuning

- Portrait: `python scripts/dotify.py assets/portrait-source.png -o assets/portrait --cols 100 --equalize --detail 0.5 --color`
- Skill radar: edit `assets/skills.json`, the daily workflow redraws it.
- Selected work: edit `assets/projects.json` (`owner/repo` entries work for
  contributed projects), the daily workflow redraws the cards.
