# Changelog

All notable changes to the Liftie add-on are documented here. Versions track
the bundled Liftie release with a `-N` packaging suffix (e.g. `4.4.0-1`).

## 4.5.1-1 — 2026-12-21

- Bundled Liftie version: **4.5.0 → 4.5.1**.
- **Updated bundled Liftie** `768e447` → `49319d9` ([upstream changes](https://github.com/pirxpilot/liftie/compare/768e447b4d69897fd72c44422c8eb55aa3351a90...49319d984464ba14ec93f79b74ad9085215771c9)).
- Resorts: 202 bundled — no resort changes.
- Upstream commits:
  - Release 4.5.1
  - update github actions
  - soft dependecy update
  - upgrade `debounce` to 4.0.0
  - upgrade `biome` to 2.6.11
  - migrate to `pnpm` 12

## 4.5.0-1 — 2026-12-15

- Bundled Liftie version: **4.4.2 → 4.5.0**.
- **Updated bundled Liftie** `05bbe05` → `768e447` ([upstream changes](https://github.com/pirxpilot/liftie/compare/05bbe05e39c601640eea23ddcd8cf36ab883eda4...768e447b4d69897fd72c44422c8eb55aa3351a90)).
- Resorts: 202 bundled — added `powderhorn`.
- Upstream commits:
  - Release 4.5.0
  - fix: scope powderhorn selector to lifts list and read status from pill class
  - feat: add powderhorn

## 4.4.2-1 — 2026-11-09

- Bundled Liftie version: **4.4.1 → 4.4.2**.
- **Updated bundled Liftie** `c788691` → `05bbe05` ([upstream changes](https://github.com/pirxpilot/liftie/compare/c788691e3b9019911efeba3c7c82bea1660090f0...05bbe05e39c601640eea23ddcd8cf36ab883eda4)).
- Resorts: 201 bundled — no resort changes.
- Upstream commits:
  - Release 4.4.2
  - Response has extra spaces
  - ABasin test case has BMX open
  - Update abasin tests to be JSON format
  - Arapahoe Basin has changed to a common API; update name to match marketing (Arapahoe)

## 4.4.1-1 — 2026-09-21

- Bundled Liftie version: **4.4.0 → 4.4.1**.
- **Updated bundled Liftie** `2d0608d` → `c788691` ([upstream changes](https://github.com/pirxpilot/liftie/compare/2d0608df83d833e76e44e1aa42aedecb9cff5041...c788691e3b9019911efeba3c7c82bea1660090f0)).
- Resorts: 201 bundled — no resort changes.
- Upstream commits:
  - upgrade `biome` to 2.5.13
  - upgrade `limiter` to 4.1.0
  - Release 4.4.1
  - soft dependencies update

## 4.4.0-9 — 2026-09-11

- Housekeeping. Versions **4.4.0-7 … 4.4.0-9** were automated re-pins with **no
  functional change** — bundled Liftie stayed at commit `2d0608d`. The
  update-check workflow now only bumps the version when Liftie actually changes,
  and each real update writes its own changelog entry (old → new commit with a
  compare link, resort additions/removals, and the upstream commit list).

## 4.4.0-6

- The **`user_agent`** option now **defaults to a browser-like string** (Chrome
  on Linux) so resort `403`s are reduced out of the box. Clear it to fall back
  to Liftie's built-in User-Agent.

## 4.4.0-5

- **Health check / watchdog:** the image now has a Docker `HEALTHCHECK` on the
  API port, so Supervisor restarts the add-on automatically if Liftie stops
  responding.
- Dropped the deprecated **`armv7`** architecture (removed in Home Assistant
  2025.12); the add-on builds for `aarch64` and `amd64`.
- **`user_agent` option:** set a browser-like `LIFTIE_USER_AGENT` to reduce the
  `403` responses some resorts return to the default scraper UA.
- **Automatic update checks:** a weekly workflow opens a PR when upstream Liftie
  moves (repins the commit, regenerates the dropdown, bumps the version) — so
  you get a clear signal when the backend is worth updating. The regen script
  now bumps the version too.

## 4.4.0-4

- The **`resorts`** option is now a **searchable dropdown** of every bundled
  resort (201), so you pick valid slugs instead of typing them — no more
  guessing spellings.
- **Pin Liftie to an exact commit** (`2d0608d`) instead of a non-existent
  `v4.4.0` tag, so builds are reproducible and the dropdown always matches what
  ships. Added `scripts/update-resorts.sh` to regenerate the pin + list together.

## 4.4.0-3

- Add **`active_interval`** and **`inactive_interval`** options (minutes) to
  control how often Liftie re-scrapes. Liftie hard-codes these (1 min / 30 min)
  with no config, so the add-on patches them at startup. Raise
  `inactive_interval` to scrape less often.

## 4.4.0-2

- Add an optional **`resorts`** allowlist. Empty keeps the default behavior
  (Liftie tracks all bundled resorts, re-scraping them every ~30 min); listing
  slugs (e.g. `vail`) trims Liftie at startup so it only knows about — and only
  scrapes — those resorts, cutting the outbound requests and `403/404` log noise.

## 4.4.0-1

- Initial release. Packages [Liftie](https://github.com/pirxpilot/liftie)
  **4.4.0** as a Home Assistant add-on on the official Alpine base images
  (aarch64 / amd64 / armv7).
- Exposes Liftie's HTTP API on port **3000** for the
  [Ski Resort](https://github.com/yieldhog/ski-resort-ha) integration's
  **Liftie base URL** option.
