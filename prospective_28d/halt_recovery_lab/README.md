# HALT recovery laboratory — V5-dev

Status: offline decision prototype; not deployed. Local tests: 32 passed (17 controller regression, 15 recovery-policy tests). Integration, durable recovery transaction and deployment validation remain pending.

## Incident chronology (Peru, UTC−05)

- P06_S04, 2026-11-28 12:00 to 2026-11-29 00:00: dual RF/connectivity verification failed. Local recovery certificate records zero TCP rows and ten stable baseline probes. Excluded; no replay.
- P06_S05, 2026-11-29 00:00–12:00: HALT generated at 00:10 for missed window start beyond 600 seconds. Zero campaign TCP rows verified. The global HALT check precedes calendar selection, blocking the following window.
- P06_S06: prior HALT reconciled 12:08:51 after ten stable baseline probes at 6475 MHz/20 MHz, zero active trial timer and no PENDING. Original incident files archived with SHA-256 and an exclusion certificate. Transition initiated 12:09:02, within allowed start tolerance; confirmation 12:09:54; WINDOW_VERIFIED 12:10:21 at 6655 MHz/20 MHz, after ten consecutive successful probes before and ten after confirmation. Stabilization scheduled through 12:40:21. OE5 eligibility remains undetermined at this checkpoint.

## Scientific safeguards
No historical measurements were replayed or fabricated. The production controller and frozen calendar were not modified during laboratory development. Recovery of a subsequent exposure does not retroactively validate the excluded exposure. Original evidence remains local; this is a sanitized incident summary, not the raw certificate.

## Remaining gates
Fresh authenticated evidence, exclusive lock, durable archive and certificate transaction, crash recovery, deadline checks, simulated integration tests, and methodological review before deployment. The prototype is not a production release. Zenodo deposition deferred until consolidated validation.
