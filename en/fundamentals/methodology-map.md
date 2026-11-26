# Methodology Map: From Scope to Report

> **Independent, unofficial study resource.** OSCP, OSCP+, PEN-200, OffSec,
> Kali, and other credential or product names are trademarks of their owners.
> This site is not affiliated with or endorsed by them and contains no official
> courseware, exam dumps, or reproduced labs. Everything here assumes a lab you
> own or a system covered by explicit written permission. This article is about
> **process, judgment, evidence, and defense**: no commands, payloads, exploit
> steps, privilege escalation, evasion, pivoting procedures, or weaponization.
> It is education, not legal, financial, or regulatory advice.

## Learning objectives

After working through this article you should be able to:

1. Describe the twelve phases from authorization to retest and state the purpose of each.
2. Name the artefact a phase must produce and the condition that stops or escalates it.
3. Distinguish passive observation, active verification, and validation by their questions, not by tools.
4. Explain enumeration as a thinking discipline: turning observations into a coherent inventory.
5. Form a falsifiable hypothesis and decide what evidence would confirm or refute it.
6. Reason about impact using exposure, prerequisites, and compensating controls rather than severity labels.
7. Recognise the reasoning errors that turn a defensible finding into an unsupported claim.
8. Use a phase log, finding card, and retest criterion to make work reviewable by another person.

If you cannot do items 2, 5, and 8, you have read about a methodology but cannot
yet apply one responsibly. The gap is not technical knowledge; it is the ability
to explain *why you were allowed to proceed* and *what proves your claim*.

---

## Why a map instead of a checklist

A checklist answers "what do I do next?" A map answers three harder questions:
**where am I**, **what does the next phase need from me**, and **when am I no
longer permitted to continue**. An engagement is a time-boxed, authorized,
evidence-producing exercise. Its value is measured by the decisions it enables:
which weakness to address first, which control worked, and whether the fix held.

Three terms carry most of the weight. An **artefact** is a record a phase hands
to the next phase — an inventory, a hypothesis table, an evidence pack. A **stop
condition** is an agreed event that requires work to halt and a named person to
be notified. A **hold** is a pause for a client decision; it is not a silent
deferral. Work resumes only when the condition is resolved in writing.

| Without a map | What goes wrong | What the map supplies |
|---|---|---|
| Permission assumed | Activity begins before authority is proven | A phase zero gate with no technical work until signed |
| Observations mixed with inference | A guess is reported as a fact | Artefacts that label each statement's confidence |
| Evidence collected without a question | Sensitive data is gathered that nobody needs | Validation tied to a written hypothesis |
| Findings ranked by tool output | The client fixes noise instead of risk | Impact reasoning with stated premises |
| Closure declared without verification | The same issue returns next quarter | A retest criterion agreed before publication |

The map is deliberately boring. Creativity belongs in analysis and
communication, not in improvising beyond agreed limits.

---

## The twelve phases at a glance

Each phase has a purpose, an artefact, and a gate. A gate that fails sends work
back or sideways to a human decision; it never justifies moving forward anyway.

| # | Phase | Purpose | Artefact produced | Stop / escalate condition |
|---|---|---|---|---|
| 1 | Authorization & scope | Prove who may approve what, and define exact boundaries | Signed authority + scope statement | No empowered signatory, or any ambiguity about inclusion |
| 2 | Planning & rules of engagement | Agree how, when, and within which limits work happens | RoE, test window, contacts, data-handling plan | Missing window, emergency contact, or prohibited-technique list |
| 3 | Passive information gathering | Learn what is already observable without interacting with target systems | Source register with dates and confidence labels | A source is outside agreed material, or privacy relevance is unclear |
| 4 | Active information gathering | Verify, within the window, what is actually reachable and in scope | Observation log with timestamps and source addresses | Ownership cannot be proven, or timing/intensity limits are unclear |
| 5 | Enumeration | Build a coherent inventory and resolve mismatches into questions | Asset and service inventory + mismatch list | Unknown asset encountered; hold for ownership confirmation |
| 6 | Hypothesis formation | Turn observations into specific, falsifiable claims | Hypothesis table with evidence, prerequisites, controls | No reason to test beyond "the tool said so" |
| 7 | Validation | Obtain the minimum evidence that answers the hypothesis | Evidence pack per hypothesis | Stop condition crossed; system unstable; state change required but prohibited |
| 8 | Impact reasoning | Translate a confirmed weakness into business consequence | Ranked finding with stated assumptions | Premise depends on out-of-scope or unapproved assumptions |
| 9 | Documentation | Preserve a reviewable chain from observation to claim | Phase log, finding cards, evidence index | Gap between claim and evidence; label as assumption or return to validation |
| 10 | Reporting | Convert findings into decisions for distinct audiences | Draft, factual review record, final report | Client disputes a fact; hold publication pending reconciliation |
| 11 | Remediation dialogue | Agree realistic options, owners, dates, and retest criteria | Remediation plan + risk acceptance decisions | Owner rejects the fix without an accepted alternative |
| 12 | Retesting | Confirm the agreed criterion is met and close the loop | Retest results, updated risk register, lessons learned | Criterion unmet or evidence handling not completed |

Notice the shape: the first third is administrative and observational, the
middle third is technical but bounded, and the last third converts technical
work into organisational change. Skipping the first or last third is the most
common reason an otherwise good assessment changes nothing.

---

## The workflow, including the branches

Arrows describe decisions and hand-offs, not technical procedure. `STOP` means
no further activity until authority is restored; `HOLD` means a named decision
is pending; `PUBLISH` is available only after factual review.

```
                  +--------------------------------+
                  | Request, idea, or lab exercise |
                  +---------------+----------------+
                                  v
                  +--------------------------------+
                  | P1  AUTHORIZATION & SCOPE      |
                  +---+------------------------+---+
                      |NO                      |YES
                      v                        v
                [ STOP-A ]          +--------------------------------+
                                   | P2  PLAN & RULES OF ENGAGEMENT |
                                   +---+------------------------+---+
                                       |NO                      |YES
                                       v                        v
                                 [ STOP-A ]        +--------------------------------+
                                                   | P3  PASSIVE GATHERING          |
                                                   +---+------------------------+---+
                                                       |bad source              |clean
                                                       v                        v
                                                 [ HOLD-1 ] <-----+  +--------------------------------+
                                                       |resolve  |  | P4  ACTIVE GATHERING           |
                                                       +---------+  +---+------------------------+---+
                                                                       |scope/timing doubt |in scope
                                                                       v                    v
                                                                 [ STOP-B ]      +--------------------------------+
                                                                                 | P5  ENUMERATION               |
                                                                                 +---+------------------------+---+
                                                                                     |unknown asset       |coherent
                                                                                     v                    v
                                                                                 [ HOLD-1 ]      +--------------------------------+
                                                                                     |resolve       | P6  HYPOTHESES                 |
                                                                                     +---->---------+---+------------------------+---+
                                                                                                      |drop           |test
                                                                                                      v               v
                                                                                               [ log rejection ] +--------------------------------+
                                                                                                                 | P7  VALIDATION                 |
                                                                                                                 +---+------------------------+---+
                                                                                                                     |stop cond.  |evidence ok
                                                                                                                     v            v
                                                                                                                 [ STOP-B ]  +--------------------------------+
                                                                                                                             | P8  IMPACT REASONING           |
                                                                                                                             +---+------------------------+---+
                                                                                                                                 |premise fail |ranked
                                                                                                                                 +-----> P6   v
                                                                                                                               +--------------------------------+
                                                                                                                               | P9  DOCUMENTATION             |
                                                                                                                               +---+------------------------+---+
                                                                                                                                   |gap  |complete
                                                                                                                                   +->P7 v
                                                                                                                               +--------------------------------+
                                                                                                                               | P10 DRAFT -> CLIENT REVIEW     |
                                                                                                                               +---+------------------------+---+
                                                                                                                                   |dispute      |facts agreed
                                                                                                                                   v             v
                                                                                                                               [ HOLD-2 ]     [ PUBLISH ]
                                                                                                                                   |resolve           |
                                                                                                                                   +->P9              v
                                                                                                                               +--------------------------------+
                                                                                                                               | P11 REMEDIATION DIALOGUE       |
                                                                                                                               +---+------------------------+---+
                                                                                                                                   |no owner|---> agreed
                                                                                                                                   v         v
                                                                                                                               [ HOLD-2 ]  +--------------------------------+
                                                                                                                                           | P12 RETEST                     |
                                                                                                                                           +---+------------------------+---+
                                                                                                                                               |unmet  |met
                                                                                                                                               v       v
                                                                                                                                        back to P11  [ CLOSE ]
                                                                                                                                                          |
                                                                                                                                                          +--> lessons --> P1 (next engagement)
```

| Branch | Meaning | Who authorises the return to the main path |
|---|---|---|
| **STOP-A** | Authority or rules missing — zero technical work | Client signatory with power to approve the target |
| **STOP-B** | RoE limit crossed or service unstable — halt immediately | Named emergency contact, in writing before resuming |
| **HOLD-1** | Ownership or source provenance unresolved | Asset owner or engagement contact confirms inclusion |
| **HOLD-2** | Factual dispute or unowned remediation decision | Client reviewer or risk owner records the decision |
| **PUBLISH** | Final report issued after factual review | Both sides agree the draft accurately reflects reality |

Feedback loops are normal, not failure. A refuted hypothesis returns to P6; a
gap in evidence returns to P7; an unmet retest returns to P11. What is *not*
normal is advancing while a branch is unresolved.

---

## The front end: permission before information

### P1 — Authorization and scope

**Purpose.** Convert "test our security" into a precise, signed boundary that
protects both sides. **Artefact:** a scope statement naming exact systems,
exclusions, and the empowering signatory. **Stop condition:** authority is
absent, verbal only, or ambiguous about a target — in that case do no technical
work at all.

Depth matters here. A domain name is not a list of everything beneath it; a
shared address may belong to other tenants; a staging system may hold real
data. Ask who owns each target, who can approve testing, and which neighbouring
systems must never be touched. The scope document is itself a defensive
control: it forces the organisation to state what it believes it owns.

### P2 — Planning and rules of engagement

**Purpose.** Agree the *how* that scope leaves open: window, intensity limits,
prohibited actions, contacts, and evidence handling. **Artefact:** the rules of
engagement and communication plan. **Stop condition:** no test window, no
emergency contact, or no agreed rule for a production incident.

Define escalation triggers before they occur: unstable service, unexpected
sensitive data, or contact with an out-of-scope system. Agree a daily status
line and a single source of truth for findings. A plan that exists only in
someone's memory is not a plan; write it down and version it.

### P3 — Passive information gathering

**Purpose.** Understand what can be learned from public or client-supplied
material without interacting with target systems. **Artefact:** a source register
with the item, source, date seen, confidence label, and relevance. **Stop
condition:** a lead points at material outside the agreed sources, or personal
data is collected without a need to know.

Passive work produces *hypothesis material*, not proof. Record fact and inference
in separate columns. A public document naming a technology version is an
observation about a document; concluding that a specific weakness exists is an
inference that must be tested later. If a lead points to a third party or an
undisclosed subsidiary, log it and ask — following it silently is scope drift.

---

## The middle: from observations to claims

### P4 — Active information gathering

**Purpose.** Verify within the agreed window what is actually reachable and
belongs in scope. **Artefact:** an observation log with timestamps, agreed
source addresses, and the limits respected. **Stop condition:** ownership is
unproven, the window has closed, or the agreed intensity ceiling is about to be
exceeded.

Start with the least intrusive verification the question allows and increase
only inside the agreed limits. Record when each check happened so the client can
correlate activity with its logs and distinguish authorized traffic from an
intruder's. Active work that cannot be tied to a scope entry is not thoroughness;
it is an unauthorised action with a timestamp.

### P5 — Enumeration as a thinking discipline

**Purpose.** Turn scattered observations into a coherent inventory, and turn
mismatches into explicit questions. **Artefact:** an asset/service inventory plus
a mismatch list against the client's own register. **Stop condition:** an
unexplained asset is encountered; hold for ownership confirmation rather than
probing it speculatively.

Enumeration is not "run more checks". It is the discipline of asking: what is
here, what does the client think is here, and why do the two differ? A mismatch
might be an undocumented system, a decommissioned service, a shared host, or a
genuine blind spot. Each possibility has a different owner. Recording *why* an
asset was excluded is as valuable as recording why it was included.

### P6 — Hypothesis formation

**Purpose.** Convert observations into a short list of specific, falsifiable
claims worth testing. **Artefact:** a hypothesis table with supporting and
contradicting evidence, prerequisites, compensating controls, and a preliminary
priority. **Stop condition:** a candidate proceeds only because a tool labelled
it critical.

Write each hypothesis so it can be wrong. "This exposed service may allow an
unauthorised configuration change from the agreed test segment" is testable;
"the network is insecure" is not. Dropping an item is a valid outcome: a test is
a filter, and a recorded rejection shows the filter worked. Keep both accepted
and rejected rows so the client can see the reasoning boundary.

### P7 — Validation

**Purpose.** Obtain the smallest evidence set that answers the hypothesis,
inside the window and without collecting unnecessary data. **Artefact:** an
evidence pack per hypothesis stating what was observed, when, from which agreed
source, and which limits were respected. **Stop condition:** a stop condition is
crossed, the system behaves unexpectedly, or the only available proof requires
a prohibited state change.

Prefer a lab copy or non-destructive observation when it answers the same
question. Evidence is not a trophy: collect only what proves the claim, store it
per the data-handling plan, and never move it into an unapproved channel. If the
evidence does not support the claim, downgrade or remove the finding — do not
patch the wording to fit the evidence.

### P8 — Impact reasoning

**Purpose.** Translate a confirmed observation into a consequence for a named
business process. **Artefact:** a ranked finding whose assumptions are explicit.
**Stop condition:** the impact story depends on an out-of-scope system or an
unapproved assumption; return to P6 and label the gap.

Four factors do most of the work: **exposure** (who can reach it),
**prerequisites** (what an intruder needs first), **impact** (what process is
affected), and **compensating controls** (what already limits harm). Two
findings with the same technical classification deserve different priorities
because their contexts differ. A theoretical chain must stay labelled
theoretical. Conversely, a control that stopped progress is a positive finding
worth recording — reports should not be failure-only documents.

---

## The back end: from claims to change

### P9 — Documentation

**Purpose.** Preserve a reviewable path from observation to claim so a second
person can audit the work. **Artefact:** a phase log, finding cards, and an
evidence index with a chain of custody. **Stop condition:** the claim outruns the
evidence; mark the gap as an assumption or return to validation.

Separate observed fact, inference, and recommendation in writing. Keep the
phase log current during the engagement, not reconstructed afterwards: it records
decisions, who approved them, and what was deferred. Documentation is the bridge
between a technical result and a defensible report; skipping it makes the final
review a memory exercise.

### P10 — Reporting

**Purpose.** Convert evidence into decisions for two audiences: a manager who
needs a two-minute summary and an engineer who needs reproducibility.
**Artefact:** a draft, a factual-review record, and a final report.
**Stop condition:** the client disputes a fact — hold publication until it is
reconciled.

Each finding should state the asset, the observed fact, the separated inference,
prerequisites, business impact, a severity rationale built from the four
factors, realistic remediation options, an owner, and a retest criterion.
Include what worked. Disagreement about a label is usually disagreement about an
unstated premise; make the premise visible rather than arguing about the word.

### P11 — Remediation dialogue

**Purpose.** Turn recommendations into agreed actions with owners, dates, and
acceptance decisions. **Artefact:** a remediation plan and a record of any risk
accepted instead of fixed. **Stop condition:** no owner accepts the action or
the alternative; hold for a risk-owner decision.

Offer options with trade-offs rather than a single instruction: remove the
exposure, restrict it by network and role, or accept the risk with a named owner
and review date. This is a conversation, not a lecture. The tester supplies
context and consequences; the organisation decides what is proportionate to its
own constraints.

### P12 — Retesting

**Purpose.** Confirm that the agreed criterion is met and capture lessons for
the next engagement. **Artefact:** retest results, an updated risk register, and
a short lessons-learned note. **Stop condition:** the criterion is unmet, or the
evidence has not been archived or destroyed as agreed.

Retest the specific criterion from the original finding, not "the whole system
again". Record one of four outcomes: fixed, partially fixed, accepted, or not
fixed. Close only when both sides agree in writing that the work ended and the
evidence was handled as promised. Every closure feeds the next P1 with sharper
scope and better communication.

---

## Common reasoning errors

These are mistakes of *thinking*, distinct from the social mistakes listed
later. Each one produces a plausible-looking but weak conclusion.

| Error | How it looks in notes | Correction |
|---|---|---|
| Authority by inference | "They asked, so it must be approved" | Require a named, empowered signatory |
| Source laundering | A blog claim repeated as a fact in the inventory | Record source, date, and confidence; keep inference separate |
| Tool verdict | "Scanner says critical, therefore critical" | State exposure, prerequisites, impact, and controls |
| Correlation as causation | Two observations appear together, so one caused the other | Write a hypothesis and seek disconfirming evidence |
| Confirmation bias | Only evidence supporting the favourite claim is kept | Add a "contradicting evidence" column and fill it honestly |
| Availability bias | The last interesting finding dominates the ranking | Rank against the written model, not memory |
| Prerequisite blindness | Impact assumes access the intruder does not have | List prerequisites explicitly before ranking |
| Scope creep by curiosity | "One more check" on an unexplained asset | Hold and ask the owner |
| Chain inflation | A theoretical path written as observed access | Label each step observed, assumed, or untested |
| Evidence hoarding | Exporting more data than the question needs | Collect the minimum that answers the hypothesis |
| Sunk-cost escalation | Continuing after a stop condition to "finish properly" | Stop, notify, record; resume only with authorisation |
| Silence as agreement | No objection to a draft, so it must be accepted | Obtain explicit factual confirmation before publishing |

---

## Three fictional cases

These cases contain no technical procedure. They show how judgment changes when
conditions change.

### Case 1 — The compressed timeline

**Context.** Northwind Academy, a fictional training provider, requests an
assessment of one public application and one staff interface. It has six working
days, two named contacts, and a lab copy of the application.

**Compressed timeline.** Day 1: authorization review reveals that a customer
portal on the same domain is operated by a partner; the tester asks for it to be
excluded in writing. Day 2: planning fixes a two-hour daily window, a stop rule
for service instability, and a data-handling plan. Day 3: passive gathering
produces a source register with low-confidence items. Day 4: active gathering
confirms the staff interface is reachable only from the agreed test segment; a
legacy entry in the inventory has no owner, so it is held. Day 5: two hypotheses
are validated in the lab copy, with timestamps and no production state change.
Day 6: the draft is reviewed factually, one severity rating is corrected after
the client explains a role restriction, and the report is published with the
held asset listed as an open question.

**Explicit decisions.** Exclude the partner portal; hold the unowned asset rather
than investigate it; validate in the lab; publish only after factual review;
record the control that limited external reach.

**What this teaches.** A short timeline increases the need for gates, not
decreases it. Most of the important decisions were administrative or analytical;
none required a clever technique.

### Case 2 — The unexpected out-of-scope discovery

**Context.** Harbour Clinic, a fictional health service, authorises an
assessment of a single application endpoint. During active gathering, the
tester finds that the address also answers for a scheduling system owned by a
partner organisation.

**Decision point.** The finding is interesting and could change the impact
story. Continuing would generate traffic against a system nobody authorised.
The tester records the observation, marks `HOLD-1`, and stops active checks
against that address. The client is offered three concrete options: obtain
written permission from the partner, test a dedicated address or staged copy,
or exclude the scheduling system and record it as a known dependency.

**Resolution.** The client chooses exclusion for this engagement and asks for a
separate partner engagement later. The report states the dependency and the
decision; it does not imply the partner system was assessed.

**What this teaches.** Shared infrastructure is the classic hidden boundary.
Ownership must be proven from the scope, not inferred from a name or an address.
Offering options turns a blocker into a decision the client can actually make.

### Case 3 — The report rejected for weak evidence

**Context.** Ridgeway Logistics, a fictional freight company, receives a draft
containing a "critical" finding based on a version string in a public document.
The evidence pack has no timestamps, the impact paragraph reads as inference but
is presented as fact, and no retest criterion is stated.

**Decision point.** The tester does not defend the label or quietly delete the
finding. They return to P6 and rebuild the hypothesis: supporting evidence,
contradicting evidence (segmentation observed in the inventory), prerequisites
(an authenticated position), and the affected process. Lab validation provides
a timestamped record. The rating becomes *medium* with a written rationale, the
inference is clearly separated, and a retest criterion is added. The client
reviews the corrected card, accepts the rating, and assigns an owner.

**What this teaches.** A rejected report is usually an evidence and reasoning
failure, not a writing failure. Rebuilding the chain from hypothesis to claim is
faster and more honest than defending the original wording.

---

## Practice by phase

Answer before opening each key; the goal is to rehearse decisions, not recall
vocabulary. Fourteen questions are grouped by the part of the map they exercise.

### Permission and entry questions

**Q1.** A manager says "include our other website too" halfway through the
engagement. What is your next move?

**Q2.** The person who hired you is enthusiastic but cannot show authority to
approve a production test. What do you say?

<details>
<summary>Key: permission and entry</summary>

**A1.** Do not expand verbally. Request the change in writing, check ownership of
the new target, agree a window and contact, update the scope statement, and only
then proceed. If that cannot happen, leave it out of scope.

**A2.** "I'm happy to proceed once I have written authorisation from someone
empowered to approve this system." Offer a lab-only alternative if useful;
enthusiasm is not authority.

</details>

### Gathering and inventory questions

**Q3.** A passive source mentions an undisclosed subsidiary. Do you investigate
it actively?

**Q4.** A public PDF lists staff names and a software version. How is it recorded?

**Q5.** Active gathering reveals a host missing from the client's register. What
are the two correct steps?

**Q6.** Why record the time and source address of each active check?

**Q7.** The inventory shows an asset you cannot map to any scope entry. Which
branch of the diagram applies?

<details>
<summary>Key: gathering and inventory</summary>

**A3.** No active work. Log it in the source register as an observation and ask
whether the subsidiary is in scope. Silently following it is scope drift.

**A4.** With the exact source, the date seen, a confidence label, and a note that
it is hypothesis material only — not proof of a weakness.

**A5.** Mark it unexplained and hold; ask the engagement contact to confirm
ownership. Do not probe it further until the answer is written.

**A6.** So the client can correlate activity with logs, separate your traffic
from an intruder's, and reconstruct exactly what happened during review.

**A7.** `HOLD-1`: ownership or provenance is unresolved. The next step is a
client decision, not more testing.

</details>

### Reasoning and validation questions

**Q8.** A scanner marks a component critical, but it is reachable only from an
isolated segment and needs an authenticated position. How do you write the
hypothesis?

**Q9.** Why is dropping a hypothesis a valid outcome?

**Q10.** The rules prohibit state changes. How can impact still be established?

**Q11.** A stop condition is crossed mid-check. What are the three actions in
order?

**Q12.** A control blocked your progress. Is that a finding, and how does it
affect the report?

<details>
<summary>Key: reasoning and validation</summary>

**A8.** State the candidate weakness, the evidence, the reachability limit, the
prerequisites, the compensating control, and a preliminary priority with a
reason. Do not copy the scanner label as the conclusion.

**A9.** A test is a filter. Reporting noise hides findings that matter; a
recorded rejection shows the filter worked and makes the boundary visible.

**A10.** Use a lab copy or non-destructive observation: configuration records,
screenshots of an exposed interface, or a documented access path. Answer the
question without changing production state or collecting extra data.

**A11.** Stop the activity immediately; notify the named contact; record what
happened and when. Do not resume until authorisation is restored in writing.

**A12.** Yes — a positive finding. It shows a control works, supports
prioritisation, and prevents a failure-only report.

</details>

### Reporting and closure questions

**Q13.** The client disputes a severity label after the draft. What do you
change?

**Q14.** Retesting shows the criterion is still unmet. What happens next?

<details>
<summary>Key: reporting and closure</summary>

**A13.** Reopen the hypothesis and premise, not the label. Correct the report if
the reasoning was wrong; if you disagree, record the client's position and the
premises explicitly. Never delete a finding to avoid a conversation.

**A14.** Record "not fixed", return to the remediation dialogue for a new owner
and criterion, and keep the risk entry open. Do not publish closure.

</details>

---

## Common mistakes to memorise

- **Tool-first testing.** Starting with a tool and writing the scope later.
- **Verbal permission.** Treating enthusiasm as authorisation.
- **Silent scope drift.** Following an interesting lead onto a third party.
- **Source laundering.** Repeating a blog claim as an observed fact.
- **Counting instead of ranking.** Reporting totals instead of consequences.
- **Chain inflation.** Calling a theoretical path demonstrated access.
- **Evidence hoarding.** Collecting more data than the question requires.
- **Stop-condition amnesia.** "One more check" after the alarm has sounded.
- **Report dump.** A long appendix with no executive summary.
- **No retest.** Declaring victory without verifying the agreed criterion.

---

## Reusable templates

Copy these into your notes. They are structures, not completed work; their value
comes from being filled in honestly at the time.

### Phase log template

```
Engagement:      [name / version]
Date & time:     [local time and timezone]
Phase:           [P1..P12]
Purpose this phase:   [one sentence]
Artefact produced:    [name and location]
Decision made:        [what, by whom, when]
Evidence / source:    [reference, date, confidence]
Stop / hold check:    [none | STOP-A/B | HOLD-1/2, reason]
Outstanding:          [decision needed, owner, due]
Next phase & gate:    [phase name + condition to pass]
```

### Hypothesis and finding cards

| ID | Claim | Supporting evidence | Contradicting evidence | Prerequisites | Compensating controls | Process affected | Priority + reason | Decision |
|---|---|---|---|---|---|---|---|---|
| H-01 | | | | | | | | test / drop |
| F-01 | | | | | | | | confirm / downgrade |

### Daily status line

```
Phase: [n/12] | Progress: [one line] | Decisions needed: [one line]
Holds/stops: [one line] | Next gate: [one line]
```

### Retest row

| Finding ID | Original criterion | Result | Evidence ref | Risk register updated | Closed by |
|---|---|---|---|---|---|
| F-01 | | fixed / partial / accepted / open | | yes / no | |

---

## Glossary

| Term | Plain-language meaning |
|---|---|
| **Scope** | The exact list of systems you are permitted to assess |
| **Rules of engagement (RoE)** | How, when, and with which limits the work may happen |
| **Stop condition** | An agreed event requiring work to halt and a contact to be notified |
| **Hold** | A pause pending a named decision; not a quiet deferral |
| **Artefact** | A record handed from one phase to the next |
| **Passive gathering** | Learning from public or supplied material without interacting with targets |
| **Active gathering** | In-scope verification performed inside the agreed window |
| **Enumeration** | Building a coherent inventory and resolving mismatches into questions |
| **Hypothesis** | A specific, falsifiable claim with evidence and prerequisites attached |
| **Compensating control** | An existing safeguard that reduces practical impact |
| **Chain of custody** | A record of who handled evidence, when, and how |
| **Retest criterion** | The observable condition that proves a fix worked |

---

## References and verification

- **PTES (Penetration Testing Execution Standard)** — a widely referenced
  engagement-phase model; verify the current revision and note that terminology
  differs across frameworks. Check `pentest-standard.org` before treating any
  phase list as canonical.
- **NIST SP 800-115**, *Technical Guide to Information Security Testing and
  Assessment* — general planning and assessment guidance, published in 2008;
  check its current status and any successor documents before relying on it.
- **OWASP ASVS and OWASP Testing Guide** — web-application-focused references.
  Both are versioned; confirm the current release rather than quoting an older
  checklist.
- **MITRE ATT&CK** — a living knowledge base of adversary behaviour useful for
  structuring *defensive* reasoning; it is not a set of instructions. Record the
  snapshot date when citing it.
- **OffSec PEN-200 page** — checked **27 Nov 2026**; it presents OSCP and OSCP+.
  Program details change. Verify duration, format, validity, and renewal terms
  on the official page before making study or purchase decisions; this article
  asserts none of them as permanent fact.
- **Your organisation's policies and the signed RoE** always take precedence over
  any public methodology. When they conflict, stop and ask.

This article is an independent study aid. It is not legal advice and does not
replace an authorised engagement agreement, official course material, or a
qualified professional's judgement.

## See also

- [Scope, Authorization & Ethics](scope-and-ethics.md)
- [What Is OSCP](what-is-oscp.md)
- [OSCP vs CEH, CPENT & OSCP+](oscp-vs-others.md)
- [Core Domains: Linux, AD, Web, Binary](../exam/core-domains.md)
- [Report Writing & Evidence](../exam/report-and-evidence.md)
- [Labs, CTFs & Cyber Ranges](../exam/labs-and-ranges.md)
- [A Practical Study Plan](../exam/study-plan.md)
- [OSCP Exam Format & Domains](../exam/exam-format.md)
- [Building a Safe Portfolio](../career/safe-portfolio.md)

Companion guides on the published site (placeholder URLs — replace with the
repository owner before deploying):

- [Methodology Map: From Scope to Report](https://siedysoes.github.io/csix-oscp/en/fundamentals/methodology-map.html)
- [Scope, Authorization & Ethics](https://siedysoes.github.io/csix-oscp/en/fundamentals/scope-and-ethics.html)
- [Report Writing & Evidence](https://siedysoes.github.io/csix-oscp/en/exam/report-and-evidence.html)
