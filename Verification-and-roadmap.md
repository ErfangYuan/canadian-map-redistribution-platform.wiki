# Verification and future work

The 2026-09-24 local walkthrough used Yukon University. A shared-boundary handle was moved in the real editor at a 200 m map scale; the committed area and estimated population summaries updated. The proposal was submitted and read back in the commissioner workspace. A five-second browser recording and selected screenshots support the portfolio presentation.

The demonstration submission was subsequently accepted and an archive request created with two assigned demonstration accounts. Merge stayed disabled until the second account voted. The second vote used the authenticated application API because its detail page still showed stale decision controls; this is recorded as a UI defect, not a successful two-browser UI acceptance pass. After agreement, the requester used the real Merge button and the archive API returned the new latest version (version 8 of the existing DA-pair branch). No earlier submission or version was edited or deleted. A second demonstration version/revert and export were not exercised.

**Test policy, updated at the owner's request:** the original business source is unchanged. Historical passing builds/tests are accepted as the baseline for that unchanged source. The expensive full geometry suite was stopped; do not rerun it for portfolio work. A previously completed focused run passed five suites / 45 tests in approximately 2.5 seconds. That is separate evidence, not a claim that the interrupted full run completed.

The local distribution installs and builds independently. Packaging adjustments retain the literal Worker constructor for Vite and use a portable Jest test glob under a Windows hidden-directory path. Original business source remains unchanged; original local documentation/configuration retirement is recorded separately.

## Follow-up issues

- **Geometry performance:** large or complex boundaries need profiling and a canonical/shared geometry strategy. The small Yukon walkthrough is useful but does not establish nationwide editing performance.
- **Worker packaging:** retain a literal Worker constructor in production bundles; verify a real drag against a served production build as well as unit tests.
- **Statistics mapping:** investigate suspicious household-size values in the selected DA summaries against the source table identifiers and units; do not silently substitute plausible numbers.
- **Distribution completed:** the pinned `data-2026-09-24` release supplies 264 generated files, with archive/per-file hashes and a downloader. Statistics Canada attribution is retained. New users must still configure their own backend and credentials.
- **Detail-state reconciliation:** another commissioner can read the current archive state through the API and list while the review detail still renders Accept/Reject. Reconcile hydrated detail and authoritative review state before claiming live multi-reviewer UI convergence.

These engineering issues belong in the repository roadmap, not in visitor-facing portfolio copy. This local review copy has no enabled image publishing or deployment workflow.
