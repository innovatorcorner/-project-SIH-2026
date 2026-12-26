# Contributing Guide

This repository is both a software project and an engineering record. Every contribution should be traceable, reviewable and technically accurate.

## Before changing files
- Review the relevant requirement, architecture and interface documents.
- Open an issue for a new feature, defect, engineering change or safety concern.
- Identify impacts on hardware, firmware, host software, measurement, protection and test evidence.
- Do not overwrite original measurement evidence or silently replace released design revisions.

## Branch naming
Use focused branches such as `docs/<topic>`, `firmware/<topic>`, `software/<topic>`, `hardware/<topic>`, `verification/<topic>` or `fix/<issue>-<summary>`.

## Commit messages
Prefer clear, scoped messages:
- `docs: add system architecture baseline`
- `firmware: add STM32 acquisition module`
- `hardware: add controller interface drawing`
- `test: record interface verification`
- `fix: correct report timestamp handling`

Keep unrelated changes in separate commits.

## Engineering artifact metadata
Where applicable, each drawing, procedure and report should include document ID, revision, title, owner, date, tool/version, units, assumptions, requirement references, review status and change history. Use names like `CTRL-IF-SCH-001_revA.pdf`, not `final_latest_v2.pdf`.

## Pull request checklist
A PR should describe what changed, why it changed, linked issue/requirement IDs, affected interfaces, verification actually performed, results/evidence, risks and known limitations. Update BOM, drawings and traceability when affected.

## Review requirements
Safety-related changes to electrical topology, measurement, protection, interlocks, enclosures or operating procedures require competent engineering review before implementation/use. A code review or documentation review is not an electrical safety approval. Do not label a feature tested, verified or compliant without evidence.

## Large files
Use Git LFS for large CAD, video or binary artifacts if enabled. Keep native editable sources and reviewed exports where possible. Do not commit build output, caches, duplicate exports or generated logs.

## Secrets
Never commit credentials, access tokens, private keys, Wi-Fi passwords or personal data. Follow [SECURITY.md](SECURITY.md) if a secret is exposed.
