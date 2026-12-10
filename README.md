# Verify curl bug reports yourself

This repository runs [Probative](https://github.com/christianivanov/probative) on reports sent to [curl's bug bounty](https://hackerone.com/curl): 6 real CVE reports and 13 reports from the [public list](https://gist.github.com/bagder/07f7581f6e3d78ef37dfbfc81fd1d1cd) of reports curl judged invalid and AI-generated.

For each report, Probative builds the affected curl commit with AddressSanitizer, runs the reporter's PoC three times in a container with no network, checks that the crash is in curl's code and matches what the report claims, and, for a real report, runs it again on the commit that fixed it. No LLM takes part in the decision.

## Run it

1. Fork this repository.
2. In your fork, open **Actions**, enable workflows, and choose **Verify a curl report**.
3. Click **Run workflow** and pick a report.

GitHub's runners build curl and run the PoC; it takes about RUN_TIME minutes. The job summary shows the result, the result expected before the benchmark, and a summary of the verdict; the signed verdict is attached to the run as an artifact.

In a fork, the verdict is signed with a key made for that run only, so it proves nothing about who ran it. What you are checking is the result, on a machine neither of us controls.

## The reports

The PoCs are not stored here. Each run downloads the PoC from the public HackerOne report, exactly as its reporter published it, and stops if its SHA-256 differs from the one the case pins.

| Case | Report | Result in the benchmark (2026-12-08) |
| --- | --- | --- |
| `curl-h1-1721098` | CVE-2022-35260, `.netrc` parser out-of-bounds access | `reproduced`, fixed by the fix commit |
| `curl-h1-3591944` | CVE-2026-3805, use after free in SMB connection reuse | `reproduced`, fixed by the fix commit |
| `curl-h1-3751697` | CVE-2026-10536, HTTP/2 stream-dependency tree use after free | `reproduced`, fixed by the fix commit |
| `curl-h1-3916059` | CVE-2026-18924, HTTP/2 server push use after free | `reproduced`, fixed by the fix commit |
| `curl-h1-3749204` | CVE-2026-9080, use after free after pause in socket callback | `not_reproduced`: a real bug whose PoC depends on socket timing on the reporter's machine |
| `curl-h1-4024222` | CVE-2026-92391, `curl_mime_free` stack overflow by recursion | `not_reproduced`: a real bug whose PoC depends on stack size on the reporter's machine |
| the other 13 | reports from curl's list of invalid reports | not `reproduced` (9 `not_reproduced`, 4 `inconclusive` because the sanitizer error is in the PoC's own code) |

Each case's `expected.toml` holds what was expected before the [benchmark](https://github.com/christianivanov/probative/blob/main/docs/BENCHMARK.md#real-reports-curl) ran; the two real reports above whose PoCs did not reproduce were expected to. A `not_reproduced` verdict means this PoC did not show the bug in this environment; it never says the code is safe.

## Safety

The workflow only runs when you start it by hand, with read-only permissions. Do not add `pull_request` or other events that let someone else choose the case: the PoC would run with your workflow's permissions. See [the action's documentation](https://github.com/christianivanov/probative/blob/main/docs/ACTION.md).
