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
| 5 | Pin the agent CLIs to the versions in the upstream 2026.1117.0 image instead of `@latest` | none | Never drop; on each new release, set the pins to the versions in that release's upstream image (`npm ls -g --depth=0`). Claude Code 2.1.335 prints a short sign-in URL that the release's `setup-token` parser rejects, which broke subscription sign-in in `-klo.1`. |
| 6 | Move a stray regular file out of a workspace's `.paperclip-inbound/` staging root into `.paperclip-inbound-stray/` instead of failing every runner run there (`attachment_staging_residue_denied`). Symlinks and other entry types still fail closed. | none yet | Upstream stops failing on a stray file. Seen 2026-12-06: an agent saved a mockup there and blocked the CTO and UX Designer. |
| 7 | Record a verified stop for a settled run that failed before it requested any launch, so new input is not held forever with "waiting to verify that the previous execution stopped" (`process_identity_missing`). Only for runs prepared with the launch-event inventory, and only after the existing `ps` and runner-state proof finds no runner for the run. | none yet (related: issues #21534, #22226) | Upstream releases such runs itself. Seen 2026-11-21 (KLO-1) and 2026-12-06..09 (four tasks after the staging failures). |
| 8 | Record a stop for a legacy local-adapter run (`claude_local` and the other `*_local` adapters that write `adapter.invoke` before spawning) that settled before it invoked its adapter, so new input is not held forever as `process_identity_missing`. Requires: settled for over 60 s, no preparer lease, no execution evidence of any kind, local leases released. | none yet | Upstream releases such runs itself. Seen 2026-12-15 (KLO-328, run cancelled as `legacy_disposition_repair_suppressed`). |
