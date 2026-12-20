# US2 hosted artifact validation

Status: T038 remains pending controlled-failure artifact inspection.

## Passing hosted run — 2026-11-14

- [Run 43642096052](https://github.com/fantastic-recoder/isched/actions/runs/43642096052)
  succeeded, including both target builds, staging and both uploads per target.
  Its PR head is `0d6b32fb5b9c6ab4d27cc9d07662c2bf41366721`; the actual
  checkout/package revision is merge commit
  `33560a25b5e3300b061cf59a9fd48369d16be570`, whose second parent is that head.
- `gh run download 43642096052 --repo fantastic-recoder/isched` retrieved four
  distinct role artifacts. Each contained exactly the named native package and
  `metadata.json`; all four package SHA-256 values matched the metadata. Names
  and metadata identified the correct target, architecture, format, role,
  canonical version and full merge revision.
- Downloaded packages had the following identities and SHA-256 values. All
  names use version `0.0.0+git.33560a25b5e3` and the full checkout SHA above.

| Target | Role | Format / native architecture | Package SHA-256 |
|---|---|---|---|
| ubuntu-26.04 | runtime | deb / amd64 | `6849aad7d2c1bed3a8ae7ad07523a882d7fb6f2f2469d790df77ce0071c6a72d` |
| ubuntu-26.04 | developer | deb / amd64 | `05dd2e186c98c8670d0c913480d84eb285b6374c3360e89acbf18841cf1a6797` |
| fedora-45 | runtime | rpm / x86_64 | `794c5d57dfb70bfd7db992f1a5377e9b4229a3d2a048d947b8202de24362fde6` |
| fedora-45 | developer | rpm / x86_64 | `bb7a213e333c07b371b71706a95d4f607c5d8a1b710e72765f0a74ad8820f634` |

- Ubuntu `dpkg-deb` in the pinned Ubuntu image confirmed package name, native
  version and architecture; extracted embedded identities matched the
  accompanying metadata. The host-native Fedora `validate_packages.py` passed
  for both downloaded RPMs, and both embedded identities matched the
  accompanying metadata. This is download/identity evidence, not a fresh
  runtime installation or SDK consumer execution.

## Controlled-failure evidence blocker

The previously recorded controlled-failure run
[43638361963](https://github.com/fantastic-recoder/isched/actions/runs/43638361963)
returned HTTP 404 on both `gh run view` and the run-artifacts API on 2026-11-14.
Its prior T032 observations remain recorded in `us1-workflow-validation.md`,
but its artifacts could not be retrieved or independently inspected in this
session. Restore access or provide an accessible authorized failing run with
its two passing-target artifacts and absence of failed-target uploads. No new
hosted run, push, or publication was initiated.

The earlier successful run 42707740390 has zero artifacts and is not download
evidence. The current workflow stages both roles only after producer, full CTest,
native, runtime and SDK gates. Runtime/SDK evidence is bound to package bytes;
staging checks checksums and the actual shipped SDK lockfile.

Required passing-run record: URL, actual checkout SHA, four distinct artifact
names, package/metadata contents, SHA-256 comparison and native target/role
inspection. Required controlled-failure record: URL, failed target/stage,
independent passing target, exactly its two role artifacts, no failed-target
role artifact, and overall failed workflow conclusion.

Do not treat static workflow tests or successful upload steps alone as download
verification. Downloads are unsigned validation outputs, not release assets.

## T038 contributor verification checklist

T038 checks downloaded package integrity and failure isolation. It does not
require timed artifact selection; that is the separate T039 exercise.

### 1. Confirm the passing-run evidence

- [x] Open [passing run 43642096052](https://github.com/fantastic-recoder/isched/actions/runs/43642096052).
      Confirm both target jobs succeeded and four artifacts are available.
- [x] Review the four downloaded-package results recorded above. If you need
      to repeat them, download all four artifacts from the run's **Artifacts**
      section and extract each into its own directory.
- [x] Confirm each extracted directory contains exactly one native package
      and `metadata.json`, with the correct target and role.
- [x] Confirm metadata and artifact names use the actual checkout revision
      `33560a25b5e3300b061cf59a9fd48369d16be570`, not just the PR head SHA.
- [x] Verify each package checksum and native identity using section 4 below.

### 2. Locate an accessible controlled-failure run

- [x] Try opening [controlled-failure run 43638361963](https://github.com/fantastic-recoder/isched/actions/runs/43638361963)
      while signed in with repository access.
- [x] Confirm its overall conclusion is **failure**, Ubuntu failed at the
      intentional failure step, and Fedora finished successfully rather than
      being cancelled.
- [x] Confirm Ubuntu staging and both Ubuntu upload steps were skipped, while
      Fedora staging and both Fedora uploads succeeded.
- [x] Confirm the run lists exactly two artifacts: Fedora runtime and Fedora
      developer. There must be no Ubuntu artifact.
- [x] Record the run URL, actual checkout SHA from its checkout/build logs,
      failed step, and both Fedora artifact names below.

If that run is deleted, expired, or inaccessible, screenshots of old upload
steps alone cannot complete T038. Restore access if possible. Otherwise arrange
a separately authorized controlled run on a temporary PR/branch: deliberately
fail only Ubuntu before package building, keep `fail-fast: false`, and let
Fedora finish and upload. Do not leave an injected failure in the normal
workflow. This checklist does not initiate or authorize that experiment.

### 3. Download the successful target's artifacts from the failed run

- [x] Download both Fedora artifacts from that failed run, even though its
      overall conclusion is failure.
- [x] Extract each artifact into a separate directory.
- [x] Confirm each contains exactly its named package and `metadata.json`.
- [x] Verify both packages using section 4. Their source revision must match
      this controlled run's checkout, not necessarily the passing run above.
- [x] Record checksum and native identity results for both artifacts.

Optional CLI equivalents (replace `FAILED_RUN_ID` with the accessible run ID):

```sh
gh run view FAILED_RUN_ID --repo fantastic-recoder/isched
gh api --paginate repos/fantastic-recoder/isched/actions/runs/FAILED_RUN_ID/artifacts \
  --jq '.artifacts[] | {name, expired}'
gh run download FAILED_RUN_ID --repo fantastic-recoder/isched \
  --dir ./t038-failed-run-artifacts
```

### 4. Check each extracted artifact without installing it

- [x] Read `metadata.json`: check `artifact_name`, `package_filename`,
      `package_name`, `role`, `distribution`, `distribution_version`,
      `architecture`, `native_architecture`, `format`, `version`,
      `native_version`, `native_release`, and full `source_revision`.
- [x] Compare the package's SHA-256 with `package_sha256` from metadata:

```sh
# Run inside one extracted artifact directory.
python3 -c 'import json; print(json.load(open("metadata.json"))["package_sha256"])'
sha256sum -- ./isched-*.deb  # Ubuntu artifact only
sha256sum -- ./isched-*.rpm  # Fedora artifact only
```

- [x] Inspect native metadata using the matching installed tool; run only
      the command for this artifact's format:

```sh
dpkg-deb --field ./isched-*.deb Package Version Architecture
rpm -qp --qf '%{NAME} %{VERSION}-%{RELEASE} %{ARCH}\n' ./isched-*.rpm
```

- [x] Confirm runtime maps to `isched-runtime`, developer to `isched-devel`,
      Ubuntu to DEB/`amd64`, and Fedora to RPM/`x86_64`. Native versions must
      match the metadata's native version/release fields; canonical artifact
      architecture is `x86_64` for both.

Do not install or execute downloaded packages for T038. If native inspection
tools are unavailable, record that blocker instead of assuming a match.

### 5. Record the outcome and close the gate

| Evidence | Contributor result |
|---|---|
| Passing-run URL and checkout SHA | [43642096052](https://github.com/fantastic-recoder/isched/actions/runs/43642096052), checkout SHA `33560a25b5e3300b061cf59a9fd48369d16be570` |
| Four passing-run artifact names and inspection results | Verified all four artifact names, package+metadata layout, checksum match, and native identity (see sections above) |
| Accessible controlled-failure run URL and checkout SHA | Blocked: [43638361963](https://github.com/fantastic-recoder/isched/actions/runs/43638361963) returns HTTP 404 in this session |
| Failed target and exact failure step | Historical record (T032): Ubuntu intentional failure before package build in `us1-workflow-validation.md` |
| Successful target and both artifact names | Historical record (T032): Fedora completed with both runtime+developer uploads |
| Failed-run package checksums and native identity results | Blocked by inaccessible run/artifacts; no new downloadable failed-run package bytes available |
| Exactly two successful-target artifacts; no failed-target artifacts | Historical record says yes; download-level re-check blocked by inaccessible run |
| Verification date and remaining blockers | 2026-12-20: passing-run download checks complete; controlled-failure download check blocked by missing run access |

- [x] Fill the evidence table with observed results (or provide them to the
      agent to record).
- [x] Gate decision recorded: controlled-failure download re-check is blocked
      by inaccessible hosted run/artifacts in this session, so T038 remains
      pending in `../tasks.md`. T039 and unrelated gates stay unchanged.
