# M-Soko configuration items

A configuration item is identified (has an ID and a version), tracked (every
change is recorded in Git) and controlled (changes go through a reviewed
pull request).

Version convention: the first digit changes for major new functionality, the
second for minor additions, the third for bug fixes.

| ID | Item | Location | Type | Version | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | Requirements document | requirements/requirements.md | Document | 0.2 | Product owner |Changed by CR #1 (to be baselined as v0.2-req) |
| CFG-001 | Configuration items list | configuration-items.md | Document | 0.1 | Tech lead | Under control |
| DES-001 | Architecture and screen designs | design/ | Design | not yet created | Tech lead | Planned |
| CODE-001 | Trader Android app | code/trader-app/ | Source code | not yet created | Developer | Planned |
| CODE-002 | Admin web portal | code/admin-portal/ | Source code | not yet created | Developer | Planned |
| CODE-003 | Payments module (M-Pesa) | code/payments/ | Source code | not yet created | Developer | Planned |
| TEST-001 | Test plan and test cases | tests/ | Test | not yet created | Reviewer | Planned |

Only REQ-001 is baselined in v0.1-req. The other items join a baseline when
they are created and approved.