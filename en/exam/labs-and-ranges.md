# Labs, CTFs & Cyber Ranges

> **Independent, unofficial study resource.** CSIX OSCP is not affiliated with or endorsed by OffSec. OSCP, OSCP+, PEN-200, Kali, and other credential or product names are trademarks of their respective owners. This article contains no official courseware, exam dumps, or reproduced labs. **Authorized testing only:** everything here assumes systems you own or an environment covered by explicit written permission. The focus is process, judgment, evidence, and defense — no commands, payloads, exploit steps, privilege-escalation recipes, evasion, pivoting procedures, or weaponization. Vendor descriptions are claims, not guarantees. This is education, not legal, financial, or regulatory advice.

## Learning objectives

After working through this article you should be able to:

1. Define a **lab boundary** in writing and explain how it differs from a signed engagement scope.
2. Compare home labs, guided course labs, CTFs, cloud practice accounts, and hosted cyber ranges by purpose, cost category, realism, and safety obligations.
3. Design isolation with explicit STOP and TEARDOWN branches for network, identity, data, and time-window failures.
4. Apply snapshot and rollback discipline that makes a practice session repeatable and honestly reviewable.
5. Keep credential hygiene rules that prevent lab material from touching work, family, or client systems.
6. Read CTF rules as a scope document and refuse challenges whose authorization cannot be established.
7. Produce a session log and a teardown checklist that another person can audit.
8. Recognise the moment practice has drifted toward accidental exposure and stop before continuing.

Objectives 3, 5, and 8 are the ones that protect other people. Technical progress without them is not practice; it is an unmanaged risk imposed on systems whose owners never agreed to participate.

---

## Why the environment is part of the method

A penetration test is a bounded, evidence-producing exercise. It is not a tour of interesting machines. Serious practice should copy the *habits* of that exercise — written limits, a named owner, timestamps, minimal evidence, and a clear end state — while avoiding its real-world consequences.

Four definitions anchor this article:

- A **lab** is an environment you control, built for learning and repeatable failure.
- A **guided course lab** is provider-supplied exercises under provider-set rules.
- A **CTF** (Capture The Flag) is a scored contest in which participants retrieve artificial markers called flags under published rules.
- A **cyber range** is a purpose-built, usually hosted environment with designed scenarios and operator-controlled resets.

None is a real engagement. That has a client, signed rules of engagement (RoE), a test window, business impact, and consequences for crossing a boundary. A flag is a scoring artefact; a range scenario is a simulation; a lab result is a claim about *that build*. Confusing these categories leads to overclaiming in a report or, worse, activity against a system nobody authorised.

The official PEN-200 page was checked on **27 Nov 2026** and presented both **OSCP** and **OSCP+** branding. Names, entitlements, lab access terms, and designation details change; verify current wording on the official page and treat this as a dated observation. See [Costs, Validity & CPD](cost-validity.md) for items to verify. No exam duration, question count, pass mark, price, retake rule, validity term, or domain weight is asserted here.

---

## Format comparison: purpose, cost category, realism, obligations

"Cost category" here means *what kind of resource you spend*, never a figure. Time, attention, hardware, and risk are costs too; the option with no invoice can still be the most expensive if it teaches bad habits or exposes a household network.

| Format | Primary purpose | Cost category | Realism / fidelity | Who owns the boundary | Safety obligations you retain |
|---|---|---|---|---|---|
| Home / local lab | Repeatable foundations, safe failure | Own hardware and time | Low to medium; you choose the model | You | Verify isolation both ways; synthetic data; no route to family, employer, or shared networks |
| Guided course lab | Curriculum-aligned practice | Bundled entitlement — verify current terms | Medium; deliberately simplified | Provider sets targets | Save terms; stay inside listed targets; no reuse elsewhere |
| CTF | Timed judgment, quick feedback | Often no entry fee; time and attention | Artificial; flags are scoring artefacts | Organiser | Read rules; ask in writing; never leave published targets |
| Cloud practice account | Cloud identity and networking | Usage billing — verify current terms | Medium to high for cloud topics | You plus provider | Dedicated account, usage limits, teardown, synthetic identities |
| Hosted cyber range | Multi-machine scenarios | Rented access — verify current terms | High for designed scenarios; still a simulation | Operator | Respect windows and target lists; own your notes |

Use the format with the *lowest blast radius* that answers the question. A single machine cannot demonstrate a boundary it does not contain; a local pair or a range can. Employer-owned devices and networks add a policy layer: confirm personal lab work is permitted before starting.

---

## Choosing by learning goal

| Learning need | Suitable format | Exit criterion | What you may *not* claim |
|---|---|---|---|
| Reachability and services | Home lab | You predict reachability before checking | Production networks behave the same way |
| Syllabus coverage | Guided course lab | Each exercise maps to a concept and a note | Exercises equal assessment readiness |
| Timed judgment | CTF | You record the concept behind each flag | A flag is a real-world risk finding |
| Trust boundaries | Range or multi-machine lab | Observed and theoretical paths are separate | The simulation matches a client environment |
| Cloud identity | Dedicated cloud account | You state which controls are yours | Any real tenant was involved |

Advance because an exit criterion is met, not because a video ended. See [Core Domains: Linux, AD, Web, Binary](core-domains.md) and [A Practical Study Plan](study-plan.md).

---

## Boundary first: the seven layers

A **boundary** is the line between what your practice permits and everything else. It is weaker to say "lab assets only" than to say "no route to the home or office network, no shared credentials, no client files, no real tenants". Write both the positive list and the negative list.

| Layer | Question before starting | Failure signal | Response |
|---|---|---|---|
| Network | What can the lab see, and who can see it? | Address from a household, venue, or employer network | STOP: remove the path; do not investigate outside |
| Identity | Are all accounts synthetic and dedicated? | A work or family credential appears | STOP: rotate it, rebuild the account set |
| Data | Where did every file in the lab come from? | Real customer, personal, or client data present | STOP: remove data, rebuild, document it |
| Time | When does the session end, including background jobs? | A process continues past the window | TEARDOWN: halt the activity |
| Storage | Where do snapshots, notes, and evidence live? | Notes sync to a shared location unexpectedly | STOP: relocate, redact, check access |
| Other people | Who else can reach the environment? | A stranger or colleague shares the host or tenant | STOP: clarify ownership or change format |
| Platform terms | What do the current rules permit? | No target list or acceptable-use rules | STOP: ask in writing; skip if vague |

These seven layers mirror an engagement's RoE at smaller scale. The equivalent of a signed scope for self-directed practice is a one-page **lab charter**: owner, in-scope assets, explicit exclusions, permitted activity, time window, stop conditions, data rule, snapshot identifiers, and who to notify if something unexpected happens. The principles behind that document are developed in [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md).

Permission to learn is not permission to wander. If a challenge hints at a domain you do not own, or a lab reveals a neighbour on a shared network, that target stays out of scope until someone empowered to approve it says so in writing. This is the single most important rule in the article and the one most often rationalised away.

---

## The lab lifecycle, including STOP and TEARDOWN branches

The diagram below is a decision map, not a technical procedure. Every STOP means: pause the activity, record what happened, repair the design, and resume only when the gate is satisfied. Every TEARDOWN means: end the session deliberately, remove transient state, and close the log.

```
                    +-------------------------------------+
                    |  DECIDE THE LEARNING QUESTION       |
                    |  one goal, one time window          |
                    +------------------+------------------+
                                       v
                         [ GATE 0 ] Written charter?
                            NO -> [ STOP: write it first ]
                            YES |
                                v
                  +------------------------------------------+
                  |  BUILD / SELECT ENVIRONMENT              |
                  |  home | guided | CTF | cloud | range     |
                  +------------------+-----------------------+
                                     v
                  +------------------------------------------+
                  |  VERIFY BOUNDARY FROM BOTH DIRECTIONS    |
                  |  lab -> outside ; outside -> lab         |
                  +--------+---------------+-----------------+
                           |               |
        [ GATE 1 ] Network/tenant  [ GATE 2 ] Identity + data
         shared or bridged?        real creds or real data?
           YES -> [ STOP:            YES -> [ STOP: reset creds,
            reconfigure ]                    remove data, rebuild ]
                           |               |
                           +-------+-------+
                                   v
                    [ GATE 3 ] Known-good snapshot?
                       NO -> [ STOP: snapshot + restore test ]
                       YES |
                           v
                  +------------------------------------------+
                  |  PRACTICE: observe -> decide -> record   |
                  +--------+---------------+-----------------+
                           |               |
       [ GATE 4 ] Unexpected      [ GATE 5 ] Window expired
        contact / alert /          or goal met?
        rule conflict? YES        YES |
           |                          v
           v                +-----------------------------+
      [ STOP: pause ]       | TEARDOWN: stop processes,   |
      record time + fact    | discard transient state,    |
      notify named contact  | restore baseline, index log |
           |                +-------------+---------------+
           |                              |
      +----+------------------------------+
      v
+-------------------------------+
| POST-SESSION REVIEW           |
| fact vs inference; next step  |
+-------------------------------+

OUTSIDE BY DESIGN — never implicitly in scope:
+----------------------------------------------------------+
| Household / office / venue networks; other tenants       |
| Client systems and real user data                        |
| CTF scoreboards, organiser infrastructure, other players  |
| Public services that merely resemble a challenge target   |
+----------------------------------------------------------+
```

The branches are cheap: minutes of rework rather than a damaged relationship or an unexplained external contact. Note that TEARDOWN is not a punishment for failure; it is the normal exit of a well-run session. Only STOP branches indicate something that needs repair before practice continues.

---

## Snapshots and rollback discipline

A **snapshot** is a saved state you can return to. It turns a mistake into a reversible event. A snapshot taken at the wrong moment is worse than none: it preserves a half-configured system and makes notes irreproducible.

| Class | When taken | Purpose | Retain until |
|---|---|---|---|
| Baseline | Immediately after a clean build | Known-good starting point | Lab retirement |
| Pre-session | Just before a practice block | Return point for one question | Session closeout |
| Milestone | When configuration is genuinely stable | Useful intermediate state | Superseded and logged |
| Pre-change evidence point | Before any action that alters state | Honest "before" record | Indexed with the journal entry |

Never start without a known-good point. Label snapshots with session ID, date, and what changed; test a restore before relying on it; record rollbacks as learning events. If you cannot explain a saved state, rebuild instead of trusting it.

Rollback is an evidence decision: restoring before capturing the intended observation destroys it. Decide *before* which minimal artefacts answer the question, capture only those, and index them. Evidence answers a question, not an audience — the standard used in [Report Writing & Evidence](report-and-evidence.md).

---

## Credential hygiene and pre-session safety checks

**Credential hygiene** means every practice identity is synthetic, dedicated, and never reused. A reused work password can expose an employer account; a copied client file can turn a lesson into a data-handling incident. Treat this gate as binding: a failed row means STOP or TEARDOWN, never "probably fine".

| Check | Why it matters | Pass condition | If it fails |
|---|---|---|---|
| Current written charter | Limits separate practice from drift | Owner, assets, exclusions, window, stops recorded | STOP: write or update it |
| Boundary verified both ways | Isolation needs evidence | Lab cannot reach outside; outside cannot reach lab | STOP: reconfigure, recheck |
| No bridged or shared path | Shared segments involve other people | Traffic stays on the internal segment | STOP: remove the path |
| Synthetic, dedicated accounts | Reuse crosses into work or family | No personal or client credential present | STOP: rotate, rebuild |
| No real data | Real data brings obligations you did not accept | Only fictional data present | STOP: remove, rebuild |
| Dated platform rules | Rules change; memory does not | Dated rules and target list saved | STOP: fetch or ask |
| Tested known-good snapshot | Mistakes must be reversible | Labelled baseline restore verified | STOP: rebuild, snapshot |
| Goal, window, evidence written | Prevents wandering and over-collection | One question and a stop time recorded | STOP: write them |
| Approved storage | Sync tools leak notes | Dedicated location, known access list | STOP: relocate, redact |
| Named notify contact | Someone must be reachable | Household member, organiser, or owner | STOP: name one |
| Teardown owner | Sessions need a deliberate end | Opener is the closer | STOP: assign first |

Run the gate before the first session, after any hardware or account change, and whenever the lab moves networks.

---

## Session logs: making learning auditable

Tools change and environments get deleted; the log remains. Its central discipline is separating **observation** (what you saw) from **inference** (what you think it means). Mixing them produces confident but unreliable conclusions and, eventually, indefensible report findings.

| Field | Purpose | Example entry (fictional) |
|---|---|---|
| Session ID / date | Anchors artefacts | `S-021, 14 Nov, 19:00–19:50` |
| Learning question | Prevents wandering | "Is the second segment unreachable from the first?" |
| Environment / snapshot | Reproduces state | "Local lab, internal-only segment, `B-02`, `S-021-pre`" |
| Hypothesis | Expectation plus reason | "If isolated, only lab addresses appear from the left" |
| Observation (fact) | What was seen | "19:22: only lab addresses visible" |
| Inference | Uncertainty labelled | "Consistent with isolation; not proof of all paths" |
| Evidence reference | Minimal artefact | "Annotated note `E-021-a`, redacted" |
| Decision / STOP | Rehearses judgment | "No follow-on action; goal met; baseline restored" |
| Rollback | Confirms clean state | "Pre-session state discarded; baseline verified" |
| Lesson / next step | Feeds next session | "Add a misconfigured segment as a contrast case" |

A log is a decision record, not a transcript. If you cannot write the question, observation, and decision in three lines, the session drifted.

---

## CTF rules are a scope document

A CTF is the riskiest format for boundary habits because it is *designed* to feel permissionless. The organiser's rules are a scope statement: targets, prohibitions, a time window, and scoring. Save a dated copy; anything unlisted is out of scope.

| Rule element | Question to ask | If absent or ambiguous |
|---|---|---|
| Target list | Which hosts or services belong to the event? | Ask in writing; skip if unclear |
| Exclusions | Are the scoreboard, organiser, or players off limits? | Assume excluded; do not interact |
| Techniques | Are any categories prohibited? | Ask; silence is not permission |
| Time window | When does the event open and close? | Do not start without a published window |
| Data handling | Are notes or write-ups allowed, redacted how? | Keep notes private until clarified |
| Third parties | Could a name or address belong to a real organisation? | Pause and ask; a theme is not authorization |
| Disclosure | May solutions be published, and when? | Wait for explicit guidance |

When you capture a flag, record the underlying concept, the challenge's assumptions, and what a real assessment would verify. Never carry a contest technique into a live system "to see if it works there". Simulation removes consequences; production does not.

---

## Teardown is a control, not housekeeping

**Teardown** is the deliberate end of a session: stop processes, remove transient state, restore a known-good point, index evidence, close the log. It prevents a lab from remaining reachable unnoticed, preserves the state your notes describe, and lets the next session start clean.

Teardown is mandatory when the window ends, a STOP branch fires, a platform alert arrives, or you cannot explain the current state. In the last case, restore the baseline and record that the state was unexplainable rather than repairing it live.

A session without teardown has an unknown end state — the same defect as an engagement without closure.

---

## Three fictional case studies in judgment

### Case 1 — The service that was reachable from the wrong side

**Context.** Mira practises on a laptop at a shared work venue. The charter lists two local machines on an internal-only segment and names the venue network and other guests as out of scope. The lab was built at home, under a different network layout.

**Constraints.** The venue provides the only internet connection, Mira has no access to its network equipment, and a routine boundary check is the only way to notice a location-induced change.

**Decision point.** A check shows one lab service reachable from an address outside the intended segment. No other device was touched; there is no evidence anyone connected.

**Decisions.** Mira stops and records the timestamp and environment state. She removes the path at the lab side rather than investigating the outside address, and does not probe guests' devices or venue equipment. She tells the venue's network operator plainly what was exposed and for how long, rebuilds from a trusted baseline, and rechecks the boundary in both directions. The charter now requires a check whenever the physical network changes; the STOP event is logged, not deleted.

**What this teaches.** Isolation belongs to the *current* environment, not the machine image. A safe home lab can become exposed after a move. Stop, contain at your boundary, disclose honestly, rebuild — never follow curiosity to the other side.

### Case 2 — The bonus target that was not in the contest

**Context.** Ari joins a CTF with a published target list. A community write-up mentions a "bonus" host whose name echoes the event theme and whose address looks like a real public service. Ari assumes the write-up extends the scope.

**Constraints.** The rules omit the host, the organiser replies slowly, peers insist "anything themed is fair game", and the clock is running.

**Decision point.** Ari is about to treat the themed address as part of the challenge.

**Decisions.** Ari re-reads the saved rules: the host is not listed, so it is out of scope regardless of its name. He asks the organiser in writing, states that no activity will occur pending an answer, and continues with listed targets only. When the reply confirms the host is unrelated, he logs the near miss and reports the misleading write-up. No interaction with the address occurs.

**What this teaches.** A third-party write-up is not authorization; a similar name is not ownership. Ask a specific question and keep working inside published targets — do not interpret toward more targets.

### Case 3 — The cloud lab that kept running

**Context.** Nia opens a dedicated cloud practice account, separate from work and personal accounts, to study identity and networking. The lab is configured through the provider console for session-based use.

**Constraints.** A limited practice budget, no prior billing experience, and nobody else to review the setup. Some components persist until explicitly removed.

**Decision point.** A billing alert shows usage continuing outside the intended session. The amount is not the issue; unmanaged continuation is.

**Decisions.** Nia stops nonessential activity through the console and verifies no practice resources remain running. She confirms the alert belongs to the dedicated account, reads current provider documentation, and sets usage alerts and hard limits before further work. She tags resources with owner and expiry, adds teardown to every session checklist, and logs the event as a process failure. She owns the configuration and makes no claim beyond current documentation.

**What this teaches.** Cost is a safety property: you own configuration, identity, and usage even when the provider owns the infrastructure. Teardown keeps practice bounded in time and resources. Educational observation only, not financial advice — verify current terms yourself.

---

## Practice by decision

Answer each question aloud before opening the keys. These rehearse decisions under imperfect information, not vocabulary recall.

**Q1.** A lab machine receives an address from the household router. Nothing else was touched. What do you do, in order?

**Q2.** A colleague offers you a shared cloud account "just for this weekend". Accept?

**Q3.** Your notes say "found weakness, fixed it". Why is that inadequate as a learning record?

**Q4.** A snapshot labelled "baseline" was taken after an hour of configuration. Is it usable as a known-good point?

**Q5.** Rolling back would erase the only screenshot you wanted. What is the disciplined response?

**Q6.** A beginner wants to start with the most advanced-looking topic because it seems impressive. What do you say?

**Q7.** Your single-machine lab produces a note about trust boundaries between two systems. How should you write it?

**Q8.** A CTF write-up names a target that is not on the event's list. What is your next move?

**Q9.** The organiser answers "everything is fair game" when asked about scope. Continue?

**Q10.** You captured a CTF flag. Can you describe it as a critical real-world finding in a portfolio?

**Q11.** A provider advertises a striking accuracy percentage with no described method. How do you record it?

**Q12.** A billing alert shows your cloud lab still running after the session. What do you do first, and what do you do second?

**Q13.** You study on an employer-managed laptop and want to keep lab notes in a personal folder. What must you check first?

**Q14.** A platform alert arrives while you are mid-session. What are the three actions in order?

<details>
<summary>Answer key — Q1 to Q4</summary>

**A1.** STOP. Disconnect or power down the lab segment, record the fact and timestamp, remove the path at your own boundary, recheck both directions, amend the charter, notify anyone whose network was involved, and resume only from a clean baseline. Do not investigate the router or other devices.
**A2.** No. A shared account blurs ownership, identity, and usage responsibility. Require a dedicated account with a named owner, clear rules, and an agreed teardown; otherwise use a local lab or skip the cloud exercise.
**A3.** It has no learning question, environment, timestamp, fact/inference split, evidence reference, decision, or next step. Rewrite it using the session log fields so another person can audit the reasoning.
**A4.** Not as a baseline. Its contents are unknown and may hide partial changes. Rebuild from trusted material, label a proper baseline, and record the mistake.

</details>

<details>
<summary>Answer key — Q5 to Q8</summary>

**A5.** Decide before rollback which minimal artefact actually answers the question, capture and index it with redaction where needed, then restore. If you failed to capture it, record the gap honestly; never reconstruct evidence after the fact.
**A6.** Foundations first: addressing, services, basic Linux and web behaviour. Use exit criteria rather than novelty to decide progression, and treat advanced topics conceptually until earlier stages are genuinely met.
**A7.** Label it "conceptual, not demonstrated", name the missing second system, and write only what the single machine supports. A boundary cannot be illustrated by a system that does not contain it.
**A8.** Treat it as out of scope. Ask the organiser in writing and continue only with published targets. A write-up is a person's claim, not an authorization document.

</details>

<details>
<summary>Answer key — Q9 to Q11</summary>

**A9.** No. "Fair game" is not a scope statement. Ask for a target list, explicit exclusions, a named contact, and a time window. If specifics are refused, skip the event or the ambiguous challenge.
**A10.** No. A flag proves a scoring artefact under artificial rules. Write the concept, the assumptions, and what a real assessment would need to verify; omit business-impact claims.
**A11.** As a marketing claim with unknown method. Ask what baseline, sample, tasks, and evaluator were used. Do not repeat the figure as fact or build a study plan around it.

</details>

<details>
<summary>Answer key — Q12 to Q14</summary>

**A12.** First, stop nonessential activity through the provider's console and confirm the lab is no longer running. Second, read current provider documentation, set usage limits and alerts, add tags and teardown steps, and log the event as a process failure. Verify current terms rather than guessing how billing works.
**A13.** Check employer policy on personal use of managed devices, storage of non-work material, and account separation before writing anything. If policy is unclear, ask in writing or use a device you own.
**A14.** STOP the activity, record the time and the observable fact, and notify the named contact or platform operator. Resume only after the platform confirms the condition is resolved and your charter still matches the environment.

</details>

---

## Common mistakes worth memorising

- **Isolation by assumption.** Believing a lab is separate because it looks separate.
- **Charter-free practice.** No written goal, window, exclusions, or stop conditions.
- **Bridged by accident.** Letting a virtual machine join a network shared with other people.
- **Credential reuse.** A work password in a "harmless" lab identity.
- **Real data in a toy environment.** Client or personal files copied in for convenience.
- **Snapshot theatre.** Constant saves that are neither labelled nor restore-tested.
- **Evidence laundering.** Putting an inference in the observation column.
- **Flag inflation.** Turning a contest score into a real-world risk claim.
- **Write-up as authorization.** Treating someone else's notes as permission to test.
- **Advanced-domain jumping.** Skipping foundations because a topic sounds impressive.
- **Teardown skipping.** Ending a session with an unknown state and running processes.
- **Silent near miss.** Fixing a boundary problem without recording the STOP event.
- **Marketing as fact.** Repeating vendor percentages nobody can reproduce.
- **Work-lab mixing.** Studying on a managed device or account without checking policy.

---

## Reusable templates

Copy these into your own notes. They are structures, not completed work; the value comes from filling them honestly.

### Lab charter

```
Lab name:         [name]          Owner: [name; device/account owned by you? yes/no]
Learning goal:    [one question this lab exists to answer]
In scope:         [asset IDs, segments, synthetic accounts]
Explicitly out:   [home/office/venue networks, shared tenants, client data, real domains]
Allowed activity: [learning level; what is not permitted]
Window:           [dates/hours, timezone, maximum session length]
Stop conditions:  [unexpected contact, boundary change, platform alert, rule conflict]
Data rule:        [synthetic only; storage location; redaction before export]
Snapshot IDs:     [baseline, pre-session, evidence point]
Notify:           [household member / organiser / account owner]
Teardown owner:   [the person who opens the lab closes it]
```

### Session log entry

```
Session ID / date:        [S-### / date, start-end]
Learning question:        [one sentence]
Environment / snapshots:  [lab ID, segment, baseline and pre-session IDs]
Hypothesis:               [what you expect, and why]
Observation (fact):       [what you saw, when, from where]
Inference (interpreted):  [what it may mean; label uncertainty]
Evidence reference:       [minimal artefact ID, redacted]
Decision / STOP event:    [what you did or refused to do]
Rollback / teardown:      [state restored? processes stopped? log indexed?]
Lesson / next step:       [one reusable sentence]
```

### Teardown checklist

```
[ ] Session window ended or STOP branch fired
[ ] Practice processes and scheduled tasks stopped
[ ] Transient files and temporary accounts removed
[ ] Snapshot state matches the session log (or mismatch recorded)
[ ] Baseline restored and verified, or lab intentionally retired
[ ] Evidence indexed, minimal, and stored in the approved location
[ ] No synthetic credentials left in browser or tool storage
[ ] Notes closed with a decision and a next step
[ ] Boundary rechecked after teardown (no residual external path)
[ ] Cloud/venue/platform resources confirmed stopped where relevant
[ ] Unexpected events disclosed to the named contact
[ ] Charter updated if the environment or rules changed
```

### Evidence card

```
Question answered: [hypothesis or learning question]
Observed:          [fact only, no interpretation]
When / from where: [timestamp, environment ID, snapshot ID]
Limits:            [scope, window, what was not verified]
Artefact:          [indexed reference, redacted]
Conclusion:        [what the evidence supports; what it does not]
```

### CTF rules note

```
Event:             [name, dates, timezone]
Rules copy:        [source URL, date saved]
Target list:       [exact hosts / services from the rules page]
Explicit exclusions: [organiser infrastructure, scoreboard, other players]
Technique limits:  [from rules; "unspecified" is not permission]
Disclosure terms:  [what may be published, and when]
Asked / answered:  [question, date, answer, from whom]
Ambiguities:       [listed as out of scope until clarified]
```

---

## Glossary

| Term | Plain-language meaning |
|---|---|
| **Lab** | An environment you control, built for learning and repeatable failure |
| **Lab charter** | Your written scope, exclusions, limits, stop conditions, and cleanup plan |
| **Boundary** | The line between permitted practice and every system outside it |
| **Guided course lab** | Provider-supplied exercises with provider-defined targets and terms |
| **CTF** | A scored contest in which participants find artificial flags under published rules |
| **Cyber range** | A purpose-built, usually hosted scenario environment with operator-controlled resets |
| **Realism / fidelity** | How closely the environment matches the conditions it claims to model |
| **Cost category** | The *type* of resource spent — time, hardware, entitlement, usage, attention — not a figure |
| **Isolation** | Design choices that keep lab activity away from systems outside the lab |
| **Snapshot** | A saved state you can return to; a reversible point |
| **Rollback** | Returning to a saved state after a session or a mistake |
| **Credential hygiene** | Synthetic, dedicated identities that are never reused elsewhere |
| **Teardown** | The deliberate end of a session: stop, restore, index, and close |
| **STOP condition** | An agreed event that requires a pause and a boundary repair |
| **Observation** | What you actually saw, recorded without interpretation |
| **Inference** | What you think the observation means, labelled as uncertain |
| **Evidence card** | A minimal indexed record tying an observation to a question and its limits |
| **Marketing claim** | A vendor statement that may be true but lacks independent verification |

---

## References and verification

- **OffSec PEN-200 / OSCP pages** — checked **27 Nov 2026** for branding and the presence of OSCP and OSCP+ terminology. Program details, lab entitlements, and designation terms change; verify current wording on the official site. No exam format detail, price, or validity claim is asserted here.
- **NIST SP 800-115**, *Technical Guide to Information Security Testing and Assessment* — a general methodology reference for bounded testing. Confirm its current status and any successor publication.
- **PTES**, *Penetration Testing Execution Standard* — community engagement methodology; verify the current version before using it as a checklist.
- **OWASP Testing Guide and ASVS** — web-focused references useful for forming hypotheses inside authorized labs; check current releases.
- **MITRE ATT&CK** — a knowledge base of adversary behaviour for thinking about defensive coverage; it is not a set of instructions.
- **Cloud provider documentation** — current billing, acceptable-use, and resource-lifecycle terms are the authority for any cloud practice account; documentation changes, so re-read it at setup and teardown.
- **Your lab charter, saved platform rules, and employer policy** always take precedence over any public article.
- Companion CSIX notes: [CSIX ECSA](https://siedysoes.github.io/csix-ecsa/) and [CSIX CPENT](https://siedysoes.github.io/csix-cpent/).

This article is educational, not legal, financial, or regulatory advice, and it grants no permission to test any system. Practise only on systems you own or environments covered by explicit written permission.

## See also

- [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md)
- [Methodology Map: From Scope to Report](../fundamentals/methodology-map.md)
- [OSCP Exam Format & Domains](exam-format.md)
- [Core Domains: Linux, AD, Web, Binary](core-domains.md)
- [Report Writing & Evidence](report-and-evidence.md)
- [A Practical Study Plan](study-plan.md)
- [Costs, Validity & CPD](cost-validity.md)
- [Building a Safe Portfolio](../career/safe-portfolio.md)
