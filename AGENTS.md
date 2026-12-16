# AGENTS.md — opencharly/pkg-debian

Debian/Ubuntu packaging material for the `charly` CLI. The repo holds the `debian/`
debhelper tree; the `.deb` that ships is built by the `charly release-package` command
plugin (nFPM) from the charly release binary and `packaging/charly.yml`'s `packaging:`
section, through `opencharly/.github`'s shared `package-build.yml` workflow that
`opencharly/charly-debian` calls.

Canonical files:

- `debian/control` — the package metadata and the mandatory `Depends:`
  (tailscale is intentionally NOT a `Depends:` — it is not in Debian main; the
  charly candy supplies it).
- `debian/rules` — the debhelper rules; the binary + welded plugins are prebuilt
  and installed via `debian/opencharly.install`.
- `debian/changelog` — the version, rewritten to the binary's CalVer at build
  time so `dpkg -s opencharly` matches `charly version`.
- `debian/opencharly.install` — the install manifest (`charly` → `/usr/bin`,
  plugins → `/usr/lib/charly/plugins`).
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-internals:repo-setup` — the org landing automation (required workflow,
  native auto-merge, tag-on-merge CalVer) and the new-repo checklist.
- `/charly-tools:charly` — the `charly` toolchain candy and the runtime OS
  dependencies the package must carry.

## Build / validate / test

- Release build: `charly release-package --formats deb` (the nFPM command plugin),
  run by `opencharly/.github`'s `package-build.yml` workflow from
  `opencharly/charly-debian`'s `build.yml`; the output is published at
  opencharly.github.io/charly-debian.
- The **localpkg deploy** path installs that published `.deb` with `apt-get` on a
  Debian/Ubuntu `target: vm` / `target: local`
  (`distro.debian.format.deb.local_pkg` in charly's embedded vocabulary).
- There is no local build task in this repository.
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo carries no
  per-repo candy gate.

## Modify this repo

- Every mandatory runtime OS dependency belongs in `debian/control`'s
  `Depends:` (all must be in Debian/Ubuntu main so they auto-resolve); the
  situational tools (docker, nvidia, kubectl, cloudflared, gvisor-tap-vsock) are
  `Suggests:`. Tailscale stays out of `Depends:` by design.
- The binary + plugins are prebuilt into the source tree as `./charly` and `./plugins/*`;
  there is no compile step in `debian/rules`.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge on
  PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
