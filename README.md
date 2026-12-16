# opencharly-debian — native DEB packaging for `charly` (Debian + Ubuntu)

The `opencharly` `.deb` (the `charly` CLI at `/usr/bin/charly`) for Debian and Ubuntu is
built by the `charly release-package` command plugin (nFPM) from the charly release binary
and `packaging/charly.yml`'s `packaging:` section. `opencharly/charly-debian` runs it
through `opencharly/.github`'s shared `package-build.yml` workflow and publishes the
result at opencharly.github.io/charly-debian; ONE source serves both distros (Ubuntu
inherits Debian's `deb` format).

- **localpkg deploy** — `charly deploy` / `charly update` / `charly eval run` to a
  `target: vm` (or `target: local`) Debian/Ubuntu target installs the published `.deb`
  with `apt-get` (`distro.debian.format.deb.local_pkg` in charly's embedded vocabulary),
  auto-resolving the mandatory deps.
- **release artifacts** — the `charly-debian` build workflow runs
  `charly release-package --formats deb`.

The `debian/` tree in this repository is a debhelper packaging tree: it installs a
prebuilt `./charly` and `./plugins/*` via `debian/opencharly.install` (no compile step in
`debian/rules`). The `charly release-package` build does not read it.

**Tailscale is intentionally NOT a `Depends:`** — it is not in Debian main. The
`charly` layer (`candy/charly/candy.yml`) supplies tailscale for Debian/Ubuntu via the
tailscale apt repo. All other mandatory deps are in Debian/Ubuntu main and
auto-resolve.

History is this repo's `git log`: one squash commit per PR, carrying its body, at its CalVer tag.
