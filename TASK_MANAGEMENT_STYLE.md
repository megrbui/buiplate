# Linear Operating Guide

**Set up Linear as described in Part 1, run it on a two-week cycle-and-kanban rhythm in Part 2, and let each person or agent act within the roles in Part 3.** Commit 60% of capacity to the current cycle, spend 20% refining the next and keep 20% open. Uncommitted work stays out of cycles.

## Philosophy: let it go

**If it's important, it will naturally resurface. We don't need to remember everything.**

- Inactive, unprioritized tickets are allowed to quietly disappear through auto-close.
- We don't bump, comment on or edit a ticket just to keep it alive.
- When something matters again, we reopen it or capture it fresh, without guilt.

| Part | Answers | Read it if you |
|---|---|---|
| [1. Set up](#part-1-set-up-a-new-workspace) | How is Linear configured? | Administer the workspace |
| [2. Operate](#part-2-operate-the-system) | How does work move? | Plan or do work |
| [3. Collaborate](#part-3-roles-and-agents) | Who may do what? | Request work, lead it or are an agent |
| [Reference](#reference-defaults-to-tune) | Which numbers can we tune? | Maintain this guide |

## Part 1: Set up a new workspace

Configure in this order, because later settings depend on earlier ones. Menu names can differ slightly by plan and Linear version.

### 1.1 Workspace and team

1. Create the workspace, then one team. Add teams only when a group needs its own workflow and cycles.
2. In **Team settings > General**, set the team name, identifier and time zone.
3. Invite members. Give admin rights only to those who maintain settings.

### 1.2 Estimates

In **Team settings > Estimates**, turn estimates on and choose **Fibonacci**.

**An estimate measures complexity, including unknowns. It is not a time commitment.** A long but well-understood task can score low; a quick but uncertain one can score high.

| Points | Complexity | Unknowns |
|---|---|---|
| 1 | Straightforward | None |
| 2 | Simple | Minor, with an obvious way to resolve them |
| 3 | Moderate | Some, resolvable while doing the work |
| 5 | Complex | Several, but the approach is understood |
| 8 or more | Too complex or uncertain to commit | Run a spike or split it first |

**The estimate covers the whole lifecycle from In Progress to Done**, not just the path to In Review. Include:

- Doing the work
- Review and feedback
- Changes requested and re-review
- Testing and verification
- Whatever delivery needs, such as release, migration or documentation

When estimating, consider moving parts, dependencies, novelty and risk across all of those stages. Never convert points into hours or deadlines. Time limits belong in due dates or a spike's timebox.

### 1.3 Issue statuses

In **Team settings > Statuses**, create these. Paste the meaning into each status description.

| Category | Status | Meaning |
|---|---|---|
| Backlog | **Needs More Information** (make default) | Accepted, but scope or outcome isn't well defined |
| Backlog | **Backlog** | Well defined: clear scope and outcome, not committed |
| Unstarted | **Todo** | Committed and ready to start |
| Unstarted | **Kanban** | Approved to pull when there's spare capacity; no cycle, not committed |
| Started | **In Progress** | Actively being worked |
| Started | **In Review** | Waiting for review or feedback |
| Completed | **Done** | Outcome delivered |
| Canceled | **Canceled** | Won't do in the next 3 months, declined with a reason, or faded through auto-close |
| Duplicate | **Duplicate** | Tracked in another issue (built in) |

**Keep an issue open only if we might do it in the next 3 months.** This matches the auto-close period. Otherwise cancel it; if it matters later, it will resurface.

In **Team settings > Issues > Rules**:

| Rule | Value |
|---|---|
| Auto-close inactive issues | On, after 3 months (or the nearest option) |
| Auto-close status | Canceled |
| Auto-archive closed issues | After 3 months (or the nearest option) |

Leave parent and sub-issue auto-close off.

Linear delays or prevents auto-close for issues in an active cycle or unfinished project, with a future due date, with an active SLA or with sub-issues that can't yet close. So **add a due date only when it is real**, and expect project proposals to stay open while their project is unfinished. The project lead cancels the ones that no longer qualify.

### 1.4 Triage

**Triage is for unplanned issues only.**

1. In **Team settings > Triage**, turn Triage on.
2. Require a priority before an issue leaves Triage. Set one on planned issues at creation too.
3. Name a triage owner and rotate weekly. Automated rotation and triage rules need a Business or Enterprise plan; otherwise rotate by calendar.

Issues from integrations and non-members enter Triage automatically. **Team members create unplanned issues from the Triage view** (press G, then T) so they get reviewed too. **Planned issues are created directly in their status**, from the project or board, and skip Triage.

### 1.5 Cycles

In **Team settings > Cycles**:

| Setting | Value |
|---|---|
| Cycles | On |
| Duration | 2 weeks |
| Start day | Monday |
| Cooldown | None |
| Upcoming cycles | 3 |
| Auto-add started issues | On, so all work in progress is in a cycle |
| Auto-add completed issues | On, so finished work is visible |

### 1.6 Labels

Create these as issue labels, with the description shown.

| Label | Group | Apply when |
|---|---|---|
| Feature | Issue Type | Adding or extending functionality |
| Bug | Issue Type | Existing behavior is wrong or unexpected |
| Chore | Issue Type | Necessary upkeep |
| Spike | Issue Type | Timeboxed research to remove unknowns |
| One label per active KPI | KPI | The issue strongly moves that KPI |

Make **Issue Type** and **KPI** label groups. **Labels never duplicate a built-in field or relationship:** status, priority, estimate, due date, blocking, related and duplicate each have their own home.

**KPI group rules**

- Name each label after a real active KPI, for example **Activation** or **Retention** (examples only; use yours).
- Write the KPI's definition and target in the label description.
- Pick the one KPI the issue moves most. Note secondary KPIs in the description.
- Apply a label only for a strong link; leave the group empty otherwise.
- When a KPI is no longer active, archive its label to keep the history.

Hard deadlines use the **due date** field, not a label.

Under **Settings > Projects > Labels**, create a **Project Type** group with **Feature** and **Infrastructure**.

### 1.7 Initiatives and projects

1. Turn on initiatives in **Settings > Initiatives**.
2. In **Settings > Projects > Statuses**, confirm these: **Backlog, Planned, In Progress, Completed, Canceled**.
3. Set project and initiative update reminders to every two weeks.

### 1.8 Templates

Create these in **Team settings > Templates**. Make **Request** the default for non-members.

**Request**

```markdown
## Problem
What is wrong or needed, and for whom?

## Business value
KPI, customer or business impact.

## Timing
Real deadline, if any, and what happens if it waits.

## Done looks like
- 
```

**Feature or Chore**

```markdown
## Outcome
## In scope
## Out of scope
## Done looks like
- [ ] 
## Open questions
```

**Bug**

```markdown
## What happened
## What should happen
## Steps to reproduce
## Who is affected
## Done looks like
```

**Spike**

```markdown
## Question to answer
## Timebox
## Expected output
```

**Project** (project template)

```markdown
## Outcome
## KPI or reason
## In scope
## Out of scope
## Milestones
## Done looks like
## Risks
```

### 1.9 Saved views

| View | Filter | Used for |
|---|---|---|
| Current board | Active cycle; board grouped by status | Daily work |
| Next cycle | Upcoming cycle +1 | Refinement |
| Needs information | Status is Needs More Information | Refinement |
| Deadlines | Backlog or Needs More Information; due within 2 months | Shortlisting |
| Well defined | Status is Backlog | Shortlisting |
| Straightforward | Backlog; estimate is 1 | Shortlisting |
| KPI work | Backlog or Needs More Information; any label in the KPI group; grouped by label | Shortlisting by KPI |
| Blocked | Open issues with a **blocked by** relation | Unblocking |
| Kanban | Status is Kanban; ordered by priority, due date shown | Pulling spare-capacity work |
| Needs cleanup | Todo, In Progress or In Review with no cycle, or Kanban with a cycle | Hygiene |

### 1.10 Connect agents

1. Connect the agent to Linear's MCP server at `https://mcp.linear.app/mcp`, or `https://mcp.linear.app/mcp/readonly` for read-only agents.
2. Limit the connection to the teams the agent needs.
3. Paste the [agent instructions](#35-agent-instructions-paste-into-linear) into the team's agent guidance (**Team settings > Agents > Additional guidance**).
4. Give the agent this guide as well, since not every agent receives Linear's guidance.

Agents follow this guide for day-to-day work. A human admin makes settings changes.

### 1.11 Verify the setup

Create a test issue and confirm each result:

- [ ] Created from the Triage view, it lands in Triage and stays out of normal views.
- [ ] A planned test issue created in a project with status Backlog skips Triage (cancel it afterward).
- [ ] Accepting it requires a priority and moves it to Needs More Information.
- [ ] Once scope and outcome are filled in, it can move to Backlog.
- [ ] It accepts an estimate, a type label, and a KPI label together.
- [ ] Marking it **blocked by** another issue shows the relation and lists it in the Blocked view.
- [ ] Three upcoming cycles exist, each two weeks long.
- [ ] Added to the current cycle and set to Todo, it appears on the Current board.
- [ ] It moves through In Progress and In Review to Done.
- [ ] A second test issue set to Kanban has no cycle, appears in the Kanban view and joins the current cycle when moved to In Progress (cancel it afterward).
- [ ] Auto-close and auto-archive show the values from section 1.3.
- [ ] An agent can read it and add a comment.

Then cancel the test issue with the reason "Setup test".

## Part 2: Operate the system

Work flows from **why** (initiative) to **what** (project and issue) to **when** (cycle) to **where it stands** (status).

### 2.1 What each part of Linear is for

| Object | Question | Use it for | Required before it's active |
|---|---|---|---|
| Initiative | Why? | A strategic goal spanning projects | Purpose, KPI, owner, target date |
| Project | What outcome? | Finite work needing several issues | Lead, scope, done definition, initiative if one applies, target date |
| Issue | What task? | One clear outcome | Title, description, type, priority |
| Cycle | When? | Near-term commitment | Ready issues within capacity |
| Status | Where is it? | Current state of the work | Must match reality |
| Label | What kind? | Filtering and shortlisting | A written definition |

### 2.2 Initiatives

| Status | Use when |
|---|---|
| Proposed | Under consideration |
| Planned | We intend to pursue it |
| Active | Work is under way |
| Completed | The goal or KPI target is met |
| Canceled | We stopped pursuing it, or won't pursue it in the next 3 months, with a reason |

- Search before creating, to avoid duplicates.
- Record the active KPI, its baseline and its target in the description, using the same name as its KPI label.
- The owner posts an update every cycle: **On track, At risk or Off track**, what changed and what's next.

### 2.3 Projects

| Status | Use when |
|---|---|
| Backlog | Worth remembering, not committed |
| Planned | We intend to do it; scope may still change |
| In Progress | At least one issue is in a committed cycle |
| Completed | Done definition is met |
| Canceled | Won't be finished, or won't be done in the next 3 months, with a reason |

- Add issues with **Shift P** any time. They sit in the Backlog category as proposals: Needs More Information or Backlog, depending on definition. Once we plan to do one, move it to an Unstarted status: **Todo** (with the current cycle) or **Kanban**. Each issue belongs to at most one project.
- An unfinished project holds its proposals open, so the lead cancels any we won't do in the next 3 months as part of the cycle update.
- Cancel a Backlog project that has had no activity for 3 months. This also stops it from holding its issues open.
- Use milestones for meaningful stages.
- A project can span cycles; assign only ready or planned issues to each.
- The lead posts a health update every cycle.

### 2.4 Issues

- **Title:** start with a verb and name the outcome.
- **Owner:** one assignee for every committed issue.
- **Links:** use parent and sub-issues to break down work, and mark blocking, related and duplicate issues.

**Priority measures business value only.** It doesn't say when work will happen.

| Priority | Business value |
|---|---|
| Urgent (read as "Critical") | Essential to the business: core revenue, customers, trust or ability to operate |
| High | Substantial, clear contribution to an active KPI or business goal |
| Medium | Meaningful but limited or indirect value |
| Low | Minor value |
| No priority | Value not yet assessed; only while in Triage |

| Question | Field that answers it |
|---|---|
| How much is it worth? | Priority |
| How complex and uncertain is it? | Estimate |
| When must it be done? | Due date |
| When do we plan to do it? | Cycle |
| Where does it stand? | Status |

Changing a deadline or cycle never changes priority. Reassess priority only when business value changes.

### 2.5 Intake and triage

**Unplanned issues go through Triage; planned issues go straight to the status that matches them.** Planned means it's added deliberately as part of a project or cycle planning, including a project proposal we haven't committed to.

| Planned issue | Create it in | Also set |
|---|---|---|
| Still needs definition | Needs More Information | Priority, type, project if any |
| Well defined, not committed | Backlog | Priority, type, project if any |
| Committed to the current cycle | Todo | Everything in the ready definition, plus the current cycle |

Search for duplicates before creating either kind. New requests, bug reports and interruptions are unplanned, even when they relate to an in-progress project.

**The triage owner clears Triage every working day.**

1. Search for duplicates, including closed and archived issues. If one has resurfaced, reopen it where possible and link the new report.
2. Ask: What problem, for whom? What if it waits or never happens? Are we the right owner? What's missing?
3. Choose one outcome:

| Decision | Action |
|---|---|
| Accept | Set priority and type, plus any KPI label, and an estimate if complexity is already clear. It lands in Needs More Information; move it to Backlog if well defined |
| Interrupt (can't wait for the next cycle) | Accept, set priority by value, assign, add to the current cycle, set Todo and rebalance |
| Can't yet decide whether to accept | Comment with the question; keep in Triage or snooze |
| Worth accepting, but not well defined | Accept, leave in Needs More Information and comment with what's missing |
| Duplicate | Mark duplicate and link the original |
| Decline, including good ideas we won't do in the next 3 months | Cancel with a reason |

### 2.6 Choosing from the Backlog

**Shortlist a ticket that shows at least one signal; look hardest at tickets with several.**

| Signal | Test | Where to see it |
|---|---|---|
| Hard deadline | Fixed date within 2 months | Due date |
| Well defined | Scope and outcome are clear | Status **Backlog** |
| KPI | Strongly moves an active KPI | Label from the **KPI** group |
| Straightforward | Extremely simple, no unknowns | Estimate of 1 |
| Customer demand | 5 or more related requests or bug reports in 90 days | Related and duplicate relations on the main issue |

Consolidate related reports under one issue by marking duplicates or relating them. Add missing KPI labels only to tickets you shortlist, because any edit restarts the auto-close clock. Then challenge the shortlist:

- Would I still add this if it arrived today?
- What changed since it was captured?
- Is it important, or just easy or interesting?
- If it keeps being avoided, is it unclear, too big or no longer worthwhile?
- What must be postponed to make room?

### 2.7 Cycle planning

**Certainty falls as the horizon grows.**

| Horizon | Commitment | Cycle? | Status |
|---|---|---|---|
| Current | Committed, defined and scoped | Yes | Todo or later |
| Next (+1) | Exploratory: we plan to do it, scope open | Yes | Needs More Information or Backlog |
| +2 and +3 | Directional: likely goals and deadlines only | Yes, sparingly | Needs More Information or Backlog |
| Approved to pull | Not committed; start when there's spare capacity | No, until started | Kanban |
| Everything else | Uncommitted | No | Needs More Information or Backlog |

| Capacity | Use |
|---|---|
| 60% | Committed issues in the current cycle |
| 20% | Refining the next cycle |
| 20% | Interruptions, bugs and surprises |

**Calculate capacity.** Point capacity is the team's observed throughput of complexity, not a count of hours. After three cycles, average the points that reached Done; work still in progress or review earns none toward that average. Until then, start with 8 points per full-time person as a rough guess, and adjust for absences. Commit up to 60% of that figure: for a 20-point average, 12 points. The 20% for refinement and 20% for surprises are reserved working room, which you protect without converting points into time.

**An issue is ready to commit when it is in Backlog or Kanban and has** a clear outcome, defined scope, a done definition, an assignee, an estimate of 5 or less, a priority and no open blockers.

**Plan on the last working day of the cycle:**

1. Review unfinished issues. Recommit what still matters; for the rest, remove the cycle and set Backlog (or Needs More Information if the definition no longer holds) before the cycle ends, or Linear rolls them forward.
2. Review the next cycle's issues against the ready definition.
3. Choose one to three main goals. Each must be checkable by someone else; know which one comes first.
4. Commit ready issues up to 60%, including rollovers: assign the cycle and set Todo.
5. Move unready issues to a later cycle or remove the cycle.
6. Refill the Kanban lane with approved issues, and return any you no longer approve to Backlog.
7. Sketch the next cycle and note likely goals or deadlines in +2 and +3.
8. Write the goals in the cycle description.

To assign a cycle, open an issue or select several, press **Cmd/Ctrl K** and choose the cycle action.

**During the cycle:** spend the 20% refinement time clarifying outcomes, running spikes, splitting and estimating next-cycle issues. At midpoint, check goals, blockers and buffer.

### 2.8 Doing the work

1. **Pull** from your Todo issues: agreed interruptions first, then cycle goals, then the rest. When no Todo issue is workable, pull from **Kanban**. Within each group, weigh due dates for timing and priority for value.
2. **Start:** move it to In Progress. Keep no more than 3–4 per person. An issue with no cycle joins the current cycle automatically; if it sits in a future cycle, move it to the current one.
3. **Review:** move it to In Review and name the reviewer.
4. **Finish:** move it to Done only when the whole estimated lifecycle is complete, and link or describe the result.

```mermaid
stateDiagram-v2
    state "In Progress" as Progress
    state "In Review" as Review
    [*] --> Triage: unplanned
    [*] --> Backlog: planned
    [*] --> Todo: planned and committed
    state "Needs More Information" as Info
    Triage --> Info
    [*] --> Info: planned, needs definition
    Info --> Backlog
    Backlog --> Info
    Backlog --> Todo
    Backlog --> Kanban
    Kanban --> Backlog
    Kanban --> Todo
    Kanban --> Progress
    Todo --> Progress
    Progress --> Todo
    Progress --> Review
    Review --> Progress
    Review --> Done
    Progress --> Done
    Done --> Todo
```

| From | To | When |
|---|---|---|
| New planned issue | Needs More Information, Backlog or Todo | Created directly, by readiness and commitment |
| Triage | Needs More Information | Unplanned issue accepted |
| Needs More Information | Backlog | Scope and outcome are well defined |
| Backlog | Needs More Information | Definition is no longer clear |
| Backlog | Todo | Ready and committed to the current cycle |
| Backlog | Kanban | Lead approves it for pulling |
| Kanban | In Progress | Pulled with spare capacity |
| Kanban | Todo | Committed to the current cycle |
| Kanban | Backlog | No longer approved |
| Todo | In Progress | Work begins |
| In Progress | Todo | Paused to make room |
| In Progress | In Review | Ready for feedback |
| In Progress | Done | Delivered and no review needed |
| In Review | In Progress | Changes requested |
| In Review | Done | Approved and delivered |
| Done | Todo | Reopened and added to the current cycle |
| Todo | Backlog | Removed from the cycle |
| Triage or any open status | Canceled or Duplicate | Won't do in the next 3 months, not needed, or tracked elsewhere |
| Needs More Information or Backlog | Canceled (automatic) | Inactive for the auto-close period |
| Canceled | Needs More Information or Backlog | It resurfaced and matters again |

**Kanban: the approved pull lane**

- **Entry:** the lead approves issues from Backlog. Each needs a clear outcome, defined scope, a done definition, a priority, an estimate of 5 or less and no open blockers.
- **Pulling:** when your Todo has nothing workable, assign yourself a Kanban issue and move it to In Progress. No further approval is needed.
- **Backlog:** don't start work straight from it. If Kanban is empty, ask the lead to approve more.
- **Cycle:** Kanban issues have no cycle until started, then join the current one. Unfinished ones roll over like other cycle work.

**Unplanned starts add scope.** All of them draw on spare capacity. A Kanban pull never displaces committed work, so it needs no trade. For other unplanned work, the interruption rules below apply once the 20% buffer is spent.

**Blocked:** use Linear's built-in relation, not a label or status.

- Keep the current status and mark the issue **blocked by** the other issue (press M, then B).
- If the blocker is a person, decision or outside party with no issue, create one for that dependency and link it.
- Comment with what's needed, from whom and when you'll follow up.
- When the blocking issue is resolved, Linear moves the relation to Related.
- Blocked work in progress still counts toward the limit.

**Interruptions:** work that can't wait for the next cycle, such as active harm or a deadline that falls before then. The lead decides. It doesn't automatically raise priority. Use the 20% buffer. Once it's spent, move equal or greater points out of the cycle and record the trade in a comment.

### 2.9 Rhythm

| When | Action | Who |
|---|---|---|
| Daily | Clear Triage; update statuses; follow up on blockers | Triage owner; contributors |
| Throughout | Refine the next cycle | Lead and contributors |
| Midpoint | Check goals and buffer | Lead |
| Cycle end | Summarize, plan, refill Kanban, post project and initiative updates | Lead and owners |
| Monthly | Review labels, KPIs and idle Backlog projects. Don't hand-prune issues outside projects | Lead |

**Cycle summary format:** goals and whether each was met; what shipped; what moved and why; risks; next goals.

## Part 3: Roles and agents

Every committed item has one accountable human, and agents act within explicit limits.

### 3.1 Requesters

Submit unplanned requests through Triage with the problem, who it affects, its business value, any real deadline and what done looks like. If it can't wait for the next cycle, also message the lead and say what happens if it waits.

### 3.2 Contributors

Keep your statuses current, respect the limit, record decisions in comments and raise blockers early.

### 3.3 Triage owner and lead

| Role | Accountable for |
|---|---|
| Triage owner | Daily intake decisions and escalating possible interruptions |
| Lead | Capacity, goals, cycle scope, priorities and tradeoffs |
| Project lead or initiative owner | Definition and health updates |
| Workspace admin | Settings, labels, templates and access |

### 3.4 Agent permissions

| Level | Actions |
|---|---|
| Go ahead | Read; search; create unplanned issues in Triage; add type and existing KPI labels, relations (blocked by, blocking, related) and comments; update statuses to match clear evidence on issues already in the current cycle, including starting a Kanban issue when work has begun; draft updates and summaries |
| Ask first | Delete, cancel or mark duplicate; create planned issues outside Triage; change priority, due date, estimate or assignee; add or remove cycle scope, including moves into or out of Todo and starting an issue that is neither in the current cycle nor in Kanban; moving issues into or out of Kanban other than starting them; create projects, initiatives or labels; publish project or initiative updates |
| Never | Change workspace or team settings; mark work Done without evidence; invent requirements, deadlines or KPI links |

An explicit instruction from the accountable human counts as permission for that specific action.

### 3.5 Agent instructions (paste into Linear)

```markdown
# Operating rules

1. Read the issue, its comments, relations, project and cycle before acting.
2. Search for duplicates before creating, using the matching template. Create unplanned issues in Triage.
   Planned issues (from work already decided, such as a project breakdown) go directly into
   Needs More Information, Backlog or Todo (with the current cycle).
3. Statuses: Needs More Information = accepted but not well defined. Backlog = well defined, uncommitted.
   Canceled = won't do in the next 3 months, declined or faded. Todo = committed to the current cycle.
   Kanban = approved to pull with spare capacity, no cycle until started.
   In Progress = being worked. In Review = awaiting feedback. Done = delivered, with evidence.
4. Current cycle holds committed work (60% of capacity). Future cycles are plans; keep those issues in Needs More Information or Backlog.
5. Ready to commit means: status Backlog or Kanban, clear outcome and scope, done definition, assignee, estimate of 5 or less,
   priority, and no open blockers.
   Estimates measure complexity and unknowns, not time: 1 = straightforward, no unknowns; 2 = simple,
   minor unknowns; 3 = moderate; 5 = complex but understood; 8+ = spike or split. Never convert
   points into hours or dates.
   Estimate the whole lifecycle from In Progress to Done: work, review, changes, testing and delivery.
   Points count as completed only at Done.
   Priority means business value only (Urgent = critical value). Never infer or change it based on
   due date, cycle, age or how loudly someone asks.
6. Backlog selection signals: due date within 2 months; status Backlog (well defined; never use a label for this); a label from the KPI group (only for a strong link, one per issue);
   estimate of 1 (straightforward); customer demand (5+ related or duplicate requests or bugs in 90 days).
7. Work in progress limit: 3-4 issues per person.
   Let inactive tickets fade: never comment on, relabel or bulk-edit them to keep them alive,
   and don't flag auto-closed tickets for rescue. Add KPI labels only to new or shortlisted issues.
   Project issues start as proposals in Needs More Information or Backlog; they move to Todo or
   Kanban once planned. Add a due date only for a real deadline.
8. If blocked: keep the status, use the blocked by relation (create an issue for the dependency if
   none exists), and comment what is needed and from whom. Never use labels to copy fields or relations.
9. Allowed: read, search, create unplanned issues in Triage, add type and KPI labels, relations and comments,
   update status on clear evidence for current-cycle issues, start a Kanban issue when work has
   begun, draft summaries. Pull Todo first, then Kanban; never start work straight from Backlog.
10. Ask first: creating planned issues outside Triage, delete, cancel, duplicate, priority, due date, estimate, assignee, cycle scope (including moves into or out of Todo, and moving into or out of Kanban other than
    starting, and starting an issue that is neither in the current cycle nor in Kanban),
    new projects/initiatives/labels, publishing updates.
11. Never: change settings, mark Done without evidence, invent requirements, deadlines or KPI links.
12. After changes, report what changed (with issue IDs), what needs approval and what is uncertain.
    If you could not verify something, say so.
```

### 3.6 Agent playbooks

| Request | Steps | Output |
|---|---|---|
| Triage | Read new items; search duplicates; check required fields | Recommended decision and type for each, priority with its business-value reason, and any time sensitivity noted separately |
| Build a shortlist | Read all open Backlog and Needs More Information issues without editing them; test every signal, counting relations for demand; check readiness | Table of issue, signals, evidence and gaps |
| Plan a cycle | Calculate capacity; review rollovers; rank shortlist; review Kanban | Proposed goals, issues up to 60% and Kanban refill, awaiting approval |
| Refine next cycle | Review Needs More Information; find missing readiness fields; assess complexity and unknowns | Questions, suggested estimates, splits and spikes |
| Daily check | In the current cycle, find blocked, stalled (no update in 3 working days) and over-limit work | Short list with suggested next steps |
| Close a cycle | Compare results with goals; list unfinished work | Draft summary and rollover recommendations |

## Reference: defaults to tune

These are starting values. Change them here and in the agent instructions together.

| Default | Starting value |
|---|---|
| Cycle length | 2 weeks |
| Capacity split | 60 / 20 / 20 |
| Starting capacity | 8 points per person per cycle |
| Largest committable estimate | 5 points |
| Straightforward signal | Estimate of 1 |
| Work in progress limit | 3–4 per person |
| Deadline window | 2 months |
| Customer-demand threshold | 5 related reports in 90 days |
| Stalled threshold, current cycle | 3 working days |
| Won't-do horizon (cancel) | Not within 3 months |
| Auto-close | 3 months of inactivity |
| Auto-archive | 3 months after closing |
| Idle Backlog project | 3 months |
| Planning horizon | Current cycle plus 3 |
