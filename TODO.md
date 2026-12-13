# EastArkNet Trunk Recorder TODO

Updated December 13, 2026.

## Outstanding verification

- [ ] Reconcile installed production executable provenance with the
      maintained fork branches.
- [ ] Determine whether legacy diagnostic and dead-primary-rescue
      branches contain behavior still required by production.
- [ ] Retire superseded branches only after required source and history
      have been preserved.

## Permanent requirements

- Do not introduce call-admission delays or missed traffic.
- Avoid unnecessary resource usage.
- Preserve verified multisite arbitration and fallback behavior.
- Prefer healthy sites; SHELL should be a last resort when viable
  alternatives exist.
- Preserve production receiver and recording continuity.
- Keep GitHub Actions disabled.
- Do not restart recording for source maintenance.
