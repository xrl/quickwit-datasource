# Quickwit Datasource Plugin — Scientist Fork

This is a fork of [quickwit-oss/quickwit-datasource](https://github.com/quickwit-oss/quickwit-datasource).

## Remotes

- `origin` — `git@github.com:xrl/quickwit-datasource.git` (our fork)
- `upstream` — `git@github.com:quickwit-oss/quickwit-datasource.git`

## Branch strategy

### `scientist` — long-lived release branch

This is the branch we deploy to Grafana at `grafana.scientist.com`. It tracks upstream `main` plus our patches that are pending upstream review.

**How fixes get here:**

1. Create a feature branch from `main` (which tracks upstream)
2. Develop and test the fix
3. Open a PR against `quickwit-oss/quickwit-datasource` (upstream)
4. Merge the feature branch into `scientist`
5. Bump the version in `package.json` (e.g. `0.5.1-scientist.2`)
6. Tag `v{version}` and push — the release workflow builds the zip
7. Publish the draft release on GitHub
8. Update `GF_INSTALL_PLUGINS` in `k3-applications` if the version changed

**When upstream merges our PR:**

1. `git checkout main && git pull upstream main`
2. `git checkout scientist && git merge main`
3. Resolve any conflicts (our patch is now in upstream, so it should drop cleanly)
4. Bump version, tag, release, deploy as above

### `main` — tracks upstream

Keep this in sync with `upstream/main`. Don't commit directly to `main` — only merge from upstream.

### Feature branches (e.g. `179-fix-array-filter-queries`)

One branch per upstream issue/PR. Branch from `main`, PR against upstream.

## Building and releasing

The release workflow (`.github/workflows/release.yml`) triggers on `v*` tags. It:
- Builds the TypeScript frontend (`npm run build`)
- Builds the Go backend for all platforms (`mage buildAll`)
- Packages a zip: `quickwit-quickwit-datasource-{version}.zip`
- Creates a **draft** GitHub release (must be published manually)

Plugin signing will fail (we don't have `GRAFANA_API_KEY`). That's fine — the Grafana deployment uses `GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS=quickwit-quickwit-datasource`.

## Deploying to Grafana

The plugin is installed via `GF_INSTALL_PLUGINS` in `k3-applications/applications/kube-system/prometheus/kube-prometheus-stack.yaml`:

```yaml
env:
  GF_INSTALL_PLUGINS: "https://github.com/xrl/quickwit-datasource/releases/download/v{VERSION}/quickwit-quickwit-datasource-{VERSION}.zip;quickwit-quickwit-datasource,redis-datasource"
  GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS: "quickwit-quickwit-datasource"
```

Changing the version in that URL and merging to `main` triggers ArgoCD → Grafana pod restart → plugin re-downloaded.

## Testing

```bash
npm run test:ci    # 23 suites, jest
npm run e2e        # playwright (needs docker compose up)
npm run build      # webpack production build
npm run typecheck  # tsc --noEmit
```

## Open upstream PRs

- #182 — Fix filter clicks on array-valued JSON fields (merged into `scientist`)

## Open upstream issues (not yet started)

- #180 — Boolean fields missing from fieldTypeMap
- #181 — IP address fields missing from fieldTypeMap
