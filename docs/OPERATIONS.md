# Operations

## Everyday commands

```sh
npm run radar -- repos list --all --private
npm run radar -- repos add owner/repository --private
npm run radar -- repos remove owner/repository --private
npm run radar -- repos archived on --repo owner/archive --private
npm run radar -- policy publish --private
npm run radar -- scan --preview --private
npm run radar -- run
npm run radar -- runs
npm run radar -- download RUN_ID
```

The current deployment uses one complete private R2 policy bundle because some context describes private projects. Edit ignored `.private/policy.json`; `--private` makes the same validated CLI operate on it. Publish explicitly after reviewing scope. Public `config/scan.json` remains the safe example. If the deployment uses GitHub policy instead, omit `--private` and merge configuration changes to its default branch; the next scan reads the new commit without redeployment.

`scan --preview` writes ignored local reports and never sends. `run` starts a hosted preview; `run --send` sends a fresh authorized report to the fixed existing recipient. It cannot change recipients. `download` uses the authenticated operator endpoint and saves privately. Open its Markdown in Codex to investigate under the owner's current authorization. Do not upload report bundles as public GitHub artifacts.

## Provisioning and deployment

1. Register the read-only App with `node scripts/register-app.mjs`, complete GitHub's required verification and install it on all intended owner repositories. Store its PEM privately in PKCS8 format. Run `npm run radar -- onboard` to compare owner and App inventories.
2. Provision the scanner's own D1, private R2, Workflow and delivery-event queues. Apply ordered migrations; upload the owner baseline to `onboarding/owner-inventory.json` and the active private policy when used.
3. Install runtime secrets directly with Wrangler, configure restricted email binding addresses privately, and deploy with scheduling/sending off. Actual IDs are in `.private/deployment.json`; public config contains safe development placeholders.
4. Run checks and a hosted preview. Verify all intended private targets and compare issue/PR inventory with independent `gh` reads.
5. Enable sending, run the authorized real report, confirm a Cloudflare delivery event and inspect the downloaded Markdown. Enable the Sunday schedule and validate the independent watchdog.

`npm run deploy` uses local Wrangler authentication; the GitHub deployment workflow uses an account-scoped deployment token and private derived configuration. Neither path needs scanned-repository write permission. Routine deployment must not alter Opportunity Radar's inbound routes or credentials.

For routine releases, merge a reviewed pull request after the required `check`
status passes, then dispatch [Deploy scanner](https://github.com/aindaco1/github-repo-scan/actions/workflows/deploy.yml)
on `main`. This runs the same checks, applies ordered migrations and deploys
through the protected production environment. Record the source SHA, workflow
run and active Cloudflare deployment privately. Check `/health` and complete an
authenticated hosted preview with `send: false`; verify its frozen manifest and
rendered output. A deployment preview does not establish new email delivery.

## Health and recovery

`/health` exposes only service freshness, due slot, coverage state and delivery state. It excludes repository names, report contents, recipients and provider IDs. GitHub checks it Sunday at 18:00 UTC, after the Denver delivery window in either season. The watchdog must fail on missing/partial coverage or missing delivery confirmation. Before the first scheduled date it reports that scheduled acceptance is pending. The owner's GitHub Actions notification setting was verified on September 7: email for failed workflows only. The watchdog uses GitHub's existing notification route; the digest uses the existing Opportunity Radar recipient.

GitHub [disables public schedules after 60 days of inactivity](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows). Each scheduled or manual [watchdog run](../.github/workflows/watchdog.yml) on this repository's `main` also calls the [workflow enable API](https://docs.github.com/en/rest/actions/workflows#enable-a-workflow) to refresh the watchdog and verify it remains active. The independent `keepalive` job runs even if `health` fails. Only that job gets `actions: write` through its temporary repository token. It checks out no code and leaves manual disables in place. The health check and scanner keep read-only access.

If the watchdog stops running, check `gh api repos/aindaco1/github-repo-scan/actions/workflows/watchdog.yml --jq .state`. For `disabled_inactivity`, run `gh workflow enable watchdog.yml` and then `gh workflow run watchdog.yml --ref main` from this checkout. Verify both jobs and check the next Sunday run for the `schedule` event. A disabled workflow cannot renew itself.

`POST /admin/runs/RUN_ID/recover` resumes the same run or delivery. A prepared delivery may send once; an attempted/accepted/ambiguous delivery will never be automatically resent. Inspect the outbox and Cloudflare activity/events first. Recovery preserves the original collection deadline and frozen policy; it cannot turn an expired incomplete scan into a fresh one. A fresh scan gets a new ID and current policy/evidence. Do not treat a new run as a safe email retry when the previous delivery is unresolved.

Report freezing retries storage up to five times after the first attempt, with
30-second exponential backoff and a five-minute timeout per attempt. These
storage retries can continue after the collection deadline; they reuse the
repository checkpoints and any frozen report bytes without collecting newer
evidence. An exhausted R2 internal-write failure is recorded as
`r2_internal_error`. Once storage recovers, recover the original run when its
checkpoints are complete and no email was attempted. Successful freezing clears
the previous failure code. Confirm coverage, immutable download hashes and a
provider delivery event afterward; a late recovery does not establish on-time
scheduled delivery.
Late preparation or recovery skips an expired delivery target and proceeds
through the same single-send outbox claim. Future targets still wait until the
scheduled time.

Collector errors are bounded codes. Source metadata remains in private checkpoints/reports. Private 404 means access-or-removal ambiguity, not deletion. Missing artifacts mean unknown acceptance, not a passing gate. A newer failure invalidates an old incident-specific deferral.

The delivery Queue verifies source/account/subscription/domain and fixed identity. Failed consumption retries through its dead-letter queue. Inspect that queue if provider delivery is visible but D1 remains unconfirmed. Never apply another consumer's delivery event to this scanner.

## Retention and rollback

Retain report bundles for 90 days. Never delete a bundle with unresolved delivery. Keep minimal run/delivery history for one year and preserve active findings. Failed-run notification receipts persist independently so retention cannot cause repeat emails. Cleanup affects only this scanner's data, not repository releases, branches or other projects' builds. Keep current local dependencies, fixtures, preview commands and a compatible deployment rollback.

To stop the service, set `SCHEDULE_ENABLED=false` and `SEND_ENABLED=false` in private deployment configuration and deploy. Preserve D1/R2 for reconciliation. Restore the previous Worker version if needed; migrations remain additive. Changing the Platform pin affects this consumer only. App/key rotation, uncertain-email recovery and report deletion are separate operations.

After a verified release, remove reproducible `dist/` output and temporary
validation checkouts. Keep `node_modules/`, the pinned Platform checkout, test
fixtures, local Wrangler state, private credentials/configuration, Jev evidence,
and report/delivery records needed for regression work or rollback. Keep the
Platform development dependencies when running its suite locally. Delete a branch
only after verifying it is merged, has no open pull request and is not checked out
in another worktree. Recovered refs whose commits are already in `main` can be
removed. Do not use blanket `git clean` or delete operational R2/D1 data as local
build cleanup.

## Acceptance record

The September 7 setup verified the App against 41 owner repositories, including all 7 private repositories. Default exclusions produced 33 selected repositories, including 2 private targets. A live local preview and a hosted preview both completed with zero collection gaps. These are dated acceptance observations, not fixed scope counts or a claim that all projects are healthy.

The shared presentation passed source characterization in Platform and Opportunity Radar. Opportunity Radar's migration was merged and [deployed through its protected workflow](https://github.com/aindaco1/dust-wave-opportunity-radar/actions/runs/34150762728).

The scanner's [initial implementation CI](https://github.com/aindaco1/github-repo-scan/actions/runs/34152377562) passed. Its real hosted scan on September 7 read 33 repositories, including 2 private targets, 2,767 workflow runs, 1 open PR and 6 open issues with zero coverage gaps. Cloudflare confirmed delivery at **18:42:45 UTC**. The privately downloaded HTML, text and Markdown matched the frozen manifest. The subsequently supplied received attachment exposed an extra Base64 encoding: downloaded R2 bytes alone had not established correct email-attachment bytes. The correction and summary layout are covered in [Email](EMAIL.md). Run, message and provider event identifiers are retained privately.

The [protected GitHub deployment](https://github.com/aindaco1/github-repo-scan/actions/runs/34153091362) succeeded using a dedicated account-scoped Workers Scripts/D1/Queues token. Scheduling and sending are enabled. The initial scheduled slots were **September 13 and 20 at 08:00 America/Denver**. On September 24, authenticated run records confirmed both completed with `coverage_status: complete` and provider delivery events at **14:00:09.143 UTC** and **14:00:09.296 UTC**, respectively. These real consecutive Sunday deliveries satisfy the initial operational observation gate. A fresh health read returned HTTP 200, complete coverage and confirmed delivery for the latest due slot; scheduling and sending remained enabled. This dated observation does not pre-approve future cycles.

Four public incident decisions reference current Podcast/ZEMA canonical documentation and exact finding signatures. They distinguish a repaired historical callback and completed import repair from pending scheduled/benchmark evidence, and preserve the owner's media acceptance deferral. New incident evidence, a changed document hash or the October 7 review date invalidates the matching decision. The real test email preceded these final context refinements; subsequent scans use the published reviewed policy.

Change detection compares against the most recently delivered report. Local and hosted previews cannot consume changes before the recipient sees them.

The September 7 summary-format update replaces cards with headings, bullet points and links; sends native UTF-8 attachment bytes; and adds delivered-run receipts while keeping all open issues/PRs. Apply migration `0002_reported_actions.sql` before deploying. Existing confirmed deliveries are indexed automatically; no receipt reset or report overwrite is needed.

The September 24 Jev update adds explicit development evaluation through pinned
Platform Test Core 0.3.0 and fixes a missing incomplete-coverage warning in
plain-text email. [The trial record](JEV_EVALUATION.md#september-24-2026-local-trial)
records 46 synthetic requests and the regression it found. Normal CI stays
offline; no Jev credential, request, migration or new binding enters production.
Publication and deployment evidence is linked from the release pull request and
the protected deployment workflow. The previous deployed revision remains the
rollback baseline until the new deployment and hosted preview are verified.
