# SoBa X NTPU — QA Test Evidence

## Scope

This record summarizes local automated testing, Demo build verification, and manual observations on 2026-12-23. It does not certify the production backend or all possible workflows. The exact tested commit SHA was not recorded.

Demo: https://kurfun.github.io/Soba_Demo/  
Setup: [English README](../README_EN.md)

## Local automated tests

Environment: Windows, Node.js v24.18.0, npm 11.16.0, Vitest v5.1.0.

Reproduce from the project directory:

```sh
npm ci
npm test
npm run build:demo
```

| Test file | Passed |
| --- | ---: |
| src/campus/locations.test.ts | 3 |
| src/campus/api.test.ts | 36 |
| src/campus/demoServer.test.ts | 10 |
| src/campus/listingApi.test.ts | 11 |
| **Total** | **60/60** |

All four test files passed (reported duration: 732 ms). The Demo build also succeeded using vue-tsc and Vite v8.3.8 (65 modules transformed; build reported 656 ms). Dependency installation succeeded but npm reported 9 moderate and 1 critical dependency vulnerability; remediation was not verified. These results are from a local run, not a verified CI run.

## Manual observations

| Scenario | Observed result |
| --- | --- |
| Create a valid book listing with an image | Listing created; item appeared in the list |
| Submit a blank title | Error displayed: The title cannot be blank |
| Edit a book listing | Listing updated; new handoff location and notes displayed |
| Search by keyword | Matching listing displayed |
| Filter by category and handoff place | Matching textbook listings displayed |
| Search for a non-matching keyword | No listings match your filters |
| Submit a book request | Request sent; owner view showed a pending request |
| Accept a book request | Request accepted; listing status changed to Given away |
| Lost-and-found claim | Owner view showed a pending claim; item was later shown as Resolved |
| Administrator report handling | Reports page and Listing hidden confirmation observed |
| Narrow mobile viewport | Login, listing, posting form and lost-and-found detail screens displayed |
| Keyboard focus | Visible focus on Back to home and Sign out controls |

## Review checklist

Use Demo accounts and sample data only. Record the actual observed result, date, and any issue in the PR review. Do not enter real passwords or personal information.

- [ ] Create a valid book listing and check it appears; submit a blank title and verify validation.
- [ ] Edit the listing, search for a known title, and try a category/place filter and an unmatched keyword.
- [ ] Submit a book request as one Demo account and review it as the owner; verify the resulting status.
- [ ] Review the lost-and-found claim workflow and verify the resolved status.
- [ ] Review administrator report handling and hiding a listing.
- [ ] Repeat relevant screens at a narrow viewport; report any layout issue.

Related backlog: #1, #2, #3, #4, #5.

## Limitations

The Demo is not evidence of real backend authorization or database persistence. Full mobile interaction, keyboard accessibility, production integration and CI results were not established by these observations. A complete independent review is still pending. The recorded checks do not imply that untested scenarios pass.
