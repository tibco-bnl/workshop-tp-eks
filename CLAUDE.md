# CLAUDE.md

Guidance for working in this repository.

## What this repo is

Workshop guides for deploying TIBCO Platform Control Plane (CP) and Data Plane (DP) on Amazon EKS. The site is published with GitHub Pages and Jekyll (`_config.yml`, theme `jekyll-theme-cayman`, layout in `_layouts/default.html`). It is documentation, plus helper scripts and Azure DevOps pipelines; there are no tests.

## Layout

- `README.md`: release matrix, upgrade path, "Start Here" table, and repo map. `index.md` is the site home page.
- `releases/vX.Y.0.md`: release notes per CP release.
- `howto/`: guides shared across releases, kept current:
  - `how-to-cp-and-dp-eks-setup-guide.md`, the main CP + DP guide;
  - `how-to-dp-eks-setup-guide.md`, `how-to-sync-images.md`, `how-to-dp-eks-observability.md`, `how-to-add-dns-records-eks-aws.md`;
  - `prerequisites-checklist-for-customer.md` and `topology-options.md`.
- `howto/vX.Y/`: per-release material (for example `QUICK-REFERENCE.md`). Folders for earlier releases are historical; don't update them.
- `scripts/env.sh`: environment variables used by the guides. `scripts/clean-up-*.sh` remove the deployment.
- `pipelines/azure-devops/`: optional automation (`deploy-tibco-control-plane.yml` pins the base chart version).
- `docs/firewall-requirements-eks.md`: egress requirements.
- `.claude/commands/`: Claude Code slash commands for provisioning.

## Jekyll rules

- Release notes and the shared `howto/*.md` guides start with front matter:
  ```yaml
  ---
  layout: default
  title: <page title>
  ---
  ```
  `README.md` and `howto/vX.Y/QUICK-REFERENCE.md` have none. Follow the convention of the file you're editing.
- Internal links omit `.md` (for example `./releases/v1.22.0`, `../how-to-cp-and-dp-eks-setup-guide`).
- Files that must not be published go under `exclude:` in `_config.yml` (this file is listed there).

## Publishing and tags

- **Push, publish, and tag only when the user explicitly asks.** The commands below describe how it is done, not standing permission to do it.
- `gh-pages` is kept identical to `main`. Publish with:
  ```bash
  git branch -f gh-pages main && git push origin main gh-pages
  ```
- Release tags are annotated, on `main`:
  ```bash
  git tag -a vX.Y.0 -m "TIBCO Platform vX.Y.0 Release for EKS"
  git push origin vX.Y.0
  ```

## Facts need a source

These guides are used for real installs, so don't infer versions or behaviour.

- **Chart versions:** `tp-helm-charts/artifacts/<capability>/<capability>-<ver>-charts.txt` in https://github.com/TIBCOSoftware/tp-helm-charts. Chart versions differ from the platform version (for example, Messaging and Hawk are `1.22.14`).
- **Upgrade behaviour:** `tp-helm-charts/scripts/<ver>/README.md` covers version gating and value transformations.
- **Features, known issues, requirements:** the versioned pages under `https://docs.tibco.com/pub/platform-cp/<ver>/doc/html/`. Use explicit version paths, not `latest`.
  - The site returns HTTP 200 with an empty body for pages that don't exist, so check the size of what you download before linking.
  - The latest version and release date come from `https://docs.tibco.com/api/products/tibco-control-plane`.
- **Container registry:** use the documented TIBCO registry. That is `csgprduswrepoedge.jfrog.io` (US) or `csgprdeuwrepoedge.jfrog.io` (EU), repository `tibco-platform-docker-prod`, matching the official docs, the official tp-helm-charts workshops and `sync-images.sh`. Tell readers to use the registry URL and credentials issued for their TIBCO account. Don't reintroduce `csgprdusw2reposaas.jfrog.io` or `tibco-platform-docker-dev` for images.

## Known pre-existing issues

- `howto/how-to-sync-images.md` links to `./troubleshooting`, which does not exist.

## Adding a release (X.Y)

Model the change on the previous release's commits (`git log --grep "TIBCO Platform 1.2"`):

1. Add `releases/vX.Y.0.md`, with front matter: official sources, what's new, chart-version table from the artifacts, upgrade from the previous release, known issues. Mark the previous release notes "Previous release".
2. Add `howto/vX.Y/QUICK-REFERENCE.md`.
3. Update `README.md`: current release, upgrade path, Start Here, highlights, repo map, Kubernetes baseline, docs links.
4. Update chart pins and docs links:
   - the shared `howto/` guides and the prerequisites checklist;
   - `how-to-sync-images.md` (`RELEASE_VERSION`) and `topology-options.md`;
   - `docs/firewall-requirements-eks.md`, `scripts/env.sh`, and the pipeline default.
5. `git grep` the previous version: update current-version references and keep historical ones.
6. Commit as `docs: update EKS workshop for TIBCO Platform X.Y`. Tag `vX.Y.0` and publish only when the user asks.

Commit messages use the `docs: <imperative summary>` style.
