# Repository instructions for AI agents

Win2Lin handles real user files and system configuration. Data safety and privacy take priority over convenience.

## Mandatory startup

1. Read `README.md`, `SECURITY.md`, and `CONTRIBUTING.md`.
2. Read `VISION.md`, `ROADMAP.md`, and `.aes/manifest.yml`.
3. Read the task-specific scripts, tests, and platform constraints before editing.
4. State the exact allowed paths, data class, platform, and verification plan.
5. Use one task at a time and an isolated workspace.

## Non-negotiable data boundaries

- Never collect, copy, export, restore, log, or infer browser passwords, cookies, session data, DPAPI secrets, private keys, tokens, or OS-protected credentials.
- Never upload export bundles or personal data. Do not add telemetry or background network activity.
- Treat export bundles, manifests, logs, paths, and screenshots as sensitive personal data. Use synthetic fixtures only.
- Preserve inventory and dry-run/preview modes. Never perform a real export, copy, restore, package installation, or system configuration write unless the owner explicitly requests that exact operation and confirms the target.
- Do not delete or overwrite original user data. Preserve no-clobber and recoverability behavior.
- Do not mutate immutable, transactional, declarative, or managed Linux systems. Detect and explain; do not bypass.
- Never run tests against the owner's actual home directory or export folder. Use isolated temporary fixtures.

## Change control

- Treat `scripts/**`, `Win2Lin.bat`, `modules/**`, `rust/**`, `tests/**`, `.github/workflows/**`, `data/**`, `packaging/**`, `templates/**`, and `SECURITY.md` as protected paths.
- Changes to export/restore semantics, path selection, credential exclusions, package installation, or system writes require explicit owner approval and focused tests.
- Keep `main` releasable. Use short-lived branches and PRs for shared or safety-relevant changes.
- Require CI and independent review for changes that can affect user data or system state.
- Do not add dependencies, paid services, network access, or credentials without approval.
- Record exact checks, skipped platform tests, and unverified claims. Update the handoff/project docs after meaningful changes.

## Coordination limits

AES/AOC metadata does not grant filesystem, OS, package-manager, or provider permissions. Path reservations are advisory, not a sandbox. Do not commit local MCP configuration, user data, export bundles, or machine-specific paths.
