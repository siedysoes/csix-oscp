# Report Writing & Evidence

> **Independent, unofficial study resource.** OSCP, OSCP+, PEN-200, OffSec,
> Kali, and other credential or product names are trademarks of their owners.
> This site is not affiliated with or endorsed by OffSec and contains no
> official courseware, exam dumps, or reproduced labs. Everything here assumes
> a lab you own or a system covered by explicit written permission. This
> article teaches **process, judgment, evidence, and defense**: no commands,
> payloads, exploit steps, privilege escalation, evasion, pivoting procedures,
> or weaponization. It is education, not legal, financial, tax, or regulatory
> advice.

## Learning objectives

After working through this article you should be able to:

1. Explain why the report — not the activity — is the durable product of an authorized assessment.
2. Write for distinct audience layers without mixing executive decisions with engineer detail.
3. Assemble a finding with every field needed for a reviewer to accept, challenge, or act on it.
4. Grade evidence against a rubric and maintain a simple chain of custody.
5. Rank severity with a documented model that exposes its assumptions and confidence.
6. Describe reproduction conditions without publishing a weaponizable recipe.
7. Run a QA pass, manage a remediation dialogue, and close the loop with a retest record.

If you cannot do items 3, 4, and 5, you have collected observations but you
cannot yet defend them. That is the difference between *finding something* and
*producing evidence another person can review*.

---

## Why report writing is the actual craft

Technical work happens once; the report is read many times, by people who were
not present, long after details have faded. A screenshot in a folder is not a
finding. A tool label is not a risk rating. The craft here is the conversion
chain: **observation** (something noticed) → **evidence** (a traceable record of
it) → **inference** (what you think it means) → **finding** (claim, impact,
rating, and action, all reviewable).

Four habits make that chain survive scrutiny:

- **Separate fact from interpretation.** "The interface was reachable from the
  agreed segment on 12 Nov at 21:14 UTC" is a fact. "An intruder could change
  configuration" is an inference needing prerequisites and limits.
- **Write the question before the evidence.** Evidence collected without a
  question tends to be too much of the wrong thing — and creates handling problems.
- **Minimise, then corroborate.** One artifact that answers the question beats
  five that merely impress; two minimal records beat one dramatic one.
- **Make disagreement easy.** A reviewer should be able to point to a premise
  and say "this is wrong", not shrug at a wall of prose.

> **Dated exam caveat — read this first.** As checked on **27 Nov 2026**,
> OffSec's PEN-200 page presents OSCP and OSCP+ and is the authoritative place
> for credential information, but it is **not** a stable specification of report
> format, page limits, submission windows, grading rubric, permitted artifacts,
> or delivery workflow. This article states **no** exam reporting requirement as
> permanent fact. Verify the current exam guide, portal instructions, and any
> enrollment template; treat format, timing, scoring, and submission details as
> unverified until confirmed there. Structures here are professional patterns,
> not claims about any assessment's rules.

---

## Audience layers: one report, several readers

A report that serves everyone equally serves no one. Think in layers, and give
each layer a clear entry point.

| Layer | Question they arrive with | What they need from you | Writing choice |
|---|---|---|---|
| Executive sponsor | "Should I fund a fix, and how urgent is it?" | Business impact, top decisions, cost of delay | Two-minute summary, no tool names, no jargon |
| Risk or security manager | "How does this change our risk register?" | Rating rationale, affected process, owner, target date | Findings table with assumptions and dispositions |
| System owner / engineer | "What exactly is wrong here, and how do I verify the fix?" | Exact asset, observed condition, minimal reproduction description, retest criterion | Detailed finding plus evidence references |
| Auditor, legal, or privacy reviewer | "Was the work authorized, and did you handle data properly?" | Scope anchor, dates, method labels, data handling statement | RoE excerpt, evidence log, appendix on limitations |
| Future reader / retester | "What was true then, and what counts as fixed?" | Original evidence, criterion, and decision history | Versioned report, change log, retest record |

The practical rule is **progressive disclosure**: the summary stands alone, the
body supports it, and the appendices support the body. Never hide a material
caveat only in an appendix.

A useful test: ask a stranger to name the top three decisions from the summary,
and an engineer whether they could check a fix from the finding alone. If either
fails, rewrite.

---

## Report structure that carries weight

A defensible report is shaped like a funnel, not a dump. The order below is a
professional pattern; adapt it to whatever official or client template applies
to your context.

1. **Cover and metadata.** Engagement name, report version, date, author,
   distribution list, classification label, and a change log. Version numbers
   matter: a client may hold three drafts and one final.
2. **Executive summary.** Context, the small set of decisions needed, headline
   impact in business language, what worked, and any constraints that limit
   confidence. Keep it readable in two minutes.
3. **Scope and rules of engagement.** Inclusions, exclusions, test window,
   named authorizer, stop conditions, and prohibited actions — quoted or
   faithfully summarised from the signed document, not reconstructed from
   memory. Link this to the theme in
   [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md).
4. **Method and constraints.** Conceptual activity description, unavailable
   systems, assumptions, and data handling. Honest limitations belong here.
5. **Findings overview.** A compact table: ID, title, asset, rating, process,
   owner, status, and retest criterion — the manager's map.
6. **Detailed findings.** One card per finding, in overview order, with its own
   evidence references and reasoning.
7. **Positive findings.** Controls that worked, segmentation that held, alerts
   that fired. A failure-only report distorts the view of one's own defences.
8. **Assumptions, limitations, disagreements.** Explicit, named, dated. Record
   unresolved client disagreement here rather than deleting a finding.
9. **Remediation roadmap.** Options, trade-offs, sequencing, and owners — no
   commands or outcome promises.
10. **Appendices.** Evidence index, artifact handling statement, glossary,
    retest plan, and the change log if it is long.

The most common structural error is burying the answer: if page three is raw
observations, the reader has to do your job. Put conclusions early and show the
work afterwards.

---

## Anatomy of a finding

A finding is a small argument. Every field either supports the claim or makes
the claim actionable. Missing fields are where disputes grow.

| Field | What belongs in it | Failure mode if omitted |
|---|---|---|
| Finding ID | Stable identifier used in overview, cards, evidence log, and retest | People refer to "that screenshot thing" |
| Title | Neutral, business-readable, asset-tied | Sensational language destroys credibility |
| Scope anchor | Exact in-scope asset and the authority reference | Reader cannot tell whether the item was authorized |
| Classification | "Observed", "inferred", or "assumed" for the central claim | Guess reads as fact |
| When and from where | Date/time with timezone, agreed source or segment | No correlation with client logs; no time context |
| Evidence references | Evidence IDs from the log, redacted as agreed | Assertion without proof, or untraceable files |
| Prerequisites | What would need to exist before this mattered | Hidden assumption inflates risk |
| Affected process | Which business function or data is implicated | Engineers fix a component nobody uses |
| Impact statement | Consequence in business terms, not tool output | "Critical vulnerability" with no decision value |
| Severity and rationale | Rating, model used, factor-by-factor reasoning, confidence | Label invites argument with no premises to discuss |
| Compensating controls | Existing safeguards that reduce practical impact | Overstated likelihood |
| Remediation options | Two or three realistic choices with trade-offs | "Patch it" with no plan or owner |
| Owner and target | Role or name plus agreed date | Nobody is accountable |
| Retest criterion | Specific observable condition that counts as fixed | "Fixed" is asserted, never verified |
| Status / disposition | Open, accepted, deferred, closed, disputed | Findings silently disappear between versions |

Two points deserve emphasis. The **scope anchor** is not bureaucracy: it lets an
auditor prove the work was authorized. The **classification** field is the
cheapest defence against overstatement — label an inferred claim as inferred and
name the evidence it rests on.

Titles deserve care. Write "Configuration interface reachable from internal test
segment", not a challenge or a joke. Reports get forwarded to people you will
never meet; neutral language travels well.

---

## Evidence quality and chain of custody

Evidence is not "a file". It is a file **plus** the story of where it came from,
when it was captured, who handled it, and what question it answers. Grade it
against a rubric before promoting it into a finding.

| Dimension | Weak (0) | Adequate (1) | Strong (2) | Why it matters |
|---|---|---|---|---|
| Relevance | Interesting but unrelated | Relates loosely to the finding | Directly answers the written question | Prevents impressive-but-useless artifacts |
| Traceability | No source or time | Source and time noted | Source, time, timezone, and scope anchor recorded | Enables log correlation and audit |
| Authenticity | Unclear origin | Captured in the agreed environment | Captured there with the agreed method label and corroborated | Reduces doubt about provenance |
| Completeness | Cropped or context-free | Enough context to read | Context plus what is deliberately excluded | Avoids misleading partial views |
| Minimality | Contains unrelated or sensitive data | Some extraneous detail | Only what the question needs; redacted consistently | Protects privacy and handling agreements |
| Integrity | Untracked copies | Named file with a basic record | Integrity value recorded, transfers logged, storage agreed | Supports "this is the same artifact" claims |
| Reproducibility | Single unrepeatable glimpse | Another person can read the record | Another person can check the condition from the description | Makes defender verification possible |

The ladder is simple: an **assertion** is not evidence; an **annotated artifact**
is the minimum usable level; an artifact plus an **independent corroborating
record** is strong; a **condition another person can check safely** closes the
loop at retest. Do not let a dramatic artifact skip the ladder.

**Chain of custody** is a compact history per item: an ID, who captured it,
when (timezone), from which agreed source, under which method label, where it is
stored, who transferred it, and what happens at retention or destruction. It
need not be elaborate; it must survive a second reader.

Handling rules agreed during scoping take precedence. Keep evidence in the
client-approved repository and reference it by ID; redact personal or
third-party data before circulation and say that you did. Never paste raw
artifacts into public channels, chat threads, personal notes, or a portfolio —
a theme in [Building a Safe Portfolio](../career/safe-portfolio.md).

---

## Severity reasoning with explicit assumptions

A severity label is a compressed argument. The label is useful only if the
argument is recoverable. Use a documented model — the client's scale if they
have one, otherwise a simple qualitative model stated in the report — and show
the factor-by-factor reasoning for each finding.

| Factor | Question to answer | What raises the rating | What lowers it |
|---|---|---|---|
| Exposure / reachability | Who can reach the condition in practice? | Broad, unauthenticated, external reach | Internal-only or isolated segment, as observed |
| Prerequisites | What must an actor have or know first? | Nothing beyond normal access | Privileged account, rare configuration, physical presence |
| Impact | What business process or data is affected? | Administrative control, widespread data, safety-relevant process | Trivial or unused function, no sensitive data |
| Compensating controls | What already limits harm? | None, or controls that are unmonitored | Segmentation, role separation, effective detection |
| Scope and confidence | How well is the claim supported, and where does it apply? | Corroborated across the agreed scope | Single observation, narrow sample, low confidence |

Write the rating as a paragraph: "Rated **medium** under the four-factor model
stated in Section X. Exposure is limited to the internal test segment;
prerequisites include an authenticated account; impact concerns an
administrative function that can change configuration; compensating controls
include network restriction but no role separation. Confidence is moderate:
one observed instance, corroborated by the configuration record. **Assumption:**
the interface is not reachable from external networks as observed on 12 Nov;
if that assumption fails, re-rate upward."

That last sentence is the mark of mature reporting. An **assumption** is a
premise you could not verify within scope or time; state it, why you used it,
and what would change the rating. This is not hedging — it gives the client a
controlled way to challenge you. A scanner number is an input, never a
conclusion.

Keep three ideas distinct: **severity** (consequence in context), **likelihood**
(plausibility given prerequisites and controls), and **confidence** (evidence
strength). A high-impact finding with thin evidence needs verification; it is
not a proven high-severity incident.

---

## Report workflow with stop, hold, and publish branches

The diagram describes document decisions, not technical actions. A **STOP**
means no further work on the item and a recorded reason; a **HOLD** means pause
until a named person decides; **PUBLISH** means the final version may be issued
under the agreed handling rules.

```
              Observation in working notes
                          |
                 [Scope anchor exists?]
                    NO /          \ YES
              [ STOP ]             [Question written down?]
              exclude,              NO /          \ YES
              record why      [ HOLD ]          [Evidence graded?]
                                back to            NO /        \ YES
                                notes        [ HOLD: collect    [Facts vs inference
                                              minimum or drop ]  separated?]
                                                                  NO /      \ YES
                                                         [ HOLD: rewrite ]  [Severity factors
                                                                             + assumptions?]
                                                                              NO /      \ YES
                                                                     [ HOLD: rate later ] [Minimal + redacted?]
                                                                                          NO /       \ YES
                                                                              [ HOLD: redact ] [QA second reader?]
                                                                                               REJECT /   \ PASS
                                                                                          [ HOLD: fix ] [Client factual review?]
                                                                                                        NO /        \ YES
                                                                                          [ HOLD: draft   [ PUBLISH final ]
                                                                                            only, marked ]        |
                                                                                                              v
                                                                                                   Retest record -> closure

  STOP also triggers immediately if: authority is absent, a stop condition is
  crossed, an out-of-scope system is encountered, or unexpected sensitive data
  is exposed. Notify the named contact; do not "just finish the note".
```

Notice that publication is the *last* branch, after client factual review. A
draft may be shared for review, but it should be marked as draft and versioned
so nobody mistakes it for the final record.

---

## Describing reproduction without publishing a recipe

A defender needs enough detail to verify a condition, while a circulated report
must not become an instruction sheet. Resolve this by describing **conditions
and expected observations**, not an ordered procedure.

**Include:** the affected asset, the state that made the condition possible,
prerequisites, source and time of observation, the minimal result, and a safe
verification criterion. **Exclude:** exact inputs, sequencing, tool-specific
parameters, or any detail whose main effect is making the claim repeatable by a
hostile reader. If an engineer genuinely needs a detail, put it in a
client-restricted appendix under the agreed rules — never in a public write-up.

A useful sentence pattern is: "Under the described configuration, the
interface was observed to be reachable from the agreed internal test segment;
the client can verify the current state by checking reachability from that
segment against the retest criterion." That tells the defender what to check
without turning the report into a manual for misuse.

Reason from architecture and evidence rather than narrating a journey. An
**access-path map** that says "entry point A, trust boundary B, asset C,
control D would stop further movement" communicates blast radius without
teaching execution. Label anything not directly observed as theoretical. For
conceptual background on the domains that often produce findings, see
[Core Domains: Linux, AD, Web, Binary](core-domains.md); the emphasis there, as
here, is on evidence questions and defence rather than steps.

---

## Executive summary and remediation dialogue

The executive summary is not a shortened report; it is a different artifact.
Six sentences often suffice: why the work was done, what was in scope, the
decisions needed, the business consequence in plain language, which controls
worked, and what the client must decide next. Avoid unexplained acronyms,
percentages without a denominator, and "critical" without business context.

Close with a request, not a boast: "We recommend deciding ownership for F-02 and
F-05 this month and reviewing the acceptance decision for F-07 at the next risk
meeting." Findings become a conversation with an agenda.

**Remediation dialogue** turns a finding into a change. Offer options, not decrees:

- **Remove or disable** the unnecessary exposure — often cheapest, sometimes
  operationally awkward.
- **Restrict or separate** access by network and role — preserves function,
  needs ongoing maintenance.
- **Detect and respond** where removal is not feasible — needs monitoring and
  an owner who watches alerts.
- **Accept with a named owner and review date** — legitimate when the cost of
  change exceeds the risk, but it must be recorded, not implied.

For each option, state the trade-off, who can approve it, and what would prove
it worked. Then listen: client engineers may know a compensating control you
could not see. If their information changes the facts, update the report. If you
disagree, keep the reasoning visible and record their position.

---

## QA review and retest records

QA is a second pass by someone who did not write the finding. **Factual QA**
checks scope anchor, dates, evidence IDs, prerequisites, rating premises, and
fact-versus-inference separation. **Editorial QA** checks title neutrality,
audience fit, terminology, redaction, version number, and whether every finding
has an owner and retest criterion. Add the "hostile reviewer" test: *what is the
strongest objection, and have we answered it?*

QA produces a tracked change list, not silent edits. If a finding is dropped,
record why; a clean change log is often more persuasive than a polished draft.

A **retest** checks the original criterion, not "the whole system again". It is
a separate, authorized activity with its own window and record. Results fall
into fixed, partially fixed, accepted risk, or not fixed — with supporting
evidence and a date. Closure is written: both parties agree on status and on
evidence handling.

| Finding ID | Original retest criterion | Result | Evidence ID | Assumption revisited | Risk register updated | Closed by / date |
|---|---|---|---|---|---|---|
| F-01 | Interface not reachable from agreed internal segment | | fixed / partial / accepted / open | | yes / no | |

Keep retest records with the original report version. A retest against a
criterion that has quietly changed is not a retest.

---

## Three fictional case studies

These cases contain no technical procedure. They show decisions under
constraint — the part of the craft that transfers between domains.

### Case 1 — The screenshot with no clock

**Context.** A trainee has one dramatic image showing a configuration page that
appears to expose sensitive settings. The image has no timestamp, no visible
source identifier, and no note of which segment it came from. The draft says
"critical exposure confirmed".

**Constraints.** The agreement requires client-repository storage, prohibits
unrelated data collection, and names a contact. The test window has ended.

**Decisions.** The reviewer marks the item **HOLD**, not publish. The trainee
adds an evidence ID, checks notes for capture time, and asks the contact to
confirm the source segment and whether a configuration record exists for that
date. One is found. The finding is rewritten with a neutral title, separated
fact and inference, a prerequisite, and a rating based on internal-only
exposure. The image is referenced by ID, stored in the agreed repository, and
cropped to remove unrelated personal data. No new activity occurs after the
window closes; confidence is labelled moderate.

**What this teaches.** A convincing image without provenance is an assertion
with decoration. When the window closes, qualify the record and ask for
corroboration — never reopen activity informally.

### Case 2 — The inflated "critical"

**Context.** A scanner label says "critical" for a component in a lab copy of an
internal application. The draft repeats the label and proposes an urgent fix.
The client's security manager pushes back, noting the application is used by a
small team.

**Constraints.** The client's published rating scale applies. Access was
observed from an internal segment with an authenticated account; no external
reachability was demonstrated.

**Decisions.** The tester withdraws the label and writes the factors: exposure
internal only; prerequisite an authenticated account; impact limited to a team's
settings; controls include network restriction, with no role separation
observed. The rating becomes **medium**, with an assumption: "If external
reachability exists, re-rate." The client supplies evidence that a separate
control enforces role separation, so the tester updates the finding, keeps the
old version in the change log, and marks that control as client-provided. The
retest criterion becomes checking both controls still hold.

**What this teaches.** Severity inflation comes from treating a label as a
conclusion. Visible premises turn an argument about adjectives into a discussion
about controls.

### Case 3 — The scope dispute on the final draft

**Context.** After draft review, the client objects to a finding about a hosting
panel, saying a partner owns it and it was never in scope. The tester remembers
a verbal "yes, look at that too".

**Constraints.** The signed scope lists the application and excludes
partner-operated systems. The report is due shortly; the verbal note is not
written authorization.

**Decisions.** The tester does not argue. They quote the signed exclusion,
remove the item from the findings table, and move a short de-scoped observation
to an appendix with the reason and date. They issue a new version with a change
log entry, mark the prior draft superseded, and offer a written scope-change
path if the panel should be assessed later. Future verbal additions will be
confirmed in writing. No evidence from the disputed system is retained.

**What this teaches.** Written scope beats recollection. A versioned correction
protects both sides; silent deletion would hide a scope problem worth learning
from. See the
workflow in [Methodology Map: From Scope to Report](../fundamentals/methodology-map.md)
for where that gate belongs.

---

## Practice by section

Rehearse decisions, not vocabulary. Answer aloud before opening the keys.

### Evidence and findings (Q1–Q4)

**Q1.** An artifact is impressive but does not answer the written question. What do you do?
**Q2.** A finding title reads "We broke the admin panel". Rewrite it.
**Q3.** A client asks you to keep raw evidence on a public shared drive for convenience. Your agreement says client-approved repository only. What is your response?
**Q4.** You cannot determine whether a condition is observed or inferred. Which field resolves it, and what do you write?

<details>
<summary>Answer key — Q1 to Q4</summary>

**A1.** Exclude it from the finding. Either collect the minimum artifact that
answers the question within the window, or downgrade/drop the claim. "Interesting"
is not a grading category.
**A2.** Something neutral and asset-tied, for example "Administrative interface
configuration exposure observed from internal test segment". No triumph, no
joke, no tool name.
**A3.** Decline the public drive; point to the agreed handling clause and offer a
client-approved location or ID-only reference. Escalate the request if it
persists rather than silently complying.
**A4.** The classification field. Write "inferred" and name the evidence and
premises it rests on; if even the inference is unsupported, call it a working
hypothesis and keep it out of findings.

</details>

### Severity and assumptions (Q5–Q8)

**Q5.** Two findings have the same technical classification but different affected processes. Do they get the same rating? Why?
**Q6.** A scanner score is 9.8. What three questions must you answer before repeating that number?
**Q7.** You could not verify external reachability within the window. How do you write the rating?
**Q8.** The client says "only three people use it". What do you examine before changing the rating?

<details>
<summary>Answer key — Q5 to Q8</summary>

**A5.** Not necessarily. Impact depends on the business process, exposure,
prerequisites, and compensating controls. The model must be visible so the
difference is explainable.
**A6.** Is it in scope and reachable as observed? What prerequisites existed?
Which compensating controls or context change its practical meaning? The score
is an input, never the conclusion.
**A7.** Rate on verified factors, state the assumption that external reachability
was not observed, and name the condition that would trigger re-rating.
**A8.** The impact factor: what can those users do, what data can they change,
and what control separates them from other accounts? Headcount alone is not a
severity model.

</details>

### Review, publication, and closure (Q9–Q13)

**Q9.** The final report is due, but the client has not confirmed factual accuracy. Publish or hold?
**Q10.** A QA reviewer finds an evidence ID mismatch. Is that a cosmetic issue?
**Q11.** Is a description of reproduction conditions the same as a step-by-step procedure? Explain the boundary.
**Q12.** The client accepts a risk instead of fixing it. What must the record contain?
**Q13.** A retest says "looks fixed". What is missing?

<details>
<summary>Answer key — Q9 to Q13</summary>

**A9.** Hold the final version. Share a clearly marked draft for review, record
the review, and issue the final afterwards. Never surprise a client with a
material fact in the final document.
**A10.** No. It breaks traceability: a reader cannot connect the claim to the
artifact. Fix it and log the change.
**A11.** No. Conditions, prerequisites, and a safe verification criterion help a
defender; ordered inputs, parameters, and sequencing turn the report into a
recipe. Put necessary detail in a restricted appendix if the agreement allows.
**A12.** The accepted rating, the named owner, the review date, the rationale,
and the condition that would reopen the item — plus the client's confirmation.
**A13.** The original retest criterion, evidence ID, date, who verified, and the
result category. "Looks fixed" is not a record.

</details>

---

## Common mistakes worth memorising

- **Screenshot equals proof.** No timestamp, source, or question — just decoration.
- **Label equals rating.** Copying a tool's adjective without premises or assumptions.
- **Fact equals inference.** "I saw it" quietly becoming "therefore the whole network is exposed".
- **Everything is critical.** A flat report is the same as no prioritisation.
- **Recipe writing.** Over-detailed reproduction that teaches more than it defends.
- **Silent redaction.** Removing data without saying you did, or redacting inconsistently.
- **Unversioned drafts.** Three "final" files and no change log.
- **Appendix archaeology.** Hiding the limitation where nobody will read it.
- **Fix theatre.** Declaring success without checking the original criterion.
- **Memory-based scope.** Trusting a verbal "yes" instead of the signed document.

The antidote is the same: write the question, label the evidence, expose the
reasoning, leave an auditable record.

---

## Reusable templates

Copy these into your notes. They are structures; the value comes from filling
them honestly.

### Finding template

```
FINDING ID:      [F-xx]
TITLE:           [neutral, business-readable, asset-tied]
SCOPE ANCHOR:    [asset + authority reference]
CLASSIFICATION:  [observed / inferred / assumed]
WHEN / SOURCE:   [date, time, timezone, agreed source or segment]
EVIDENCE:        [E-xx, E-yy — location and redaction note]
QUESTION:        [what this evidence was collected to answer]
PREREQUISITES:   [what must exist before this matters]
OBSERVED:        [fact only]
INFERRED:        [interpretation, clearly separated]
IMPACT:          [affected business process, in plain language]
SEVERITY:        [rating + model + factor paragraph]
ASSUMPTIONS:     [what was not verified, and what would change the rating]
CONTROLS:        [compensating controls; who supplied the evidence]
OPTIONS:         [remove / restrict / detect / accept — with trade-offs]
OWNER / TARGET:  [role or name, agreed date]
RETEST CRITERION:[specific observable condition]
STATUS:          [open / accepted / deferred / closed / disputed]
```

### Evidence log

| Evidence ID | Question answered | Captured (date/time/TZ) | Agreed source | Method label | Storage location | Redaction | Integrity value | Handled by |
|---|---|---|---|---|---|---|---|---|
| E-01 | | | | | | | | |

### QA checklist

- [ ] Every finding has a scope anchor and a stable ID.
- [ ] Facts, inferences, and assumptions are visibly separated.
- [ ] Every claim has at least one traceable, graded evidence reference.
- [ ] Evidence is minimal, redacted, and stored per the agreement.
- [ ] Severity uses the stated model with factor reasoning and confidence.
- [ ] Each assumption names what would change the rating.
- [ ] Reproduction detail stops at conditions, not a recipe.
- [ ] Summary stands alone and contains no tool noise.
- [ ] Positive findings and limitations are included.
- [ ] Owner, target, and retest criterion exist for every open item.
- [ ] Client factual review is recorded; disagreements are preserved.
- [ ] Version and change log match the issued file.

### Executive summary skeleton

```
Asked:       [one sentence — what the client wanted to decide]
Scope:       [one sentence — what was and was not covered]
Headline:    [two or three business consequences, no tool names]
Decisions:   [the two or three actions you need from the reader]
Working well:[controls that held, in one sentence]
Constraints: [the limitation that most affects confidence]
Next:        [owner, date, and review point]
```

### Retest record

```
FINDING:      [F-xx]
CRITERION:    [verbatim from the original finding]
WINDOW:       [agreed dates, authorization reference]
RESULT:       [fixed / partial / accepted / open]
EVIDENCE:     [E-xx, date, source]
ASSUMPTION:   [still valid / changed — explain]
REGISTER:     [updated yes/no, by whom]
CLOSURE:      [agreed by, date, remaining actions]
```

The habit worth keeping: after every lab exercise, write one finding card and
one evidence log row, then swap with a partner for QA. Reporting becomes a skill
rather than an afterthought; see [A Practical Study Plan](study-plan.md). For
verification habits, see [OSCP Exam Format & Domains](exam-format.md); for lab
records, [Labs, CTFs & Cyber Ranges](labs-and-ranges.md).

---

## Glossary

| Term | Plain-language meaning |
|---|---|
| **Observation** | Something you noticed, before deciding what it means |
| **Evidence** | A traceable record that answers a specific question |
| **Inference** | An interpretation built from evidence and premises |
| **Finding** | A claim with impact, rating, evidence, action, and verification path |
| **Progressive disclosure** | Summary first, detail next, appendices last |
| **Chain of custody** | Who handled an artifact, when, from where, and under what rules |
| **Compensating control** | An existing safeguard that reduces practical impact |
| **Prerequisite** | What must already be true before a weakness matters |
| **Assumption** | A premise used because it could not be verified; named so it can be challenged |
| **Confidence** | How strong the evidence is, separate from severity |
| **Retest criterion** | The exact observable condition that proves a fix |
| **Disposition** | The agreed status of a finding: open, accepted, deferred, or closed |

---

## References and verification

- **OffSec PEN-200 / OSCP and OSCP+ information** —
  [offsec.com](https://www.offsec.com/courses/pen-200/), checked **27 Nov 2026**.
  Treat branding, eligibility, and program details as dated observations; verify
  the current exam guide and portal instructions for any report-format claim.
  This article states no exam requirement as permanent fact.
- **NIST SP 800-115, *Technical Guide to Information Security Testing and
  Assessment*** — general methodology guidance; check its current status and
  any successor revision.
- **PTES (Penetration Testing Execution Standard)** — a community reference for
  phases and report structure; verify the version, and treat it as a framework,
  not a rulebook.
- **OWASP ASVS and OWASP Testing Guide** — web-focused references for structuring
  evidence questions; check the current release.
- **MITRE ATT&CK** — a knowledge base of adversary behaviour for defensive
  coverage. Not instructions, and it does not assign your organisation's risk.
- **Your signed scope, rules of engagement, client reporting standard, and
  data-handling agreement** — always take precedence over public frameworks and
  this article.
- **Companion CSIX sites:** [CSIX Pentest](https://siedysoes.github.io/csix-pentest/),
  [CSIX ECSA](https://siedysoes.github.io/csix-ecsa/), and
  [CSIX CPENT](https://siedysoes.github.io/csix-cpent/) — independent resources
  with their own verification notes.

This is an educational article. It is not legal, financial, tax, or regulatory
advice, and it does not replace an authorized engagement agreement, official
course material, or a qualified professional's judgement.

## See also

- [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md)
- [Methodology Map: From Scope to Report](../fundamentals/methodology-map.md)
- [OSCP Exam Format & Domains](exam-format.md)
- [Core Domains: Linux, AD, Web, Binary](core-domains.md)
- [Labs, CTFs & Cyber Ranges](labs-and-ranges.md)
- [A Practical Study Plan](study-plan.md)
- [Building a Safe Portfolio](../career/safe-portfolio.md)
- [CSIX Pentest](https://siedysoes.github.io/csix-pentest/)
- [CSIX ECSA](https://siedysoes.github.io/csix-ecsa/)
