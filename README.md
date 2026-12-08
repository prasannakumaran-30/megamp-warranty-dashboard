# Battery Warranty Claims Dashboard

Megamp Industries — Internship Technical Task (Software), Round 1.
**M Prasanna** · RNS Institute of Technology, Bengaluru · December 2026

## Live dashboard

**https://prasannakumaran-30.github.io/megamp-warranty-dashboard/**

The page can also be run by downloading `index.html` and opening it in any
browser — there is no server, no build step and no external library.

## Files

| File | Contents |
|---|---|
| [`index.html`](index.html) | The dashboard. Opens directly in a browser. |
| [`proposal.pdf`](proposal.pdf) | Backend proposal, one page. |
| [`notes.txt`](notes.txt) | What I would add with more time, and the AI tools used. |

## Part 1 — what the dashboard does

- **15 sample claims** held in a single array inside the page.
- **Summary cards** — total claims and the count in each status. The cards are
  also one-click status filters.
- **Claims table** — search by claim number or serial, filter by status.
- **Update a claim** — a button moves a claim to its next stage, and the cards
  and the table update together.

### Stage flow

```
New  ──▶  Inspection  ──┬──▶  Approved
                        └──▶  Rejected
```

A claim at Inspection has two legitimate outcomes, so it gets two buttons
(Approve / Reject) rather than one "next" button that would have to guess the
decision for the staff member. Approved and Rejected are terminal, and those
rows show "Closed".

## How it is built

- The `claims` array is the only source of truth. One `render()` function
  redraws the summary cards and the table from it together, so the two can
  never show different numbers.
- Search and filter state live on a small `ui` object; the filtering itself
  happens in one place, in `visibleClaims()`.
- Click handlers are delegated to the cards container and the table body, so
  re-rendered rows stay live without rebinding anything.
- The allowed transitions are kept as data rather than as if-chains.
- Values are escaped before being written into the table, so the page stays
  safe if the data later comes from an API instead of from inside the file.

## Part 2 — backend proposal

One page, in [`proposal.pdf`](proposal.pdf): Azure with PostgreSQL and a REST
API on App Service, the five tables and their fields, the four staff roles and
what each may do, and a browser → API → database diagram.
