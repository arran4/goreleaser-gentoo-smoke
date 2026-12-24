# goreleaser-gentoo-smoke

This app prints its version and accepts a configuration file. It tests the
GoReleaser Gentoo integration against real release archives and Portage.

The `publisher-v005-smoke` branch tests
[GoReleaser PR #197](https://github.com/arran4/goreleaser/pull/197), pinned to
`19208be69a5766195d7ab255cb23920889332c3b`, using Gentoo Overlay Publisher v0.0.5.

The existing
[smoke overlay](https://github.com/arran4/goreleaser-gentoo-smoke-overlay)
has a disposable `publisher-v005-smoke` branch. A new
`app-misc/goreleaser-gentoo-smoke-publisher-bin` package on that branch preserves
the old test ebuilds and their releases.

## Run

Use the Actions workflow on the `publisher-v005-smoke` app branch:

- **preview** runs GoReleaser without publishing anything.
- **release** requires a new explicit stable tag (vX.Y.Z) and creates a
  per-version overlay review targeting only the disposable branch. It requires
  the existing `GENTOO_OVERLAY_TOKEN`; no new credential is needed.

Do not reuse or move existing tags. For a retention test, select three
increasing, previously unused tags, in order. Review and merge each successful
overlay PR into the disposable branch before initiating the next release.
With `keep_versions: 2`, the third result must retain only the newest two
versions of the new package, their source records and metadata.

Native overlay tests must install the exact candidate, check its version,
documentation and manual page, renamed config, binary link, and both systemd
and OpenRC installation paths. Neither service is started.

No changes to the legacy overlay main branch or old release tags are needed.
