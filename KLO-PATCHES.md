# Klostergaard-net patches

Branch `klo/<release>` is the upstream release tag plus the patches below. Images built from it are tagged
`<release>-klo.<n>`. When upstream ships a release, create `klo/<new release>` from the new tag, re-apply only the
patches that upstream has not merged, and delete the rest from this list.

| # | Patch | Upstream | Drop when |
|---|-------|----------|-----------|
| 1 | Bind the server's ACPX verifier to the source workspace store | PR paperclipai/paperclip#20710 (issue #18557) | PR merged and released. Then also remove `PAPERCLIP_ACPX_PROVIDER_PACKAGE_ROOT`/`_MANIFEST` from `paperclip.env`. |
| 2 | Preserve null compaction counters during redaction (runner crash) | PR paperclipai/paperclip#22403 (issue #22226) | PR merged and released. The PR's test file is left out: its module does not exist at the 2026.1117.0 tag. |
| 3 | Forward the run environment to ACPX and OpenCode backends | PR paperclipai/paperclip#22426 (issue #22138; possibly related to #23291 and #21995, not verified) | PR merged and released. |
| 4 | Install `procps` in the production image (`ps` is needed by the stopped-run checks) | none yet | Upstream image ships `ps`. |
