# AES adoption — Win2Lin

**Profile:** Advanced  
**AES contract:** 1.0.0  
**AOC runtime:** Not enabled by this adoption.

## Purpose and precedence

AES adds a common task, handoff, verification, and risk vocabulary. It does not replace Win2Lin's privacy and data-safety rules. The authority order is:

1. Owner's explicit instructions for the exact machine, target, and operation.
2. `SECURITY.md` and the credential/data exclusions.
3. `CONTRIBUTING.md` and its safe-default requirements.
4. `VISION.md` and `ROADMAP.md`.
5. `AGENTS.md` and `.aes/manifest.yml`.
6. Generic AES/AOC guidance.

The stricter local rule always wins.

## Task contract

Every task must specify platform, exact source/target paths, allowed data classes, excluded data classes, acceptance criteria, risk, dependencies, and verification. Use one task at a time and an isolated workspace. Path reservations do not enforce OS isolation.

## Data and operation gates

- Browser passwords, cookies, sessions, DPAPI secrets, private keys, tokens, and OS-protected credential stores are never migrated.
- Export bundles and manifests can contain personal data. Use synthetic fixtures; do not upload them or include them in commits.
- Inventory and dry-run/preview come before real copy or restore.
- Real export, restore, package installation, system configuration writes, deletion, network upload, and release require explicit owner approval for the exact operation.
- Preserve no-clobber behavior, source integrity, and recoverability.
- Do not mutate immutable, transactional, declarative, or managed Linux systems.
- Never use the owner's real home directory or real export bundle in tests.

## Integration status

This adoption adds policy and task metadata only. It does not install MCP, enable multi-agent execution, add telemetry, or change export/restore behavior. CI must pass on the exact PR head before merge. Any later runtime change must include focused safety tests and independent review.
