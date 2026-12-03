# Terminal federation — worklog

Started: 2026-12-03. Direct main commits authorized. Canonical plan: https://github.com/rodverse/rodverse/blob/main/docs/module/federation/TERMINAL_WORKLOG.md.

Status vocabulary: planned, in progress, implemented (not verified), verified, blocked. Each increment records paths, commit links, test commands/results, deployment evidence, remaining risks and next step. Never mark production verified from source alone. No credentials or terminal payloads in logs.

## Local milestones

- [ ] Inventory current terminal and runtime capabilities before extraction.
- [ ] 07: implement isolated runtime transport adapter to Shell terminal contract; preserve embedded shortcut scoping and standalone behavior.
- [ ] Verify isolation, resize, input/output, disconnect, persistence and Safari behavior.
- [ ] 09: remove duplicate UI only after acceptance and rollback proof.

Baseline: docs/federation.md, src/browser/SandboxApp.tsx, runtime/README.md. No code changes or runtime verification. Dependency: canonical steps 03–06.
