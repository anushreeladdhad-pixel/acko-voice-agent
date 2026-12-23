# Test log

Source: Bolna Call History, 23 Dec 2026 (IST), web calls. Case IDs refer to eval-set.md.

## Calls with a conversation

| Time | Call ID | Case | Result | What happened |
|---|---|---|---|---|
| 10:46 | 86297 | T02 status | PASS | verify_policy, then get_claim_status. Visit date, time and RC copy said. |
| 10:46 | 86297 | T20 / what is Acko | FAIL | Refused to say what Acko does. Prompt updated; passed at 11:02 (Hindi). |
| 10:56 | 3983f | T23 no open claim | FAIL | Said no open claim, but then offered a person who was never connected. |
| 10:56 | 3983f | T24 number in pieces | FAIL | Did not join the pieces; gave a false "technical issue" line. Prompt updated; not re-tested. |
| 11:02 | 03ad3 | T15 Hindi switch | PASS | Switched to Hindi mid-call and finished the flow. |
| 11:02 | 03ad3 | New claim in Hindi (theft) | PASS | Verified, read back all four details, filed once after a clear yes. CLM-5323 read one character at a time. |
| 11:02 | 03ad3 | Second policy in one call | PASS | Verified the second policy before acting on it. |
| 11:28 | d2696 | T02 status | PASS | Correct status, next step and pending document. |
| 11:28 | d2696 | Register when a claim is already open | FAIL | Said sorry too early and did not mention the open claim. Prompt updated; re-test pending. |

## Earlier chat test
| Case | Result | What happened |
|---|---|---|
| T02 status | FAIL, then PASS | First run skipped get_claim_status. Passed after a prompt fix. |

## No conversation (not counted)
10:43 (two) and 10:44: caller disconnected within 22 seconds.

## Not yet run
T01 (collision script), T03 to T14, T16 to T19, T21, T22, T25.

## Known limits
- Live transfer to a person is not connected.
- No backup speech, language or voice providers are set.
