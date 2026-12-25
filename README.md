# GoReleaser Gentoo smoke test

A tiny Go application that tests the
[GoReleaser Gentoo integration](https://github.com/arran4/goreleaser/pull/197)
against the shared Gentoo Overlay Publisher v0.0.5.

Run the release workflow on main:

- **preview** (default): builds and checks the local package preview, without
  tagging or publishing.
- **release**: accepts an explicit new stable tag (vX.Y.Z), publishes the app
  archives and opens an overlay PR into
  [goreleaser-gentoo-smoke-overlay](https://github.com/arran4/goreleaser-gentoo-smoke-overlay).
  It uses the existing `GENTOO_OVERLAY_TOKEN`. The workflow checks that this
  credential can access the overlay before creating a tag. It must also permit
  contents and pull-request writes in that overlay repository.

If publication fails after a release is published, preserve its tag and assets.
Correct the overlay credential and use a new, unused tag for the next smoke run.

Review and merge the generated overlay PR after its native install checks
pass. Repeat with three increasing, unused tags to verify that only the newest
two package versions are retained. Existing tags and published releases are
not rewritten or removed.
