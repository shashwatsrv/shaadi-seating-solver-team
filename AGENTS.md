# AGENTS.md: Shaadi Seating Solver

Guide for coding agents (and humans) working in this repo. Read it before making changes. It records what we are building, the architecture, and the design decisions already made, so nobody re-argues them mid-hackathon.

## What this is
A wedding seating planner for the family member stuck seating 400 guests. It seats everyone, keeps elders out of the draught and feuding relatives apart, and when plans change late it **moves as few people as possible**. That last part is the feature that should win; protect it.

Built for **AWS Winter Hacks** (WeMakeDevs). Rules: https://www.wemakedevs.org/aws/winter/rules

## Hard event constraints
- Build window: **Thu 17 Dec 08:00 to Sun 20 Dec midnight IST**. No project code before the start.
- Repo history must match the event dates: **commit small and often** from the 17th. No giant squashed commits.
- Submission: public repo, YouTube video under 3 min, short writeup (problem, build, where AWS fits, AI tools used).
- Judged on idea and impact, built on AWS, design and usability, execution, demo video. Judges see only the submission, and **AWS must be visible in the video**.
- Public repo: **fake guest names only, never AWS keys or secrets**.

## Rules for agents
- Do not add a `Co-Authored-By` (or any co-author) line to commits unless a human on the team asks for it.
- `CONTEXT.md` is a private, local planning file. Read it if present, never commit or push it (it is listed in `.git/info/exclude`).
- Keep the data contract below stable. Changing it breaks the other people's work: agree first, then update this file in the same commit.
- Solver changes come with tests. Quote only numbers produced by the finished build (not the feasibility test) in the README, writeup or video.
- When something here turns out wrong, fix this file rather than working around it.

## Scope
**Must**
- Load guests from CSV, plus a "sample wedding" button
- Floor plan with doors and heaters, tables coloured by warmth
- Solve and show who sits where, with any compromises listed
- Late RSVP, cancellation or head-count change: re-plan, moved families highlighted
- Anyone who cannot be seated shows in an "unseated" list with the reason
- Deployed public URL

**Should**
- "Why is this family here?" and "Why not table 3?"
- Slider: protect comfort vs move fewer people
- Pin a family to a table
- Keep feuding pairs off adjacent tables too
- Usable on a phone screen

**Stretch** (only once every Must item works)
- Paste a WhatsApp RSVP; Bedrock + Strands Agents fills the form; user confirms
- QR code "find my table" page

**Not building:** logins, event management screens, a native mobile app.

## Architecture
```
React on Amplify Hosting
  -> API Gateway -> Lambda "api" (save data, start solve, poll status)
       -> Step Functions "solve-plan"
            validate -> solve -> diff + explain -> save
       -> DynamoDB (event, tables, families, plan versions)
```
- **Infrastructure as code:** one AWS SAM template in the repo. No click-ops resources.
- **Solver Lambda is a container image**, because OR-Tools is too large for a zip. Give it high memory to get more vCPUs; check the account's limit.
- **Solving is asynchronous.** A solve can take 10 s or more and API Gateway cuts requests at about 30 s, so `POST /solve` starts a Step Functions run and the client polls.
- **Throttle the API**, especially solve: the URL is public with no login, so strangers must not be able to burn credits.

## Data contract
CSV, one row per family:
```
family, size, elders, wheelchairs, sit_with, keep_apart
```
`sit_with` and `keep_apart` hold family names separated by `;`.

```
floor:  { tables: [{id, row, col, seats, wheelchair_spots}], doors: [{row, col}], heaters: [{row, col}] }
family: { name, size, elders, wheelchairs, sit_with: [name], keep_apart: [name], pinned_table? }
plan:   { id, status: "optimal" | "best_found", published, seats: {name: table_id}, unseated: [name],
          compromises: [{name, reason}], moved: [{name, from, to}] }
```

| Call | Does |
|---|---|
| `POST /events` | New event with a random ID |
| `PUT /events/{id}` | Save families and floor plan |
| `POST /events/{id}/solve` | Start a Step Functions run |
| `GET /events/{id}/runs/{run}` | Status, and the plan when done |
| `POST /events/{id}/publish` | Make a plan the baseline |

## Solver (OR-Tools CP-SAT)
Nothing is trained: this is a constraint solver, not ML. It assigns **families, not individual guests** (about 120 units instead of 400), which keeps the model small.

**Flow**
1. Read families, floor plan, rules.
2. Split families bigger than a table; rate each table warm, OK or draughty.
3. One boolean per family per table (about 5,000), plus an "unseated" boolean per family.
4. Add hard rules, then penalties.
5. If a plan has been published, add the moving penalty and pass that plan as the solution hint.
6. Search for the lowest total penalty, **capped at 10 s**.
7. Return seats, unseated, compromises, moves. Publishing makes the plan the new baseline.

**Hard rules**
- Each family at exactly one table, or unseated
- Seats and wheelchair spots within capacity (a wheelchair user counts against both)
- Keep-apart pairs never share a table
- Pinned families stay put

**Penalties (starting weights)**
| Penalty | Weight |
|---|---|
| Unseated | 100000 per person |
| Elder at a draughty table | 1000 per elder |
| Guest moved away from the published plan | 100 per person |
| "Sit together" pair split | 50 |
| Later tuning: elder at an OK table | about 100 per elder, so elders compete for warm tables |

**Warmth** (grid distance in cells):
- draughty: a door within 2 and no heater within 2
- warm: a heater within 2 and no door within 2
- OK: everything else

## Design decisions
| Decision | Why |
|---|---|
| CP-SAT constraint solver, not an LLM or ML model | Seating is a hard-constraint problem; answers must be correct and explainable. |
| Assign families, not guests | Families sit together anyway; ~120 units keeps solves fast. |
| Huge penalty for unseated, not a hard "everyone seated" rule | Always returns a plan; shortages show up in the unseated list with a reason instead of "infeasible". |
| Published plan as baseline + per-person move penalty + solution hint | Late changes move only a handful of people. In the feasibility test a re-plan moved 5 to 11 guests vs 255 to 388 from scratch. |
| 10 s solve cap | Score at 10 s was within about 8% of the score at 20 s; keeps the UI responsive. |
| Explanations are plain code, no LLM | List the rules a table would break and the penalties it would add. Deterministic and honest. |
| UI says "best plan found" unless the solver reports optimal | Honesty: tight cases hit the time limit. |
| Always show compromises and unmet "sit together" wishes | Tight cases leave some elders in the draught and many pairs split; hiding that would mislead. |
| On shortage, say what is short (seats or wheelchair spots) | Gives the planner something to act on. |
| Step Functions between API and solver | Solves outlive API Gateway's ~30 s timeout; the run is also visible on camera for the AWS part of the demo. |
| Fixed-grid floor plan first, drag and drop later | UI is the biggest time sink. |

## Feasibility test (10 Dec, throwaway code, synthetic data, 2 cores)
| Case | First plan | Re-plan for a late family of 6 | Existing guests moved | Moved if re-run from scratch |
|---|---|---|---|---|
| Simple (5 runs) | under 1 s, optimal | under 1 s | 5 to 7 | 255 to 388 |
| Scarce warm tables + 60 "together" pairs (3 runs) | hit 20 s limit | 2 to 7 s | 5 to 11 | 358 to 377 |

- In every tight run no table could take the late family without moving someone: that is the honest "before" for the demo.
- "From scratch" is a weak comparison (nothing tells that solve to keep anyone in place).
- The minimum number of elders in the draught can rise after a late change, so compromises must be shown.
- 24 to 29 of 60 random "together" pairs stayed split: show unmet wishes.

## Build schedule
| Day | Goal | Done when |
|---|---|---|
| Thu 17 | Skeleton deployed end to end, then solver with tests | A button on the live site gets a stub plan back |
| Fri 18 | Real solver in Lambda, DynamoDB, floor plan UI | A 400-guest plan shows on screen |
| Sat 19 | Late changes, diff view, explanations. **Feature freeze 22:00** | Full demo story works on the live site; rough backup video recorded |
| Sun 20 | Fixes, README, writeup, video | Video by 16:00, submitted by 20:00 |

Deploy an empty app end to end before building features. If core late-change re-planning is not working by Sat 22:00, cut extras and fix the core.

**Team split (3 people):** one on solver + Step Functions, one on frontend, one on infra, data and video.

## Demo video (aim for 2:45)
| Time | Show |
|---|---|
| 0:00 | Hook: six more are coming, no table has room, press re-plan, only a few move |
| 0:15 | Who it is for: 400 guests, December, two feuding uncles |
| 0:35 | Load guests; floor plan warmth map |
| 0:55 | Solve: elders warm, wheelchairs placed, uncles apart |
| 1:30 | Late changes in detail: who moved, why, what was compromised |
| 2:20 | AWS: Step Functions run, Lambda, DynamoDB, Amplify |

## Risks
- More soft rules slow the solver: keep the time cap, limit "together" pairs.
- Container Lambda trouble: deploy it on day 1 or 2, not day 3.
- Cold start on camera: run one solve just before recording.
- UI eats the time: fixed grid first.
- Public repo leaks: fake names only, no keys.
