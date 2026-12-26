# Rollout

`apps/core` deploys from `.github/workflows/deploy-core.yml` on push to `main`: image built, pushed to ECR and rolled onto the EC2 instance. API and queue workers run from the same image, so a deploy replaces both.

## Checklist

- **ROL-1** Mongo change: indexes are additive and created before the code depends on them; a field rename or type change has a migration or a read-compatible period.
- **ROL-2** Backfill or new job: the PR says how to trigger it, the first run is small, and it is idempotent.
- **ROL-3** Queue change: renamed or removed `JOB_NAMES`/queues have a drain or migration step for jobs already in Redis, before merge.
- **ROL-4** Monitoring: name the signal to watch after deploy — Axiom dataset `ufabc-next` (`memory.sample`, job logs), queue depth/failures, or an endpoint — and what a healthy run looks like.
- **ROL-5** Reversibility: say how to roll back (redeploy previous image, revert flag, manual data fix), or say it cannot be undone.
- **ROL-6** Public boundary: the PR body, comments and screenshots contain no personal data, tokens, private URLs or internal context. The repository is public and publishing needs the user's approval on the final content.
- **ROL-7** PR body: concise, bullets, and the evidence that matters (measurements, before/after). No essay. Cite only commands actually run — CI does not execute tests (see TEST-1).

## Payload compatibility

Jobs already queued are read by the new code after a deploy. Add fields as optional, never rename or remove one in the same release (JOB-7).
