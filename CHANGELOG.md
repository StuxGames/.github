# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v26.12.11-8

### Changed

- **MultiPong** is out: its row links to the game at multipong.stux.games

## v26.12.11-7

### Changed

- **Flappie Race** and **MultiPong** are listed without links, since their repositories are private now, and Flappie
  Race is no longer called open source

## v26.12.11-6

### Fixed

- **Flappie Race** links to StuxGames/FlappieRace-v1, the original open-source game: StuxGames/FlappieRace is now the
  private repository of its rewrite

## v26.12.11-5

### Changed

- **MultiPong**'s row describes the rebuilt game: a paddle-and-ball game for up to four players, coming soon

## v26.12.11-4

### Removed

- **FlappieRaceBackend** from the open-source game tools: its repository is private now

## v26.12.11-3

### Changed

- **Purrxel Parade** links to its new address, parade.purrxel.net

## v26.12.11-2

### Changed

- **Our Sites**: stux.games now holds every game and tool, so its row says so, and the Stux.Games Games row
  (games.stux.games, which now redirects there) is gone

## v26.12.11-1

### Added

- **Purruddle** is in the profile's Our Games table, coming soon

## v26.12.11

### Changed

- **Purrxel Flow is now Purrxel Parade.** The profile's Our Games row uses the new name and links to purrxel-parade.stux.games

## v26.11.15-1

### Added

- **Purrxel Flow**, the cosy snake-cat puzzle game at purrxel-flow.stux.games, is listed under Our Games

## v26.11.15

### Changed

- **Branches: `test` → `staging` → `main`.** Work and releases happen on `test`. The new `staging` branch is
  pre-production and changes only through a pull request from `test`. `main` is live and changes only through a
  pull request from `staging`. `commit.sh`/`.bat` refuse to run on `staging` as well as `main`, and print the push
  command plus both `gh pr create` commands after tagging. CONTRIBUTING's "Branches and going live" section and the
  README's Versioning section describe the flow
- CI also runs on pushes to `staging`

## v26.11.08

### Changed

- The Stux.Games Status row in the profile says its sites are "checked regularly" instead of "every 5 minutes",
  since GitHub runs the status schedule best-effort and often less often

## v26.11.06-3

### Added

- CI (`.github/workflows/ci.yml`), on pushes to `main` and `test` and on pull requests: `tests/version.sh`, a check that `profile/README.md` exists, and markdownlint. Pull requests from
  `test` into `main` now need it to pass, as CONTRIBUTING's Branches section says
- `.markdownlint.json`, the same Markdown rules the Stux.Games template repos use (plus MD026 off, for the profile's "Welcome…!" headings)

### Fixed

- The profile's activity image has alt text ("Stux.Games GitHub activity")

## v26.11.06-2

### Added

- A `test` branch: work happens on `test` (or a branch off it), and reaches `main` only through a pull request from
  `test` that Leo reviews and merges. Release commits and tags are made on `test`. CONTRIBUTING has a Branches section
  and the README's Versioning section says so

### Changed

- `commit.sh` and `commit.bat` suggest `git push origin test --tags`

## v26.11.06-1

### Fixed

- The profile said the GitHub Pages Redirect sends stuxgames.github.io to Stux.Games; it sends it to this GitHub
  organisation (github.com/StuxGames)

## v26.11.06

### Added

- The organisation profile lists the brand's sites (**Stux.Games**, **Stux.Games Games** and **Stux.Games Status**) and
  its templates (**Stux.Games Gamepage**, **Soonpage**, **Maintenancepage** and **GitHub Pages Redirect**), and has a
  Service Status section linking status.stux.games
- `CONTRIBUTING.md` has profile conventions: keep it in step with the org's repos, full names, public repos only, and
  light/dark logos

### Changed

- The logo and footer icons on the profile and README use the light/dark `<picture>` form, so they suit both GitHub
  themes
- The README lists the metrics workflow, and CONTRIBUTING's workflow no longer points at an `[Unreleased]` section

### Removed

- The empty `[Unreleased]` heading, left below v26.10.23 when the project moved to Date Versioning

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.0.3
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## [1.0.3] - 2026-10-08
### Changed
- Split the profile's "Our Projects" table into "Our Games" (Flappie Race, MultiPong) and "Open-Source Game Tools" (GameServerList, GameServerManager, FlappieRaceBackend), with a no-break space after each emoji so it never wraps onto its own line, matching the Stux.Dev profile.

### Fixed
- Flappie Race and MultiPong's descriptions were guesses ("Flappy-style racing game", "a multiplayer take on Pong"). They now describe what the repos contain: a Godot multiplayer game with a server browser, and multiplayer Pong in JavaScript with its own client and server.

## [1.0.2] - 2026-10-08
### Added
- Bluesky and LinkedIn badges (`bsky.app/profile/stux.games`, `linkedin.com/company/stuxgames`) in the "Connect with Us!" section, alongside the existing GitHub followers badge, matching the other Stux.Group brand profiles.

## [1.0.1] - 2026-10-05
### Changed
- New Stux.Games slogan, "Made to be played.", in `profile/README.md` and `README.md`, replacing "Leaders in Game Development."

## [1.0.0] - 2026-10-05
### Added
- Initial Stux.Games org profile (`profile/README.md`) with the welcome, mission, contact and "Our Activity" sections and the shared Stux.Group footer, matching the other Stux.Group brand `.github` repos.
- `generateMetrics.yml` workflow that renders the "Our Activity" stats onto the `metrics` branch.
- `README.md`, `CONTRIBUTING.md`, `VERSION.md`, `commit.sh`/`commit.bat` and `.gitignore`, following the standard release flow.
