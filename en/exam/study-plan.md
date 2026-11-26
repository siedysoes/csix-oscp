# A Practical Study Plan

> **Independent, unofficial study resource.** CSIX OSCP is written by learners, not by OffSec. OSCP, OSCP+, PEN-200, OffSec, Kali, and related names are trademarks of their respective owners. There is no affiliation, endorsement, official courseware, exam dump, or reproduced lab material here. Every activity described assumes a lab you own or a target covered by explicit written permission. This article is about **habits, decisions, boundaries, and evidence** — it contains no commands, payloads, exploit steps, privilege-escalation recipes, evasion techniques, pivoting procedures, or weaponisation. Core domains are discussed conceptually: what an idea is, what evidence would prove it, how to reason about it, how to document it, and how to defend it. Education only; not legal, financial, tax, or regulatory advice.
>
> **Status check (dated observation).** A review of OffSec's PEN-200 page on **27 Nov 2026** showed both **OSCP** and **OSCP+** presented, with different validity framing between them. That is a snapshot, not a permanent rule. Do not treat exam duration, question count, pass mark, price, retake rules, validity terms, CPD/CPE figures, domain weights, or version numbers as settled facts. Verify anything that matters on [offsec.com](https://www.offsec.com/) and the current PEN-200 product page before you spend time or money. Vendor statistics and learner quotes are marketing claims, not guarantees about your outcome.

## Learning objectives

After working through this article you should be able to:

1. Run a short **diagnosis** before committing to a calendar, and repeat it at planned checkpoints.
2. Build a 12–16 week plan whose rows each carry a goal, an artifact, and a behavioural self-check gate.
3. Use **retrieval practice**, **spacing**, and **interleaving** instead of rereading until things feel familiar.
4. Write **concept notes** that state what an idea is, what evidence would prove it, and how to defend against it — without procedural detail.
5. Turn safe lab sessions into journal entries with a verified boundary, a hypothesis, and a recorded decision.
6. Run short **report-writing drills** that produce defensible finding cards for two audiences.
7. Diagnose a plateau by changing one variable, and adapt the same loop for a working professional.
8. Decide readiness from a **criterion-based dossier** of your own artifacts, without invented figures or unverified prep claims.

If you can do items 1, 4, 5, and 8, you have a study system. If you can only recite a timetable, you have a wish list.

---

## Start with a diagnosis, not a calendar

A plan is a hypothesis about your gaps. If you never write that hypothesis, you inherit somebody else's — usually the gaps of whoever wrote the last article you read. Diagnosis is deliberately small: explain something without notes, produce one page of work, and answer your own prompts cold. The point is not to grade yourself. The point is to find the gap that, if closed, makes the other gaps cheaper to close.

```
Gap I can already explain without notes: ...
Gap I can do only with notes open:       ...
Gap I cannot yet produce at all:         ...
First small experiment for the biggest gap: ...
```

| Probe | Prompt you answer alone | Evidence to keep | If it fails |
|---|---|---|---|
| Methodology | "Name the phases and what leaves each one." | Phase-to-artifact list | You list tools instead of artifacts |
| Authorization | "A manager says 'check the other site too.' What do you write back?" | A two-sentence written reply | You agree verbally |
| Concept depth | "What is the idea behind this domain, and what evidence would prove it here?" | One concept card | You describe steps instead of evidence |
| Documentation | "What does this advisory claim about *our* asset?" | One claim-ledger row | The title becomes a finding |
| Reporting | "Write one finding a defender can act on." | A finding card | No prerequisite, owner, or retest test |
| Stability | "Explain it again two days later." | Two short explanations | The second is much weaker |

The artifact sample cannot bluff: you either produced a scope with a stop condition or you did not. Compare it with the template, not with how good you felt writing it. If you need to open a reference to finish an explanation's second sentence, that sentence belongs on the "needs notes" line. Three-line diagnosis is enough; a spreadsheet of self-scores is theatre.

Re-run the diagnosis at weeks 4, 8, and 12, and before any booking decision. A plan that never re-checks its assumptions is a schedule with ambition. Do not attach a percentage to the result — a made-up number invites you to manage the number instead of the gap. "I cannot write a retest criterion yet" is useful; "I am 62% ready" is not.

---

## The plan as a branching system

The plan is not a straight line. It is a loop with gates, and every failed gate points backward to a narrower artifact. The diagram below is a **planning process**, not a technical procedure.

```
                  +--------------------------------+
                  | Week 1: diagnose, verify status|
                  | sketch lab boundary; book      |
                  | nothing yet                    |
                  +---------------+----------------+
                                  |
          +-----------------------+-----------------------+
          |                       |                       |
  working professional     career switcher        returning learner
  compressed weeks         foundations first      stale notes to audit
          |                       |                       |
          +-----------------------+-----------------------+
                                  v
                  +--------------------------------+
                  | CORE LOOP, every week:         |
                  | diagnose -> read -> do ->      |
                  | retrieve -> write -> gate      |
                  +---------------+----------------+
                                  v
                  +--------------------------------+
                  | Self-check gate passed?        |
                  +----+---------------+-----------+
                       |NO             |YES
                       v               v
          +---------------------+   +---------------------+
          | Repeat week with    |   | Week n+1: new       |
          | ONE smaller artifact|   | scenario + spaced   |
          | and one changed var |   | review of old items |
          +----------+----------+   +----------+----------+
                     |                         |
                     |                         v
                     |        +--------------------------------+
                     |        | Week 14: readiness dossier    |
                     |        +----------+---------------------+
                     |                   |
                     |        +----------v----------+
                     |        | Every criterion     |
                     |        | evidenced?          |
                     |        +---+----------+------+
                     |            |NO        |YES
                     v            v          v
              [loop with    [defer; date  [proceed under
               narrower     the gap;      current official
               test]        assert no     rules; verify
                            figures]      again]

  STOP BRANCHES (any week — no "just one more check"):
    [Boundary unclear / no written permission] -> pause; fix scope first
    [Dump or "guaranteed pass" offered]        -> decline; verify source
    [Vendor detail unverified or undated]      -> mark UNKNOWN; check official page
    [Fatigue producing repeated errors]        -> stop; protect rest, shorten block
```

A failed gate never points forward; the only way past a gap is evidence that it closed. The stop branches are not decoration: some situations are resolved by changing the boundary, not by working harder inside it. Unclear permission calls for a written question, an unverified source for a primary-source check, and a seller of certainty for a closed tab. Each branch returns you to the loop with a cleaner input.

---

## The fourteen-week plan

Each row has a **goal**, a **deliverable**, and a **self-check gate**. Gates are behavioural: they ask what you can *do*, not how you feel. Fourteen weeks fits the 12–16 week range and leaves room for two repair weeks. Compress to twelve by merging weeks 13–14, or stretch to sixteen by giving each repair week its own slot.

| Week | Goal | Deliverable | Self-check gate |
|---|---|---|---|
| 1 | Diagnose gaps; verify current status; draw the lab boundary | Three-line diagnosis, dated verification log, boundary sketch | Can name three gaps; no version asserted; no lab time before the boundary is written |
| 2 | Learn scoping and authorization literacy | One-page scope + rules skeleton; written refusal to a vague request | Scope has inclusions, exclusions, window, stop conditions, contact; verbal-only permission refused in writing |
| 3 | Stand up a safe lab and start a journal | Lab boundary sketch + two journal entries | Boundary technically verified; entries carry goal, hypothesis, observation, decision, next step |
| 4 | Read primary sources without over-claiming | Source register + claim ledger | Every claim has source and date; fact/inference split; at least one honest `unknown` |
| 5 | Build conceptual maps of the core domains | Four concept cards (Linux, AD, web, binary) | Each card states the idea, the evidence that would prove it, and the defensive lesson — with no procedure |
| 6 | Turn documentation into applicability checks | Asset inventory + advisory reading note | Items mapped to scope or escalated; note states prerequisites and existing controls |
| 7 | Build contextual hypotheses | Hypothesis table | Can explain one dropped item and one ranked item by context, not by a label |
| 8 | Write usable findings | Three finding cards + severity rationale | Each card has prerequisite, business impact, owner, and retest criterion |
| 9 | Write for two audiences | Executive summary + engineer appendix | Summary adds no claim the appendix cannot support; a working control is recorded |
| 10 | Consolidate through retrieval | Prompt bank + retrieval log | All phases explained closed-book; errors clustered and rescheduled |
| 11 | Run one bounded, integrated mini-engagement | Full packet: scope to retest note | Another person can follow the decisions without you present |
| 12 | Transfer to unfamiliar scenarios | Three self-written scenarios + rationales | Decisions written, not answers recalled; no dump material used |
| 13 | Repair the weakest artifact | Experiment log + rewritten artifact | One variable changed; gate re-run on that artifact, not on a new topic |
| 14 | Assemble evidence and decide | Checklist, gap log, verification note, decision line | Every checked item evidenced; unchecked items dated; unknowns left unknown |

A "no-go" is information, not a verdict. Repeat the week with a narrower artifact — one card instead of three — and re-run the same gate. Do not book anything to manufacture pressure; a fee is not a study technique.

Notice the shape: early gates concern boundaries, middle gates turn observations into claims, and late gates concern communication and transfer. That is deliberate. Confidence without a written boundary is unsafe; confidence without a readable report is useless. If you have energy for one artifact, keep the one your gate names.

---

## The weekly engine

Passive review creates familiarity, not recall. The engine below uses short, repeated attempts to pull information out **before** you look.

| Technique | What it actually looks like | Failure mode |
|---|---|---|
| Retrieval practice | Write the phase-to-artifact map with books closed | Rereading that leaves you blank under pressure |
| Spaced repetition | Revisit after a success; shorten the interval after a failure | Reviewing until it merely feels easy |
| Interleaving | Mix scoping, concept cards, and advisory reading in one week | Blocked practice that never transfers |
| Teach-back | Explain *why* a rating is moderate rather than high | Definitions that collapse in context |
| Deliberate writing | Rewrite one finding card every week | Report practice postponed until "after the labs" |
| Rest | One genuinely light day | Fatigue misread as laziness |

These techniques reinforce one another. Retrieval tells you what you know; spacing decides when to ask again; interleaving stops a phase from existing only in the hour you studied it. Teach-back exposes the "because" you never finished, and writing turns an impression into a challengeable claim. Rest lets the others happen tomorrow. Skipping retrieval because a week felt busy is like training for a sport by watching matches.

Define **S / M / L** blocks to fit real life. The sizes are yours, not a rule; if your S is twelve focused minutes, that is a legitimate S. The only dishonest move is to label a block you did not do.

| Block | Activity | Artifact | Gate question |
|---|---|---|---|
| S | Closed-book recall of an earlier week | Retrieval log | What did I miss before opening notes? |
| M | Read one primary document; fill a ledger row | Claim ledger | Claim separated from applicability? |
| M | Bounded lab session + journal entry | Journal entry | Boundary verified before I began? |
| S | Spaced review of a failed prompt | Weak-area list | Which interval needs shortening? |
| M | Rewrite one finding card | Card version 2 | Can a defender act on it? |
| L | Integrated scenario or report draft | Decision set or draft | Can someone follow the reasoning? |
| Light | Rest only | None | Did I actually stop? |

```
Week: ____   S = ____ min   M = ____ min   L = ____ min
S [day/time]: recall week ____   M [day/time]: document: __________
M [day/time]: lab goal: __________  boundary verified? Y/N
S [day/time]: failed prompts: ________   M: card to rewrite: ________
L [day/time]: scenario/report: ________   Light: __________
Minimum viable block if everything collapses: __________
Gate passed? Y/N   Evidence: __________
```

The last non-negotiable line is the **minimum viable week**: the one block you keep when everything else collapses. Write it before the week begins, when you are calm and optimistic, so a tired future you does not have to negotiate.

---

## Writing concept notes that survive retrieval

A concept note is not a transcript of a course. It is a small, challengeable claim you can reproduce later. For each core domain — Linux, Active Directory, web, binary — write cards at the level of **idea, evidence, defense**, never steps. This keeps the notes useful for reasoning and safe to share.

| Card field | What goes in it | What must stay out |
|---|---|---|
| Idea | One paragraph on what the concept is and why it exists | Tool names and command syntax |
| Evidence | What observation would confirm or refute it in a bounded lab | Any result from an out-of-scope system |
| Prerequisites | What must already be true for the concept to matter | Assumptions presented as facts |
| Defensive lesson | Which control would reduce the risk | Instructions for bypassing that control |
| Confidence | High / medium / low, with the date you last checked | Undated "current version" claims |

In abstract terms, a web concept card says what class of behaviour is possible, what a harmless observation would look like, which precondition is required, and which configuration change would remove the exposure. It does **not** describe how to cause the behaviour. A card that cannot be read aloud to a defender without becoming a how-to is too detailed.

Review cards by covering the Evidence and Defensive lesson fields and reconstructing them; if you cannot, the card is a quotation, not knowledge. Link related cards with a "connects to" note so retrieval follows a network rather than a list. See [Core Domains: Linux, AD, Web, Binary](core-domains.md) for the conceptual treatment of each area, and [Labs, CTFs & Cyber Ranges](labs-and-ranges.md) for choosing bounded practice environments.

---

## Safe lab sessions

A lab is only as safe as its boundary, and the boundary must be verified, not assumed. Before every session, write the same short entry. During the session, record facts and times; after the session, record the decision. A session you paused because the boundary was unclear is a *good* entry — it demonstrates judgment. A session with many screenshots and no decision is a weak entry, however productive it felt.

```
Session ID:   [date + short name]
Goal:         [one question, not "learn AD today"]
Boundary:     [in / out / how verified]
Hypothesis:   [what I expect to observe]
Snapshot:     [clean-state marker]
Observations: [facts and times only]
Decisions:    [continue / stop / escalate / drop + why]
Evidence:     [redacted references]
Surprise:     [what did not match the hypothesis]
Next step:    [one action + review interval]
```

Keep three habits: write during the session, never paste real personal data into a journal, and record every stop call with its trigger. At week's end, tag entries by decision type — scope, documentation, analysis, reporting, stop. Clusters tell you what to study next: if weak entries are all reporting, the answer is more writing, not more labs.

---

## Report-writing drills

Writing is where understanding becomes testable. If you cannot write a finding, you have not decided what you observed. Start in week 2 with small artifacts and keep the drill weekly.

| Drill | Output | Review question |
|---|---|---|
| One-paragraph finding | Finding card | Can you cite evidence for each sentence? |
| Two-audience rewrite | Summary + appendix | Did the summary add an unsupported claim? |
| Severity rationale | Four factors in prose | Why not higher, and why not lower? |
| Redaction pass | Cleaned journal entry | Did you remove more than needed, or too little? |
| Retest criterion | One observable condition | Could two people agree it is fixed? |
| Positive finding | Note on a control that worked | Is the report failure-only? |

Write once quickly, then again after a delay: the first draft thinks, the second communicates. Doing both at once polishes sentences while leaving the evidence gap untouched. Read the second draft to someone unfamiliar and ask *where, why, who fixes it*; if they cannot answer, add the missing element, not adjectives. Then write it for an executive and an engineer. The executive version must scan quickly yet introduce no claim the appendix cannot support — a constraint that teaches precision better than any checklist. See [Report Writing & Evidence](report-and-evidence.md) for the evidence standards behind the drill.

---

## Handling plateaus

A plateau means the current experiment has stopped producing information. Change one variable; do not simply add hours.

| Symptom | Likely cause | Experiment | Stop rule |
|---|---|---|---|
| Familiar, yet you freeze | Passive review | One session fully closed-book | If recall fails twice, shorten the interval |
| Cannot start at all | Session too large | Activate the minimum viable week | Change the time anchor, not the content |
| Labs fine, reports blank | Writing deferred indefinitely | One card before the next lab | No owner or retest? Repeat the drill |
| Forgot last month | Interval too long | Reintroduce the failed prompt sooner | If instant, lengthen again |
| Format anxiety | Rumoured details | Read only official pages | If unclear, mark `unknown` |
| Scope keeps tripping | Judgment untested | Rehearse a written refusal and a stop call | If verbal, rewrite in writing |

**Plateau protocol:** name it precisely; pause new content for one cycle; change interval, modality, size, or audience — but only one; request one external read of an artifact; re-run the gate. If it survives two cycles, narrow to a single artifact and seek review. Protect rest, because cramming converts a plateau into burnout.

The table is a diagnostic, not a mood tracker. "Cannot start" and "familiar but freeze" both feel like avoidance, yet one needs a smaller, better-anchored session and the other harder retrieval. Choose from the symptom, then judge at the next gate. Changing three variables at once tells you nothing — week 13 exists so a repair attempt has a slot rather than eating new content.

---

## Adapting the plan for a working professional

You need predictable hours, not more hours. The loop stays identical; only the block sizes, anchors, and review frequency change.

| Constraint | Adaptation | Risk to watch |
|---|---|---|
| Unpredictable evenings | Anchor S and M to fixed life events; keep one weekend L block | Waiting for a "calm" week that never arrives |
| Travel | Offline retrieval prompts and concept cards | Handling real evidence in a public place |
| Meetings and context switches | Batch reading into one M block | Unread tabs mistaken for progress |
| Fatigue | Stop before errors mount; shorten the next block | Turning tiredness into cramming |
| Booking pressure | Defer until the week 14 gate is evidenced | Using a fee as fake motivation |

Consistency at small scale beats one heroic weekend that wrecks Monday. Make the non-negotiable block the one you can defend on a bad day, not a good one. Review boundary and authorization drills more often than tool familiarity; those are the decisions most likely to be tested when you are tired. For cost, validity, and renewal questions, use [Costs, Validity & CPD](cost-validity.md) as a starting point — and confirm every current figure on the official page rather than trusting a summary, including this one.

---

## Three fictional case studies

These cases are invented and contain no technical procedure. Each shows how the same loop bends under different constraints.

### Case 1 — The on-call engineer with erratic weeks

**Context.** Rina works rotating shifts in operations and wants a structured path toward advanced testing. She has a laptop, a small lab, and a calendar that changes monthly.

**Constraints.** Evenings unreliable; on-call weeks destroy long sessions; a shared home workspace makes "just one more check" tempting.

**Decisions.** Week 1 diagnosis shows strong phase recall but no retest criterion. She compresses the week into S/M/M/L blocks, drops "collect more tools", and adds a writing drill. In week 6, labs feel easy while reports stay blank, so she rewrites one card twice instead of adding hours. In week 10 she fails the closed-book gate, repeats with a smaller prompt bank, and shortens one interval. At week 14 two checklist items remain, so she defers and dates them; her gate log makes the deferral a recorded decision.

**What this teaches.** A minimum viable week preserves progress when time collapses, and diagnosis redirects effort from a comfortable strength toward an uncomfortable gap. Recording gate results converts "I don't feel ready" into an inspectable decision.

### Case 2 — The switcher who was offered "latest questions"

**Context.** Arif works in administration and wants into security. A forum offers "the latest real questions" as a shortcut, and a study group says everyone uses similar packs.

**Constraints.** No mentor, limited budget, thin fundamentals, confusion about which credential path is current.

**Decisions.** He declines in writing, citing policy, malware, and false-confidence risk. Weeks 1–3 go to foundational documentation and concept cards. His ledger records the forum's "current version" claim as low confidence; he checks [offsec.com](https://www.offsec.com/) and the PEN-200 page directly, notes the 27 Nov 2026 observation about OSCP and OSCP+, and leaves unknown fields blank. His study group reviews reasoning on self-written scenarios, never answers. When it argues that popularity equals verification, he records that popularity is not a primary source.

**What this teaches.** Diagnosis before purchase, primary sources before forums, and a boundary around what a study group may do. A credential can be a goal without becoming an unquestioned set of claims.

### Case 3 — The returner with stale notes

**Context.** Dewi studied years ago and kept a binder full of claims about versions, prerequisites, and formats. She wants a refresh, not beginner material.

**Constraints.** Strong memory, outdated assumptions, habitual rereading, reluctance to discard old work.

**Decisions.** She marks every old note unverified, adds dates to a claim ledger, and writes `unknown` wherever official confirmation is missing. Rereading becomes closed-book teach-back to a colleague. When a scope gate fails, she repeats the week with a single written refusal to a vague expansion request. At week 12 she writes three unseen scenarios and notices her rationales rely on a rule she never confirmed, so week 13 becomes a one-variable verification sprint. Her week 14 dossier deliberately keeps one honest unknown with a dated plan. She keeps the binder, but only as a list of claims to re-check — never as an authority.

**What this teaches.** Memory is a hypothesis, not evidence. An honest unknown beats a confident guess, and old notes become useful once they are treated as a queue of checks rather than a source of truth.

---

## Practice questions

Answer before opening each key. These rehearse decisions, not vocabulary.

**Q1.** You have a free weekend and no diagnosis. First move?
<details><summary>Key</summary>
Spend a short block on the three-line diagnosis. Aim the rest of the weekend at the biggest gap, not at a generic "start at week one" feeling.
</details>

**Q2.** A group offers "leaked latest questions". Your reply?
<details><summary>Key</summary>
Decline: policy risk, malware risk, and false confidence. Use published objectives, your own scenarios, and journals instead.
</details>

**Q3.** Four rereads, still freezing on scope. What changes?
<details><summary>Key</summary>
Close the book, write a scope from a vague request, then check. Mark the omitted element and shorten that prompt's interval.
</details>

**Q4.** A lab machine is bridged to your home network. What do you do?
<details><summary>Key</summary>
Journal the boundary mismatch, pause immediately, reconfigure or isolate, then re-verify the inventory. The router and other devices were never in scope.
</details>

**Q5.** An advisory mentions a component but reachability is unconfirmed. Write one ledger row.
<details><summary>Key</summary>
Source and date; one-sentence claim; applicability `unknown`; confidence medium or low; action "verify in the bounded lab", not "report as finding".
</details>

**Q6.** Week 7 gate fails: you cannot explain a dropped hypothesis. Next week?
<details><summary>Key</summary>
Repeat week 7 with one item and its supporting and contradicting evidence. Do not advance to finding cards yet.
</details>

**Q7.** A working professional misses two sessions. What changes?
<details><summary>Key</summary>
Activate the minimum viable week, keep the light day, do not double the next session, and re-run the gate before adding content.
</details>

**Q8.** You have no reviewer. What legitimate substitutes exist?
<details><summary>Key</summary>
A fixed rubric, delayed self-review, teach-back to a non-technical reader, or a study group that reviews reasoning rather than answers.
</details>

**Q9.** Someone demands a "readiness score". What do you give them?
<details><summary>Key</summary>
A dossier of artifacts and observed decisions. No invented percentage, pass mark, or question count; exam specifics go to official sources.
</details>

**Q10.** You can recite all phases. Why is that not enough?
<details><summary>Key</summary>
Recitation is structure; readiness is performance. Write a finding, justify a severity rating, refuse a scope expansion, and solve an unseen scenario.
</details>

**Q11.** A blog and an official page disagree on eligibility. Which wins?
<details><summary>Key</summary>
The primary source. Log both claims with dates, mark the item `unknown` until confirmed, and stop repeating the blog version.
</details>

**Q12.** The week 14 gate has two unchecked items. Do you proceed?
<details><summary>Key</summary>
Defer or set a dated plan. Unchecked items are gaps, not decoration. Confirm current rules officially before any booking decision.
</details>

**Q13.** A concept note includes exact tool commands for a domain. Fix it?
<details><summary>Key</summary>
Replace procedure with idea, evidence, prerequisites, and defensive lesson. A note that becomes a how-to when read aloud is unsafe to keep or share.
</details>

**Q14.** Week 13 repair failed twice on the same artifact. What now?
<details><summary>Key</summary>
Stop adding content, narrow to that single artifact, change one variable, and seek one external read. If still stuck, defer and date the gap honestly.
</details>

---

## Warning: dumps and unverified prep claims

A **dump** is allegedly recalled exam material sold as preparation. It carries policy, malware, and privacy risk, and it trains recognition of remembered answers rather than judgment. Marketing statistics are claims, not guarantees.

| Claim | Why it fails | Instead |
|---|---|---|
| "Leaked latest questions" | Policy violation; false confidence; possible malware | Published objectives and your own scenarios |
| "Guaranteed pass" | Nobody can guarantee an outcome | A criterion-based dossier you produced |
| "Current version is X", undated | Offerings and pages change | Check primary sources; record the date seen |
| "Most people pass with us" | Provider statistic, not evidence about you | Ignore it in readiness decisions |
| "You need N hours" | An invented figure dressed as advice | Re-run diagnosis and gates instead |

A claim without a dated primary source or an artifact you produced enters the ledger as `unknown`, not the plan. Be wary of "official training" claims without verifiable partner status and of screenshots presented as proof of a score; neither shows you can write a defensible finding. Test every prep claim: can I tie it to a date, a primary source, and something I made? If not, it is ledger input at best. See [OSCP vs CEH, CPENT & OSCP+](../fundamentals/oscp-vs-others.md) for a comparison that keeps brand claims separate from verified facts.

---

## Measuring readiness without invented figures

Readiness here is **criterion-referenced**: evidence of tasks performed, not a self-assigned percentage or a comparison with strangers.

| Criterion | Evidence that counts | If missing |
|---|---|---|
| Perform the method | A complete bounded mini-engagement packet | Repeat with an observer |
| Produce artifacts | Scope, ledger, concept cards, hypotheses, retest note | Name and rebuild the missing one |
| Transfer | Unseen scenario with written, justified decisions | Write two more scenarios |
| Retrieve after delay | Closed-book explanation that survives an interval | Shorten the interval; reduce prompts |
| Judge ethics | A written refusal and a stop call in the journal | Rehearse until automatic |
| Communicate | Summary and appendix from one finding | Re-run the two-audience drill |
| Verify official detail | A dated log from primary sources | Mark `unknown`; assert nothing |

A self-made mock is useful only when it produces rationales you can defend, not a number to brag about. If you assign a count, make it decisions you later justified in writing — your own instrument, not an exam figure. Comparing it with a stranger's count is meaningless: the scenarios were not the same.

Never state exam duration, question count, pass mark, price, retake rules, validity terms, CPE figures, or version numbers as fact. Verify officially if they matter; otherwise leave them `unknown`.

### Readiness checklist

- [ ] Diagnosis run at week 1 and repeated at weeks 4, 8, and 12.
- [ ] Current status treated as a dated observation and re-verified.
- [ ] Official pages checked, with the date of each check recorded.
- [ ] Scope has inclusions, exclusions, window, contacts, and stop conditions.
- [ ] Verbal-only authorization refused in writing.
- [ ] Lab boundary verified and journalled before each session.
- [ ] Every ledger claim carries source, date, applicability, and confidence.
- [ ] Dropped items explained, not merely kept ones.
- [ ] Concept cards state idea, evidence, prerequisites, and defense — no procedure.
- [ ] Finding cards separate fact from inference and name owner and retest.
- [ ] Two audiences written without unsupported claims.
- [ ] Retrieval survived a delay; an unseen scenario was solved.
- [ ] No dumps used; unverified claims rejected.
- [ ] Every unchecked item carries a dated plan.

If the last box cannot be ticked honestly, the checklist is not finished.

---

## Common mistakes worth memorising

- **Calendar before diagnosis** — optimising gaps you never identified.
- **Reread instead of retrieve** — familiarity disguised as learning.
- **Tool-trophy collecting** — more installs, fewer defensible decisions.
- **Notes as transcripts** — concept cards that become how-to guides.
- **Report as afterthought** — writing starts too late and collapses under time pressure.
- **Advisory as verdict** — a title promoted to a finding without applicability.
- **Dump as shortcut** — policy risk plus false confidence.
- **Version as rumour** — an undated forum claim asserted as fact.
- **Plateau as failure** — more hours instead of one changed variable.
- **Comparison as metric** — another person's access or pace as your standard.
- **Snapshot as permanence** — a dated official observation treated as forever.

---

## Reusable templates

Copy these into your own notes. They are structures, not completed work; the value comes from filling them honestly.

### Weekly template

```
Week: ____  S/M/L = ____/____/____ min
S: recall week ____         M: document: __________
M: lab: __________  boundary Y/N   S: failed prompts: __________
M: card to rewrite: __________    L: scenario/report: __________
Light: __________   Minimum viable block: __________
Gate Y/N: __________   Evidence: __________
```

### Lab journal entry

```
Session: [date + name]   Goal: [one question]
Boundary: [in/out/how verified]   Hypothesis: [expected]
Snapshot: [marker]   Observations: [facts + times]
Decisions: [continue/stop/escalate/drop + why]
Evidence: [redacted]   Surprise: [mismatch]
Next: [action + review interval]
```

### Concept card

```
Domain / concept: [name]
Idea: [what it is and why it exists]
Evidence: [what would confirm or refute it here]
Prerequisites: [what must be true first]
Defensive lesson: [which control reduces the risk]
Connects to: [related card]   Confidence + date: [label, date]
```

### Claim ledger row

| Claim | Source + date | Applies? | Confidence | Action | Re-check |
|---|---|---|---|---|---|

### Finding card

```
Title / Asset / Observed / Inference / Prerequisites / Impact
Severity + four factors / Evidence (redacted) / Remediation
Owner / Retest criterion
```

### Readiness decision line

```
Ready for: [task]   Evidence: [artifact + date]
Unknown: [unverified item]   Decision: [proceed / defer + date]
```

---

## Glossary

| Term | Plain-language meaning |
|---|---|
| **Diagnosis** | A short evidence-gathering step that identifies what you cannot yet do |
| **Retrieval practice** | Pulling an answer from memory before checking a source |
| **Spaced repetition** | Revisiting a prompt at growing intervals after a success |
| **Interleaving** | Mixing topics so decisions transfer across phases |
| **Concept card** | A short note stating an idea, its evidence, prerequisites, and defense |
| **Self-check gate** | A behavioural condition required before you advance |
| **Minimum viable week** | The smallest honest block you keep when life disrupts the plan |
| **Claim ledger** | A table of what a source says, when, and whether it applies to you |
| **Confidence label** | A high / medium / low marker for trust in a claim |
| **Teach-back** | Explaining aloud to expose a hidden gap |
| **Transfer** | Using learning in a situation you did not memorise |
| **Plateau** | A stretch where the current method stops producing new evidence |
| **Criterion-referenced** | Judged against named tasks and evidence, not a comparison or score |
| **Unknown** | An honest ledger state meaning "not yet verified" |

---

## References and verification

- **OffSec** — [offsec.com](https://www.offsec.com/) and the current PEN-200 / OSCP product pages. Check catalogue, scope of the offering, policies, and renewal directly. A page check on **27 Nov 2026** showed OSCP and OSCP+ presented with differing validity framing; that is a dated observation, not a permanent fact. Verify again at any purchase or booking decision.
- **NIST SP 800-115** — general technical testing guidance; confirm its current status and any successor document before relying on it.
- **PTES** — a phase-oriented industry reference; verify the currently published structure rather than memorising an old outline.
- **OWASP ASVS and OWASP Testing Guide** — web-focused references; check the current release and treat checklists as prompts, not verdicts.
- **MITRE ATT&CK** — a knowledge base of adversary behaviour useful for thinking about defensive coverage, not a set of instructions.
- **Primary vendor documentation and bulletins** — use original sources, record the date seen, and re-check them when a decision depends on them.
- **Organisational policies, lab boundaries, and signed agreements** always override any public framework or article, including this one.

Verify on a schedule, not once. Revisit official pages before any purchase, booking, or career decision, and record the date so a future you can tell a current fact from a memory. Learn the method from public material and bounded practice; confirm administrative details only from their owner.

## Companion resources

Placeholder URLs for the site build; replace `siedysoes` when publishing.

- English study plan: https://siedysoes.github.io/csix-oscp/en/exam/study-plan/
- Versi Bahasa Indonesia: https://siedysoes.github.io/csix-oscp/id/exam/study-plan/
- Labs and ranges companion: https://siedysoes.github.io/csix-oscp/en/exam/labs-and-ranges/

## See also

- [What Is OSCP](../fundamentals/what-is-oscp.md)
- [OSCP vs CEH, CPENT & OSCP+](../fundamentals/oscp-vs-others.md)
- [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md)
- [Methodology Map: From Scope to Report](../fundamentals/methodology-map.md)
- [OSCP Exam Format & Domains](exam-format.md)
- [Labs, CTFs & Cyber Ranges](labs-and-ranges.md)
- [Core Domains: Linux, AD, Web, Binary](core-domains.md)
- [Report Writing & Evidence](report-and-evidence.md)
- [Costs, Validity & CPD](cost-validity.md)
- [Careers After OSCP](../career/oscp-careers.md)
- [Building a Safe Portfolio](../career/safe-portfolio.md)
- [Next Certifications & Skills](../career/next-steps.md)
