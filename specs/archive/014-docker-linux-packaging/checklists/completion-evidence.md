# Completion evidence

Status: implementation remains active. This checklist traces each requirement
to concrete implementation and evidence while preserving unresolved gates.

| Requirement | Implemented controls | Evidence status |
|---|---|---|
| FR-001 | Exactly two production targets in `packaging/targets.json`; target-aware Docker + scripts | Hosted run [42707740390](https://github.com/fantastic-recoder/isched/actions/runs/42707740390) passed both initial targets (see `us1-validation.md`) |
| FR-002 | Canonical package identity includes role, distro/release, arch, format, version, full SHA | Downloaded-artifact identity/checksum evidence recorded for run [43642096052](https://github.com/fantastic-recoder/isched/actions/runs/43642096052) in `us2-validation.md` |
| FR-003 | Fail-closed build orchestration (`build_local.py`, target Dockerfiles, native validation gates) | Automated failure-path evidence in `us1-failure-validation.md`; final integrated rerun still tracked by T048 |
| FR-004 | Full Release CTest + runtime + SDK verification before staging/export | Hosted pass evidence in `us1-validation.md`; final integrated rerun still tracked by T048 |
| FR-005 | Runtime package install/health/UI/asset checks in clean target-release container | Evidence recorded in `us1-validation.md`; final integrated rerun still tracked by T048 |
| FR-006 | Workflow matrix keeps target outcomes independent (`fail-fast: false`) | Initial controlled failure behavior recorded in `us1-workflow-validation.md`; download-level controlled-failure artifact verification remains pending in T038 |
| FR-007 | Artifact staging/upload pipeline with role-separated outputs and metadata | Hosted successful upload/download evidence for all four role artifacts recorded in `us2-validation.md`; controlled-failure artifact isolation remains pending in T038 |
| FR-008 | Metadata + package checksum + native identity validation for downloadable artifacts | Passing-run verification complete in `us2-validation.md`; controlled-failure run download verification remains pending in T038 |
| FR-009 | Data-driven target-extension support via alternate target fixture and identity snapshots | Implementation/tests in place (`test_target_extension.py`, fixture); real additional-target execution remains pending in T043 (`us3-validation.md`) |
| FR-010 | Native checks and both-role gating before artifact staging/export | Implemented in workflow/scripts; passing-run evidence present, controlled-failure isolation evidence pending in T038 |
| SC-001 | Two initial targets produce both runtime and developer roles | Hosted run 42707740390 evidence in `us1-validation.md` |
| SC-002 | One target failure does not hide other target result | Workflow behavior recorded in `us1-workflow-validation.md`; controlled-failure artifact retrieval/inspection remains pending in T038 |
| SC-003 | Downloadable per-role artifacts with traceable identity | Passing-run download evidence complete in `us2-validation.md` (run 43642096052) |
| SC-004 | Additional target can be tested without mutating production two-target set | Identity snapshot checks pass; real isolated additional-target experiment remains pending in T043 |
| SC-005 | Single contributor selects all four artifacts correctly within 60s each | Pending human timing/selection evidence in `artifact-usability.md` (T039) |

## Pending closeout gates

- T038 controlled-failure hosted artifact retrieval/inspection.
- T039 single-contributor timed artifact-selection evidence.
- T043 real additional-target build/test/package/runtime/SDK experiment.
- T048 final integrated rerun and closeout log at final implementation revision.

## Worktree and test status (2026-12-20)

- Working tree is **dirty** with active closeout evidence/doc updates; do not
  interpret this as archival/merge-ready state.
- Latest recorded full local debug suite evidence:
  `ctest --test-dir cmake-build-debug --output-on-failure` **61/61 pass**
  (documented in `final-validation.md`, 2026-11-14 rerun).
- This document update does not claim that all remaining hosted/human gates
  are complete.

User authorized completing remaining requirements before archive/merge on
2026-11-10. No requirement was waived.
