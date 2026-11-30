# Role check, 30 November 2026

All 47 charities were checked, starting from the 31 October data. Nine agents (A to I) read pages with the web fetch tool. The session's fetch limit is 100 pages an hour, shared by all agents, and it ran out partway through. The main session then read the unread charities and the Crisis board in the Claude desktop browser (`findings/J.json`, which takes precedence; `removals.json`). `apply.py` validated and applied the findings. Procedure: `docs/claude-update-playbook.md`.

**Result in `data/orgs` (awaiting approval):** 143 roles, down from 157 (+8 new, -22 removed). 18 roles updated, 72 unchanged, the rest not re-read and kept as published. Tests: 440 passed, 12 skipped. Scratch build: 142 roles shown across 40 charities. Nothing is marked `reviewed_by_human: true`.

## Removed (22)
- **Crisis (12), basis `not_on_board`:** Skylight Welcome, Brent admin, Green Fingers Lead, and the Christmas Driver, Minibus Driver, Advice/Caseworker Support, AV, Chef, Digital/IT, Operations, Sports Facilitator and Wellbeing roles. None of these is in the complete public board list (57 open offers). The list was read twice with two sort orders, and the last page had no next page. **Not confirmed by a direct token lookup:** the token filter returned nothing even for a known token. The Christmas roles may be full rather than withdrawn; either way they cannot be applied for now.
- **St Mungo's (3):** Roma Casework and Cooking Group are gone from both the feed and the listing. Housing First Peer closed on 25 November.
- **Shelter (2):** Winter Bucket Collection and Lived Experience Coordination are no longer on the board.
- **Spitalfields Crypt Trust (3), `not_on_charity_pages`:** Online Shop, Women's Group and Yoga. The volunteering pages now list only the four retail roles, Restoration Station and head office.
- **Solace:** Next Steps Peer Mentor closed on 6 November and has left the feed.
- **Kingston (KCAH):** Wrecking Crew was a one-off on 10 October.

## New (8)
- **C4WS:** Monday Morning and Tuesday Morning winter shelter volunteers, both open.
- **Centrepoint:** Gift in Kind Volunteer (London), open, and Keeping in Touch Volunteer, unknown.
- **KCAH:** Winter Night Shelter, December to March. Its status is unknown: the sign-up form is live, but no page says they are recruiting.
- **Solace:** Refuge Referral Line, closed. Its closing date of 27 November has passed.
- **St Mungo's:** StreetLink London Volunteer, open. Its place is "Farringdon", which `site/locations.py` does not read as London, **so the site will hide it** unless Farringdon is added there.
- **The Connection at St Martin's:** Festive Night Shelter Volunteer, 21 December to 10 January, open.

## Main changes
- **Emmaus Greenwich (6 roles):** minimum age 18, two references and basic DBS are removed. They were org-wide claims, and the role pages do not state them. The 31 October spot-check flagged this, and the browser re-read confirms it. Kitchen keeps a DBS check with no level stated.
- **Emmaus SLC:** Kitchen is now Monday to Saturday 9:30 to 5. Retail Assistant no longer shows an age or references.
- **St Mungo's:**
  - Gardening is now Haringey only, Monday to Friday 10 to 5, with a 6-month commitment.
  - Outreach now includes Ealing, Tower Hamlets and Southwark, so it becomes visible as a London role.
  - **Every St Mungo's role closes on 1 December.**
- **The Connection:** Day Centre is now the festive breakfast/lunch service, open from 21 December to 10 January. Events Support is now unknown.
- **Status changes:**
  - SHP Christmas Day hostel: closed ("All volunteering places for 2026 have now been filled").
  - Glass Door winter shelter: closed ("Our night shelters are currently closed").
- **`who_can_apply`** changes from individual to unknown wherever no page states it. This affects Housing Justice host, Solace counsellor, Emmaus kitchen and van driver, and Connection events.

## Spot-check (`sample1.json`, `verify1.json`)
24 quoted claims were checked against the live pages in a real browser: **0 wrong, 14 exact, 10 weak.** Weak means the quote is on the page but supports the value only loosely: an org-wide age or DBS line, an apply form taken as "open", or a quote cut short. Every quote from the agents passed through the fetch tool's summariser, so this browser check matters.

## Not re-read this week (kept as published)
- **Crisis:** the remaining 18 roles are live on the board, but their details were not re-read.
- **Other pages:**
  - Whitechapel Mission's four challenge pages
  - Connection corporate page
  - Groundswell become-a-volunteer
  - C4WS Wednesday Club and Jobs Club
  - Shelter from the Storm cleaning days
  - four of The Passage's role pages (still on its vacancies list)
  - HandsOn Wrap Up London (the community page lists Wrap Up sorting sessions on 28 November and 5 December)
- **Crisis board offers we hold no record for:**
  - Activities Organiser Volunteer, London (new)
  - Nurse, Pharmacist, Physiotherapist, Podiatrist and Nail Technician (previously decided to sit under existing records)
  - Cheer Point (UK-wide)

## Flags
- Cardboard Citizens' homepage still serves casino spam.
- Upper Room has a new site. Its volunteer form is now at `/support-us/volunteer/` and still says basic DBS. A `volunteer_url` change is suggested but not applied.
- Salvation Army has two London roles (Poplar youth, Enfield & Haringey outreach), neither about homelessness. Not added.
- NLAH's notice is still headed August 2026. All People All Places roles are still "Posted 23 Sept 2025".
- Simon Community's contact page reports a high volume of enquiries.
- The automatic Sunday refresh has not committed anything since 18 October. Check GitHub Actions.

## Approval
Tek approved all changes on 30 November 2026 at 10:05 UTC by choosing "Approve all" on the decision card. That includes the 12 Crisis removals. Afterwards, `reviewed_by_human: true` was set on the 26 records that changed (18 updated, 8 new). `volunteering_roles.csv` was regenerated: 143 rows, sorted by organisation, with roles in file order.
