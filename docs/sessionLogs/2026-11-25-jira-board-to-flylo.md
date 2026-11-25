# Session Log: Point the finance Jira board at Flylo Air

- **Date:** 2026-11-25
- **Author:** agent
- **Related PR / branch:** uncommitted
- **Issue / ticket:** JS board 13

## Problem / goal

The repo skill still named the JOSH project on a different Atlassian site. The working Flylo board for this app is Josh's Space (JS), which was empty. Copy the JOSH board's issues onto JS and make JS the default board for this repo.

## Approach

Read all 20 issues in project JOSH on fe-anysphere-demo, created matching issues in Flylo project JS, then rewrote `.cursor/skills/jira-fin-board/SKILL.md` so later Jira work uses Flylo.

## Alternatives considered

| Option | Why not chosen |
| --- | --- |
| Leave issues only on JOSH and change the skill URL | The Flylo board would stay empty, which misses the request to recreate the items. |
| Keep using fe-anysphere-demo as the skill default | The user asked the skill to point at the Flylo project. |

## Key decisions & tradeoffs

- **Decision:** Copy summary, description, priority, parent, and status, and record the source key in the description. — **Tradeoff:** New keys are not 1:1 with JOSH numbers because creation order differed.
- **Decision:** Map Feature to Story with label `feature`. — **Tradeoff:** JS has no Feature type.
- **Decision:** Map In Review to In Progress plus label `in-review`. — **Tradeoff:** JS has no In Review status. JOSH-2 is JS-3.
- **Decision:** Leave issues unassigned. — **Tradeoff:** Josh Jones and the Cursor app user from the source site are not assignable on JS.
- **Decision:** Parent JOSH-4 and JOSH-5 under the copied epic. — **Tradeoff:** Those are JS-5 and JS-6, both children of JS-1.
- **Decision:** On rebase, keep the Flylo JS target and keep the Figma citation notes that had just landed on main. — **Tradeoff:** JOSH-only details from that commit (Feature type, In Review, the JOS warning) do not apply to JS.

## Follow-ups / known gaps

- [ ] Assignees were not copied.
- [ ] Source JOSH issues were left in place on fe-anysphere-demo.
