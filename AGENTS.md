# AGENTS.md

Nimbo is a desktop app (Go + Wails, React UI) that starts, stops and inspects local cloud emulators through Docker. It emulates nothing itself. This repo is public. See `README.md` and `RELEASING.md`.

## Layout
- `main.go`, `app_shell*.go`: launcher (`nimbo` opens the Windows window, `nimbo serve` is headless HTTP), embeds, shell tests.
- `internal/nimbo/`: backend (API routes, Docker, catalog, stacks, labs, registry, secrets, updater); tests beside the code.
- `web/`: React 18 + TypeScript + Vite. Shared components in `web/src/ui/`, texts in `web/src/i18n.ts`.
- `labs/*.yml`, `nimbo.yml`: lab and stack definitions, embedded in the binary.
- `packaging/`: MSI, smoke test, offline kit. `.github/workflows/`: `ci.yml`, `release.yml`.

## Build and test
Needs Go 1.25 (`go.mod`), Node 22 (CI) and Wails CLI v2.13.0 (window build only).
`web/dist` is embedded, so build the UI **before** any `go vet`, `go test` or `go build`.

```bash
cd web && npm ci && npm test && npm run build && cd ..   # build = tsc --noEmit && vite build
gofmt -l main.go app_shell*.go internal                  # must print nothing (CI runs `gofmt -l .`)
go vet ./...
go test ./...
CGO_ENABLED=0 go build -o nimbo .                        # headless binary
wails build                                              # Windows app: build/bin/Nimbo.exe
```
- There is no separate lint script: gofmt, `go vet` and the TypeScript check are the lint.
- Run: `go run . serve` (http://127.0.0.1:8080) or `wails dev`. UI dev: `go run . serve` plus `npm run dev` in `web/` (proxies `/api`).
- Set `NIMBO_DATA_DIR` to a temporary folder when running it, so the real `~/.nimbo` is not touched.
- CI also checks that the headless binary serves the UI and labs, and on Windows runs `wails build`, `packaging/smoke-test.ps1` and `packaging/build-msi.ps1` (WiX 3).

## Conventions
- English for code, comments, docs, commits and PRs. UI texts, guides and lab texts exist in both `es` and `en` (tests check).
- Commit subjects are plain imperative sentences without a `feat:`/`fix:` prefix. Branches: `feature/`, `fix/`, `chore/`, `perf/`. Changes reach `main` through PRs.
- No `Co-Authored-By`, "Generated with" or other trailers in commits or PRs (owner rule).
- Files use LF line endings (`.gitattributes`).
- A version lives in `VERSION`, `wails.json` `productVersion` and a non-empty `## [x.y.z]` section of `CHANGELOG.md`; a test checks they agree.
- Every provider image must be in exactly one pack of `internal/nimbo/resources/image-packs.json` (tested). Guides must match the catalog (tested).
- Tests also read the workflows, Dockerfile, installer and smoke test: run `go test ./...` after editing those.

## Safety rules of the product (do not weaken)
- Listen and publish ports on loopback only; keep the `Host` and `Origin` checks and the API token guard.
- Manage only containers and compose projects Nimbo created. The Docker socket is root-equivalent.
- Call `docker` and `kubectl` with argument lists, never shell strings; validate names and provider ids.
- Registry images get no privileged mode, host mounts or extra run flags.

## Do not
- Do not create or push `v*` tags: that publishes a GitHub release and GHCR images. Releases, version bumps, merges, pushes and PRs need the owner's go-ahead.
- Do not commit `.env`, tokens or passwords, or print them. Secrets come from Doppler (project `nimbo`, config `dev`) or environment variables.
- Do not log in to Doppler, change GitHub or package settings, or code-sign: owner-only. The installer is unsigned.
- Do not edit, rebuild over or delete the tracked root `Nimbo.exe` unless asked (branch `origin/chore/untrack-exe-and-docs` proposes untracking it; not merged).
- Do not touch `.claude/worktrees/` (other sessions' work), or start, stop or delete the owner's containers and volumes without asking.
- Do not change the MSI upgrade code or component GUIDs in `packaging/nimbo.wxs`: in-place upgrades depend on them.

## Status of this file
Written from the repo files at `a6bfc85`. None of the commands above were run while writing it.
