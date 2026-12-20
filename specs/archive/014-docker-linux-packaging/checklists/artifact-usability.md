# Contributor artifact selection (SC-005)

Status: pending actual contributor measurements. Passing-run artifacts are
available, but no contributor selections or timings were supplied in this
session; the agent cannot substitute its own selections.

One contributor must use only the workflow run's visible artifact metadata.
For each requested combination, start a timer, locate/select the artifact,
and record its visible name, distribution, release, architecture, format,
role and elapsed seconds. All four selections must be correct and each take
no more than 60 seconds. Automated identity/checksum tests do not satisfy this.

| Requested combination | Selected visible artifact name | Identified dimensions | Seconds | Correct |
|---|---|---|---|---|
| Ubuntu 26.04 runtime | pending | pending | pending | pending |
| Ubuntu 26.04 developer | pending | pending | pending | pending |
| Fedora 45 runtime | pending | pending | pending | pending |
| Fedora 45 developer | pending | pending | pending | pending |

Passing run URL: https://github.com/fantastic-recoder/isched/actions/runs/43642096052
Do not pre-fill outcomes or derive human timing from agent/tool execution.
