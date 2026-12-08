# FTF — Universal APK/EXE Portability Standard

ID: JH-FTF-PORTABILITY-001 | Owner directive: 2026-12-08

This supplements the JAY & HARLEY FTF master reference, without replacing it. Applies to every current and future Project Genesis software build.

## Mandatory at project start and every milestone
- Recover strongest existing working code, exact repository/branch/commit, backups, tests and artifacts. Never unnecessarily rebuild from scratch.
- Design functional core (business rules, AI worker contracts, APIs, schemas, permissions, persistence models, tests) to be reusable between Android APK and Windows EXE wherever technically feasible.
- Use thin platform adapters for UI, storage, notifications, OS permissions and packaging. Android-specific source cannot simply be renamed an EXE; select architecture based on existing code and avoid unnecessary rewrites.
- Keep both APK and EXE as explicit targets from the start. APK-first delivery is allowed, but Windows readiness must be tracked.
- Test each platform independently. Record source SHA, CI/build status, artifact checksums, installation/runtime and user-visible functionality. A build passing is not proof of a finished app.
- Preserve data, security, backups, recovery, existing features and FTF visual standards. Cost-first; no unauthorized spending, destructive changes, merges or releases.
- Use existing/free cloud builders first; Lenovo is optional.

## Acceptance
Every feature reports Android and Windows status separately (implemented, built, installed, verified, blocked). Cross-platform is claimed only after testing both targets. Document unavoidable platform divergence.

## Future project bootstrap
Copy this FTF standard into every new project at creation and include APK/EXE targets in the initial acceptance checklist. Templates and automation must enforce this requirement; repository documentation alone does not automatically propagate to future projects.
