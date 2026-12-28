# CI, build, and verification

## How the site is built and deployed

- Deployed via **GitHub Actions** (`.github/workflows/jekyll.yml`) running `bundle exec jekyll build` then `npm run purge-css`, **not** the `github-pages` gem (it is commented out in
  the `Gemfile`). Consequence: the site is **not** restricted to the GitHub Pages plugin allowlist — any Jekyll plugin listed in the `Gemfile` + `_config.yml`
  `plugins:` works. (The old `whitelist:` block was removed as dead config.)
- PRs are gated by `.github/workflows/ci.yml`: build → PurgeCSS → html-proofer → pa11y (non-blocking) → prettier. `_site/` is built during CI, so anything that
  scans the repo (like prettier) must ignore `_site/` via `.prettierignore` — do **not** pass `--ignore-path ''`, which disables it.

## `.ruby-version` must be fully qualified

rbenv does exact-string matching on `.ruby-version`. A bare minor like `3.4` fails with `rbenv: version '3.4' is not installed` and blocks every `ruby`/`bundle`
command. Use the installed patch version (e.g. `3.4.9`). `ruby/setup-ruby` in CI accepts the fully-qualified value fine.

## Serving locally

- A fresh worktree has the tracked `.bundle/config` (gems go to `vendor/bundle`) but no `vendor/bundle`, so `jekyll` is "command not found" until `bundle install` has run there. The install takes minutes: run it in the background.
- After a Ruby patch bump, native gems in `vendor/bundle/ruby/<minor>.0` stay linked to the old Ruby. `bundle install` and `bundle check` report success, but `jekyll serve` fails with a `LoadError` ("linked to incompatible .../libruby"). `bundle pristine` rebuilds them.
- Bound the readiness check on a backgrounded server (`curl --retry 30 --retry-connrefused --retry-max-time 60`) and read the server log when it fails. `--retry` alone has no time cap and hides a startup crash.

## pa11y-ci counts axe "incomplete" results as errors

The axe runner reports both `violations` and `incomplete` (checks axe cannot decide, e.g. contrast over a gradient or an overlapping element). An error in the pa11y-ci output is therefore not proof of a defect. Run axe directly and split the two lists before you describe or fix "contrast errors".

## The deploy artifact drops dot-folders

`actions/upload-pages-artifact` excludes dot-folders unless `include-hidden-files: true` is set (`.github/workflows/jekyll.yml`). Without it `.well-known/security.txt` returns 404 on the live site while the local build and html-proofer both pass.

## Verifying prettier: bypass the rtk proxy

An `rtk` shell hook in this environment intercepts `prettier` invocations and can print a **masked/canned result** (e.g. "All files formatted correctly") while
the real prettier is reporting failures. This caused false "prettier passes locally" claims that CI then failed on. When verifying formatting, run it through
the proxy bypass: `rtk proxy npx prettier --check .`. Treat CI green as the ground truth.

## Bundler / rubygems networking

`bundle update`/`install` fetches from `index.rubygems.org` (a CNAME to Fastly). Some local resolvers (e.g. a consumer router's DNS forwarder) fail to resolve
that specific hostname while resolving the `rubygems.org` apex fine — symptom is "Could not reach host index.rubygems.org" even though the network is up. Fix on
the machine: point DNS at a public resolver (1.1.1.1 / 8.8.8.8). Not a repo problem.

## New top-level files leak into the published site

Jekyll publishes any top-level file or directory that is not in the `_config.yml` `exclude:` list. Dotfiles/dot-dirs are auto-excluded, but plain-named ones are
NOT. This repo had `README.MD`, `package.json`, `package-lock.json`, `scripts/`, `purgecss.config.js`, and a `memory/` dir all being served publicly (e.g.
`https://www.inoeg.de/package.json` was live) until they were added to `exclude:`.

Rule: whenever you add a plain-named top-level file or directory that is repo tooling / internal docs (not site content), add it to the `exclude:` list in
`_config.yml`, then confirm it is absent from `_site/` after a build.
