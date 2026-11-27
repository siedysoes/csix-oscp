# Next Certifications & Skills

> **Independent, unofficial study resource.** OSCP, OSCP+, PEN-200, OSEP,
> OSWA, OSWE, OSED, OSEE, OffSec, Kali, CISSP, CISM, CEH, CPENT, eWPT and other
> credential or product names are trademarks of their respective owners. This
> site is not affiliated with, endorsed by, or connected to any credential
> issuer and contains no official courseware, exam dumps, or reproduced labs.
> Every activity described assumes a lab you own or a system covered by explicit
> written permission. This article teaches **capability, evidence, and
> judgment** — it contains no commands, payloads, exploit steps, privilege
> escalation, evasion, pivoting procedures, or weaponization.
>
> **Catalogue observation checked 27 Nov 2026:** OffSec's PEN-200 page and
> courses catalogue listed the names below; the PEN-200 page also distinguished
> OSCP from OSCP+ and mentioned renewal paths. Names and policies change. Do
> not rely on remembered exam formats, prices, validity terms, CPE figures, or
> domain weights: verify on the issuer's page before spending money. Vendor
> statistics and learner quotes are **marketing claims**, not forecasts. This
> is education, **not legal, financial, tax, or regulatory advice**.

## Learning objectives

After working through this article you should be able to:

1. Distinguish a **capability gap** from a **credential gap** before choosing.
2. Translate a role goal into one observable behaviour and one piece of evidence.
3. Compare the OffSec follow-on names listed on the catalogue as of 27 Nov 2026 by the practice they signal, not prestige.
4. Explain what general and management credentials can and cannot prove.
5. Identify blue-team, detection, cloud, secure-coding, reporting, and communication skills that gate progress.
6. Use a route diagram with STOP, BUILD, and NARROW branches to study, defer, or change direction.
7. Design a 30-day experiment with an evidence gate and keep a skill-gap log.
8. Read issuer claims critically and give a reasoned "not yet".

If you cannot do items 1, 2, and 8, you are buying an exam in the hope that it
will manufacture skill. It will not: a credential samples capability at a point
in time, and is useful only when that slice resembles the work you want.

---

## 1. Decide what the next step is *for*

Finishing OSCP-level study creates a strange moment. You have demonstrated
persistence and practical problem solving in a controlled environment, yet the
next question from forums, recruiters, and colleagues is usually "which cert
next?" That question skips the only useful analysis: *what can I not yet do
reliably, and what would convince someone that I can?*

A **capability gap** is a behaviour you cannot yet perform: writing a scope
that names exclusions, explaining why a log does not prove what you think,
separating an observed fact from an inference in a report. A **credential gap**
is a missing certificate that a specific role, contract, or application filter
asks for. They can coincide, but they are not the same thing. If a job posting
names a credential, you have a credential gap. If you freeze when asked to
explain a trust boundary, you have a capability gap — and no badge will fix it
by itself.

The organising pattern is **goal → capability → evidence → option**. An option
may be a credential, a lab project, a standards document, a report sample, or
peer review. Credentials are things to investigate, not destinations. The map
serves a tester, an analyst, a developer, a cloud engineer, and a team lead.

Two rules keep it honest. Choose **one primary direction per cycle** with an
evidence gate, and treat every statement about an exam's format, price,
validity, or statistics as a dated observation requiring verification. That
applies to this article too.

---

## 2. Goal-to-next-step map

Read the first column as *what am I trying to become trusted with*, not as a
job title to collect. The evidence column is deliberately small: one artefact,
reviewable by another person, beats five half-finished courses.

| Goal | Capability that must be real | Evidence first | Options to investigate (verify with issuer) | STOP condition |
|---|---|---|---|---|
| First authorised testing role | Scope discipline, method, clear reporting | Lab scope, finding card, two-minute brief | Existing OSCP study; CEH or CPENT if a posting asks | No owned lab or written permission |
| Deeper web assessment | Request/response and authorisation concepts | Requirements-to-observation matrix with false positives | OSWA, OSWE; eWPT-style focus; OWASP ASVS | Cannot explain a control without tool output |
| Advanced multi-domain assessment | Identity, environment reasoning, bounded validation | Trust diagram naming the stopping control | OSEP; CPENT | Networking or host foundations shaky |
| Software-level weakness reasoning | Language concepts, documented uncertainty | Concept note on a defect class and its defence | OSED, OSEE | Prestige-driven; no secure-coding practice |
| Blue-team or detection work | Logging, triage, uncertainty labels | Signal note linking observation → response | OffSec defensive tracks; GIAC or CompTIA options | No logs or lab that generates them |
| Lead, advise, meet a contract | Risk language, control mapping, stakeholder brief | Control map plus executive brief matching an appendix | CISSP, CISM, governance families | Cannot name the decision to change |
| Cloud security | Shared responsibility, identity, configuration evidence | Responsibility split with log sources named | Provider credentials; cloud practitioner paths | No safe tenant |
| Developer / DevSecOps contributor | Threat modelling, secure review, readable findings | Feature threat model and reviewed code-review note | Secure-coding coursework; ASVS | Scanner report treated as the whole review |

The rule is **one row at a time**. Five gaps closed superficially produce
nothing a reviewer can examine; one closed with a dated artefact changes what
you can honestly claim.

---

## 3. What a credential proves — and what it does not

A credential is a **signal** a reader uses to filter, not a statement of
everything you can do. Its value depends on the reader. The table describes
signal families cautiously; requirements and policies need issuer verification.

| Credential family | Evidence of | **Not** evidence of | Verification note |
|---|---|---|---|
| OSCP / OSCP+, PEN-200 | Hands-on lab practice, persistence, baseline offensive reasoning | Authority to test real systems; consulting competence; skill years later | The page checked 27 Nov 2026 distinguishes the designations; verify current rules |
| OSEP | Advanced assessment scenarios in bounded environments | Permission against production; reporting skill | Read the current course page; ignore forum formats |
| OSWA / OSWE | Web depth in an issuer-defined lab | Secure coding; running an appsec programme | Confirm current names and levels |
| OSED / OSEE | Advanced software-level weakness concepts | Weaponization; legal authority; operational readiness | Concept level only; verify prerequisites |
| CISSP | Broad knowledge, widely recognised milestone | Hands-on performance or deep specialism | Confirm requirements with the issuer |
| CISM | Governance and management perspective | Technical testing ability | Verify eligibility and renewal |
| CEH / CPENT | Vendor-defined breadth or practical signal | Vendor-neutral superiority; reasoning beyond the sample | Catalogue changes; check exact name |
| eWPT-style web | Commercial web-focused practice | Practitioner equivalence without your own evidence | Verify provider and name |
| Defensive / detection credentials | Structured monitoring or response knowledge | Ability to tune an unseen environment | Check coverage against public frameworks |

Every credential measures an *issuer-defined* sample. Ask: who defined it, who
reads the result, and what artefact accompanies it? Vendor percentages about
confidence or promotion are marketing claims with self-selection problems.
Replace them with two questions: *which postings list this?* and *what work
can I show alongside it?*

---

## 4. A route-selection diagram with stops

This is a **decision** diagram, not a technical procedure. Each branch asks
about readiness or intent. The stop boxes are deliberate: they mark points
where continuing would waste money, replace evidence with marketing, or cross
an authorisation boundary.

```
                    +-------------------------------------+
                    |  OSCP-level practice completed      |
                    +------------------+------------------+
                                       v
                    +-------------------------------------+
                    | Can I name the work I want next     |
                    | WITHOUT naming a credential?        |
                    +----+--------------------------+-----+
                         |NO                        |YES
                         v                          v
           +--------------------------+  +---------------------------+
           | STOP: choosing badges   |  | Do I have a safe lab,      |
           | to decide my goal for me|  | clear scope, and reviewer? |
           +------------+-------------+  +---+-------------------+---+
                        |                   |NO                 |YES
                        |                   v                   v
                        |      +----------------------+  +----------------+
                        |      | STOP: build a safe   |  | Can I name ONE |
                        |      | environment and get  |  | behaviour I    |
                        |      | written authority    |  | cannot do yet? |
                        |      +---------+------------+  +---+--------+---+
                        |                |                  |NO      |YES
                        |                +----(return)------+        v
                        |                                +-------------------+
                        +-----------(return)-------------| BUILD: one artefact|
                                                         | scope + finding    |
                                                         | + short brief      |
                                                         +---------+---------+
                                                                   v
                                +----------------------------------------------+
                                | Is the gap mainly offensive, defensive, or  |
                                | governance / communication?                  |
                                +---+---------------+---------------+----------+
                                    |               |               |
                                    v               v               v
                        +----------------+ +----------------+ +----------------+
                        | NARROW: web,  | | NARROW: blue   | | NARROW: risk,  |
                        | cloud, identity| | team, detection| | reporting,     |
                        | or software   | | or cloud defence| | communication  |
                        +-------+--------+ +-------+--------+ +-------+--------+
                                |                 |                  |
                                +--------+--------+--------+----------+
                                         v
                       +--------------------------------------------+
                       | EVIDENCE GATE: can another person follow   |
                       | my reasoning from the artefacts alone?      |
                       +----+-------------------------------+-------+
                            |NO                             |YES
                            v                               v
                    +-------------------+      +-----------------------------+
                    | Revise, narrow,   |      | Match issuer objectives to  |
                    | or defer this     |      | a real role, then decide:   |
                    | cycle             |      | study / defer / change path |
                    +---------+---------+      +-----------------------------+
                              +-----------(loop to gate)----------------+
```

The loops are intentional: the gate cannot be skipped by buying an exam. If it
fails, narrow the goal or improve the artefact — not buy a harder credential
and hope it creates evidence retrospectively.

---

## 5. OffSec follow-on tracks: read the catalogue, not a forum

These names appeared on the PEN-200 page and catalogue checked **27 Nov 2026**.
This is a dated observation, not a promise that structure or policies are
unchanged.

| Name as listed | Course code as listed | Direction it signals | Good fit when | Defensive counterpart to study alongside |
|---|---|---|---|---|
| OSEP — OffSec Experienced Penetration Tester | PEN-300 | Advanced, multi-domain assessment practice | You can already explain scope, networking, identity, and host concepts and want deeper bounded scenarios | Trust-boundary review and control-effectiveness questions |
| OSWA — OffSec Web Assessor | WEB-200 | Web-application assessment | Application behaviour dominates your current alerts or project work | Requirements validation and false-positive analysis |
| OSWE — OffSec Web Expert | WEB-300 | Deeper web-focused practice | You have built a web evidence artefact and want to extend it | Secure design review and regression thinking |
| OSED — OffSec Exploit Developer | EXP-301 | Software-level weakness reasoning | You enjoy program behaviour and can document uncertainty precisely | Secure coding, patch verification, and safe lab handling |
| OSEE — OffSec Exploitation Expert | EXP-401 | Advanced software-level study | You have sustained OSED-level practice and a specific learning reason | Defensive research documentation and controlled disclosure ethics |
| OSDA / OSTH / OSIR | SOC-200 / TH-200 / IR-200 | Defence, threat hunting, incident response names listed in the same catalogue | Your role is analytical or operational rather than assessment-led | Direct: they are themselves defensive directions |

Three cautions. **Sequence is a decision, not a ladder**: catalogue ordering
says nothing about your job. An analyst may gain more from a defensive track;
a web-focused tester may need OSWA-style depth first. The issuer's page also
contains promotional language and learner quotes — claims about other people's
experience. Its statements about designation differences and renewal paths are
**dated**; read them at the source, never from memory.

For software-level tracks, stay conceptual: *why does this defect class occur,
what evidence would confirm it in a lab, and how would a defender verify the
fix?* Authorisation governs the lab as much as a client engagement.

### Companion reading

- [Scope, Authorization & Ethics](https://siedysoes.github.io/csix-oscp/#/en/fundamentals/scope-and-ethics)
- [Report Writing & Evidence](https://siedysoes.github.io/csix-oscp/#/en/exam/report-and-evidence)

---

## 6. Broader credentials: CISSP, CISM, CEH, CPENT, eWPT-style web focus

These families answer different questions from the OffSec tracks. Compare by
the decision they help someone make, not by difficulty or prestige.

**CISSP** is a broad, management-recognised milestone. It helps when a role
needs common language across domains or a contract filter asks for it. It does
not show that you can produce a defensible lab finding; pair it with report
practice if that is the real gap.

**CISM** sits closer to governance and may suit a lead explaining risk appetite
and control ownership. It does not prove technical assessment ability or the
habit of challenging a premise in a findings review.

**CEH** is a vendor-defined breadth credential that often appears in entry
filters; some employers ask for it, others ignore it. Reject absolute
"vendor-neutral" arguments in either direction. **CPENT** is positioned as a
practical vendor offering; confirm its current name and status with the issuer.
Neither grants permission to test systems.

**eWPT-style web credentials** are a category label, not one stable object.
Providers reorganise names. Ask whether the material makes you produce web
assessment evidence — a requirements matrix, a false-positive note, a reviewable
finding — or merely recognise terminology.

Decide by collecting three real job descriptions and highlighting credential
requirements. A name in all three is a filter to investigate; a name in none is
a private learning goal where the artefact carries the weight. Never let a
vendor's "most respected" claim substitute for that research.

---

## 7. Skills that no badge replaces

Credentials sample; work reveals. The following skills appear across almost
every route and are usually the real reason progress stalls.

### Blue-team fundamentals

Learn how logging, triage, identity hygiene, patching, and segmentation fit
together. Without this, a finding is an isolated note rather than a change to a
control system. For each lab observation, name the control that should have
limited it and the log that would have revealed it. If you cannot, your
understanding is incomplete. Defence is context, not a detour.

### Detection engineering

Detection engineering turns a behaviour hypothesis into a signal a team can
trust and maintain. Know the difference between a signal, a false positive, and
a coverage gap. Use public behaviour frameworks as a map, not a checklist to
claim. The transferable skill is *uncertainty labelling*: saying "suggestive,
not conclusive, because..." in terms an engineer can act on.

### Cloud security

Cloud work is mostly identity, configuration, and shared responsibility. Draw
a responsibility split for a small lab tenant: which duties belong to the
provider, which to the customer, which are shared, and where evidence lives.
A credential in one ecosystem proves familiarity with its objectives, not
universal judgement.

### Secure coding

Secure coding is the antidote to tool-first thinking. Read a small feature's
design, ask what it trusts, and write a review note separating observed
behaviour from suggested change. You need literacy, not a developer career,
to discuss a finding with the person who owns the code.

### Reporting

Reporting is the durable product. A finding card stating scope, observation,
prerequisites, contradicting evidence, affected process, and a retest criterion
survives scrutiny; a screenshot does not. Write a short decision-focused
summary and a technical appendix precise enough to reconstruct the reasoning.
Rehearse with a reviewer who challenges over-confident sentences.

### Communication

Most disagreements are collisions of unstated premises. Surface them: *what
did we assume about exposure, prerequisites, impact, and controls?* Use a fixed
shape — situation, evidence, implication, options, decision needed — and become
comfortable saying "I do not know yet" or "this must stop". Communication is
how evidence becomes a decision.

| Skill | First proving artefact | Common illusion | Pays off in |
|---|---|---|---|
| Blue-team fundamentals | Control-and-log map for one observation | "Defence is obvious" | Assessment, SOC, architecture |
| Detection engineering | Signal note with false-positive limits | "More alerts is better" | SOC, hunting, response |
| Cloud security | Responsibility split with log locations | "The provider handles it" | Migration review, controls |
| Secure coding | Reviewed design note for one feature | "Scanner output is review" | Web assessment, DevSecOps |
| Reporting | Finding card and brief that agree | "The tool report is the report" | Every engagement |
| Communication | Briefing with premises named | "Accuracy speaks for itself" | Escalation, leadership |

"Foundation" does not mean easy: explaining a trust boundary precisely is
harder than listing categories. You need not finish every row before
practising — only enough to notice when a result is surprising *for a reason*.

---

## 8. Three fictional decisions

These cases are fictional and procedural-free. They show the same framework
changing under different constraints.

### Case 1 — The badge collector with no artefact

**Context.** Rafi finished OSCP-level study and wanted three more credentials
in a year. He had a lab and notes, but no written scope, finding cards, or
reviewed writing. Local postings asked for "one practical credential or
equivalent portfolio"; he could not explain his own work.

**Constraints.** Limited budget, no mentor, full-time job, pressure to show
progress.

**Decisions.** He paused exam purchases, chose one capability — scope and
evidence discipline — and produced a one-page lab scope with exclusions, two
finding cards separating fact from inference, and a two-minute brief for each.
Two experienced people challenged the cards and he rewrote them around their
questions. Only then did he compare current issuer objectives with a job
description he had found. He deferred the exam.

**What this teaches.** Badges accumulate quickly; evidence survives interviews.
*No new exam until a reviewed artefact exists* converts anxiety into output.
"Web" came from his artefacts, not a ranking.

### Case 2 — The analyst who chose defence first

**Context.** Sinta, a SOC analyst with strong triage experience, wanted
offensive reasoning to improve detections. Her employer funded one course and
one credential attempt per year if the team benefited.

**Constraints.** No residential training, lab windows clashing with shifts,
and a requirement to improve triage within a quarter.

**Decisions.** She mapped her goal to defensive and web reasoning, then chose
web because most noisy alerts came from application behaviour. Over six weeks
she built a requirements-to-observation matrix from a public standard, flagging
which alerts were genuine control failures. She presented it at a team review
and asked her manager to fund a web-focused practical option on the strength
of that artefact, declining an advanced offensive track for the cycle.

**What this teaches.** Choose by the work in front of you. Her defensive
background was an advantage, not a gap to escape; the request succeeded because
it named a behaviour and an artefact already in hand.

### Case 3 — The lead who refused a single-exam roadmap

**Context.** Dian led a mixed team of six. Management asked for a
"certification roadmap" and expected exam names with dates.

**Constraints.** Mixed levels, no budget for six identical exams, progress due
in two quarters, and a risk of one-person dependency.

**Decisions.** She returned a capability-based roadmap. Each person owned one
capability and one evidence goal; credentials were options attached to those
goals, with issuer pages checked and dated before purchase. The team agreed a
shared scope template, finding-card convention, and evidence index. Monthly
peer review rotated the challenger. When someone wanted an advanced credential
mid-cycle, the team asked which artefact would change first; none would, so it
was deferred.

**What this teaches.** A curriculum produces and reviews evidence, not
invoices. Shared artefacts removed dependency; documented gaps justified later
spending.

---

## 9. A 30-day experiment worksheet

A short experiment beats a long aspiration. Copy the table and replace each
generic entry with something you can show a reviewer. The gate is a decision,
not a deadline to feel guilty about.

| Days | Activity | Artefact | Reviewer question | Gate / decision |
|---|---|---|---|---|
| 1–3 | Goal without credential names; three real postings | Goal + excerpts | "Behaviour or badge?" | Continue or rewrite |
| 4–7 | Confirm lab ownership, scope, stop conditions | One-page scope | "What is excluded; who approves?" | STOP if unclear |
| 8–14 | Study one capability; read a standard or objective list | Objective-to-evidence map | "What can I already show?" | Narrow if many gaps |
| 15–21 | Produce one card, map, or brief | Version 1 | "Which sentence overreaches?" | Revise or proceed |
| 22–26 | Peer review; date the issuer page consulted | Version 2 + record | "Can you follow it cold?" | BUILD again or pass |
| 27–30 | Decide: study, defer, or change | Decision note | "What would change your mind?" | Book nothing until gate |

**Reading the gate.** A stop in the environment row means no technical work
outside your lab or written permission. No issuer record means buy nothing.
Two empty artefact rows mean the credential is standing in for work undone.

### Copyable experiment skeleton

```
Goal (no credential names):   ______________________________
Capability in one behaviour:  ______________________________
Evidence target:              ______________________________
Authorised environment:       ______________________________
Stop conditions:              ______________________________
Issuer page + date checked:   ______________________________
Reviewer + review date:       ______________________________
Decision: [ ] study  [ ] defer  [ ] change direction
Reason (two sentences):       ______________________________
```

---

## 10. Skill-gap log

A gap log turns vague anxiety into a short queue. Score only behaviours you
have tried to demonstrate; an untried topic is not a diagnosed weakness.

| Date | Capability | Behaviour I could not perform | Evidence today | Smallest next experiment | Gate result | Next decision |
|---|---|---|---|---|---|---|
| Week 1 | Reporting | Separate fact from inference in a finding | Screenshot only | Rewrite one card with labelled confidence | revise | Repeat week |
| Week 1 | Cloud | Name the customer's share of a control | No artefact | Draw responsibility split for lab tenant | pending | Build |
| Week 2 | Detection | Explain a false positive | Alert notes only | Write one signal note with limits | pending | Build |

Keep it short. "Learn cloud" is not a behaviour; "name the log source that
would show a configuration change in my lab tenant" is. Review monthly and
delete rows untouched for a cycle — they are wishes, not gaps.

---

## 11. Practice by decision

Answer aloud before opening each key. These rehearse choices under imperfect
information; they are not vocabulary tests.

### Set A — Foundations and sequencing

**A1.** You cannot explain why one lab host is reachable and another is not. A
practical credential is on sale. What happens first?

**A2.** A colleague says vendor-neutral credentials are always respected and
vendor-specific ones are useless. What is your response?

**A3.** Eight weeks before an application you have two gaps: documentation and
an advanced specialism. Which closes first?

**A4.** Your lab shares an address range with devices you do not own. What changes?

<details>
<summary>Key A</summary>

**A1.** Defer. Name the networking concept you cannot explain, diagram the
environment, and ask for a challenge. Otherwise study turns confusion into
expensive guesswork.

**A2.** Reject the absolute. Compare objectives with real postings and treat
rankings as claims; "vendor-neutral" describes scope, not depth.

**A3.** Documentation first if it blocks demonstrating anything. A modest
capability with artefacts can be discussed; an advanced specialism without
evidence cannot.

**A4.** Shared addressing creates an ownership boundary. Work only in your own
lab or under written authority, and record the boundary in the scope note.

</details>

### Set B — Issuer claims and catalogues

**B1.** A training site calls OSED the inevitable next step and quotes a fixed
exam format. The issuer's current page is different. What do you record?

**B2.** An issuer publishes a percentage of learners who report a promotion.
How do you use it?

**B3.** Your manager asks for "the hardest credential" for the team. What do
you ask in return?

**B4.** A forum says one designation automatically renews another. What is the
safe response?

<details>
<summary>Key B</summary>

**B1.** Date the check, reproduce only the issuer's wording, and mark the
training site's claim unverified. Decide using objectives, not a quoted format.

**B2.** Treat it as a marketing claim with self-selection bias. Ask which
postings list it and what artefact you will show afterwards.

**B3.** Ask which behaviour must improve, who needs it, what evidence exists,
and what time and budget exist. "Hardest" often rewards endurance.

**B4.** Verify on the issuer's page and date the check. Never repeat validity,
renewal, CPE, or eligibility terms from memory.

</details>

### Set C — Choosing a direction

**C1.** You work in a SOC and want assessment reasoning. Choose among cloud,
web, software-level, and governance — and name the rule.

**C2.** You enjoy software-level study, but local postings rarely ask for it.
Do you specialise anyway?

**C3.** One teammate understands identity deeply. What should the lead address
first?

**C4.** You want cloud and web simultaneously in one cycle. What is the risk?

<details>
<summary>Key C</summary>

**C1.** Choose the direction whose artefact improves current decisions: web if
application alerts dominate, cloud if identity does. Rule: relevance plus
evidence, not novelty.

**C2.** Compare local, remote, and adjacent roles valuing the same reasoning.
Keep the specialism primary with a defensive bridge; revisit after one cycle.

**C3.** Knowledge transfer, not another course. Document the identity model as
a shared artefact, review it, and make that the team goal.

**C4.** Two tracks split time and yield shallow portfolios. Pick one, reach the
gate, then add the second.

</details>

### Set D — Evidence, stopping, and credentials

**D1.** After a lab exercise you have screenshots but no scope note or finding
card. What did you actually prove?

**D2.** There is no written permission for a production test, but you own a
lab. What is your next sentence to your manager?

**D3.** A tool labels something critical; your evidence shows isolation and a
privileged prerequisite. How do you write the finding?

**D4.** A year later a credential is still listed on your profile but the
artefacts are stale. What does that say about its value?

<details>
<summary>Key D</summary>

**D1.** Unverified observations, not a finding. Reconstruct scope, question,
prerequisites, and limits; if records are missing, call it exploratory.

**D2.** "I can work in my lab today; production needs written authorisation
from an empowered approver. Here are the options and the decision I need."

**D3.** State the weakness, supporting and contradicting evidence, reachability
limit, prerequisites, compensating controls, affected process, and priority.
Never copy the tool's label as the conclusion.

**D4.** The credential reflects past assessment, not current practice. Refresh
the artefacts; do not confuse a designation with current skill.

</details>

---

## 12. Common mistakes worth memorising

- **Badge stacking** — buying the next exam before producing one reviewed artefact.
- **Catalogue archaeology** — repeating names, levels, and formats from stale blogs instead of checking the issuer.
- **Prestige sorting** — ranking credentials by "hardest" instead of by the behaviour they sample.
- **Marketing as evidence** — treating vendor percentages and learner quotes as a prediction about your career.
- **Format archaeology** — repeating duration, question counts, prices, validity terms, CPE figures, or domain weights from memory.
- **Foundation denial** — calling a networking, writing, or reporting gap "advanced theory" and skipping it.
- **Direction sprawl** — choosing three specialisms in one cycle and producing none of the evidence.
- **Evidence amnesia** — finishing an exercise, then losing the scope, notes, and retest criterion.
- **Tool-first learning** — letting a tool's label define the question instead of the scope and hypothesis.
- **Jargon shielding** — using technical language to avoid explaining impact to a non-specialist.
- **One-person dependency** — keeping capability in one head instead of in shared, reviewable artefacts.

---

## 13. Reusable templates

### Capability statement

```
Capability:      [one observable behaviour]
Evidence now:    [artefact I can show]
Missing piece:   [what I cannot yet do]
Next activity:   [lab / reading / review]
Evidence target: [artefact at the gate]
Reviewer:        [name and date]
If gate fails:   [narrow / repeat / stop]
```

### Credential verification record

```
Name (issuer's exact wording):  ____________
Issuer + page URL:              ____________
Date checked:                   ____________
Status as stated:               ____________
Relevant objectives:            ____________
NOT confirmed (format/price/validity/CPE): ____________
Matched job posting:            ____________
Decision: defer / study / purchase
```

### Evidence index

| ID | Artefact | Question answered | Date | Authorised environment | Review status | Retention decision |
|---|---|---|---|---|---|---|
| E-01 | | | | lab / written permission | reviewed / pending | keep / archive / destroy |

### Peer-review prompt

```
1. Which premise lacks evidence?
2. Which sentence is more certain than my notes justify?
3. What would a defender need, and is it present?
4. What did I leave out?
5. Gate: pass / revise / no
```

### Monthly learning log

| Month | Capability | Activity | Artefact produced | Reviewer question | Result | Next decision |
|---|---|---|---|---|---|---|
| 1 | | | | | pass / revise | |

---

## 14. Glossary

| Term | Plain-language meaning |
|---|---|
| **Capability** | Something you can actually do and show, not merely something you read about |
| **Capability gap** | A behaviour you cannot yet perform reliably, identified without reference to any certificate |
| **Credential gap** | A missing certificate that a specific role, contract, or filter asks for |
| **Signal** | Information a credential gives a reader; its value depends on who is reading |
| **Evidence gate** | A checkpoint where a reviewed artefact decides whether you proceed |
| **Issuer-defined** | Defined by the credential owner, not by your workplace or a forum |
| **Marketing claim** | A vendor's published statistic or positioning statement, not an independent guarantee |
| **Shared responsibility** | The split of security duties between a cloud provider and its customer |
| **Trust boundary** | A place where one part of a system stops trusting another and a control applies |
| **Prerequisite** | What must already be true before a weakness or observation matters |
| **Fact / inference split** | Writing what was observed separately from what you think it means |
| **Retest criterion** | The specific observable condition that will count as "fixed" later |
| **Detection engineering** | Turning a behaviour hypothesis into a maintainable, trustworthy signal |
| **Curriculum** | A system of goals, artefacts, reviews, and decisions — not merely a list of exams |

---

## 15. References and verification

Recheck every source before relying on it. This article deliberately avoids
stating exam formats, prices, pass marks, validity terms, CPE figures, or domain
weights as fact.

- **OffSec PEN-200 / OSCP** — [offensive-security.com/pwk-oscp](https://www.offensive-security.com/pwk-oscp/). Consulted **27 Nov 2026**: listed OSCP and OSCP+, named OSEP, OSWA, OSED, OSEE and renewal paths, and carried learner quotes. Terms are dated; verify current rules.
- **OffSec catalogue** — [offsec.com/courses](https://www.offsec.com/courses/). Consulted **27 Nov 2026**: listed OSEP, OSWA, OSWE, OSED, OSEE, OSDA, OSTH, OSIR. Names and codes are observations, not availability guarantees.
- **ISC2 (CISSP)** — [isc2.org](https://www.isc2.org/Certifications/CISSP). Verify requirements and policies directly.
- **ISACA (CISM)** — [isaca.org](https://www.isaca.org/credentials/cism). Verify eligibility and renewal with the issuer.
- **EC-Council** — [eccouncil.org](https://www.eccouncil.org/certifications/) and [cert.eccouncil.org](https://cert.eccouncil.org/). Catalogues change; confirm exact names.
- **eLearnSecurity / INE** — [ine.com](https://www.ine.com/). "eWPT-style" is a category label; verify provider and catalogue entry.
- **OWASP ASVS** — [owasp.org](https://owasp.org/www-project-application-security-verification-standard/). Public web requirements; check the release before citing a version.
- **NIST NICE Framework** — [nist.gov](https://www.nist.gov/itl/applied-cybersecurity/nice/nice-framework-resource-center). Work-role language; verify version.
- **MITRE ATT&CK** — [attack.mitre.org](https://attack.mitre.org/). Behaviour knowledge for coverage, not instructions; check current contents.
- **FIRST CVSS** — [first.org/cvss](https://www.first.org/cvss/). A scoring standard, not a business decision; check specification.
- **Your organisation's policies, signed scope, and applicable law** prevail over any public guide or credential.

Companion pages on the published site:

- [Careers After OSCP](https://siedysoes.github.io/csix-oscp/#/en/career/oscp-careers)
- [Building a Safe Portfolio](https://siedysoes.github.io/csix-oscp/#/en/career/safe-portfolio)
- [Scope, Authorization & Ethics](https://siedysoes.github.io/csix-oscp/#/en/fundamentals/scope-and-ethics)

This article is for education. It is not legal, financial, tax, or regulatory
advice and does not replace official issuer material, an authorised engagement
agreement, or a qualified professional's judgement.

## See also

- [What Is OSCP](../fundamentals/what-is-oscp.md)
- [OSCP vs CEH, CPENT & OSCP+](../fundamentals/oscp-vs-others.md)
- [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md)
- [Methodology Map: From Scope to Report](../fundamentals/methodology-map.md)
- [Labs, CTFs & Cyber Ranges](../exam/labs-and-ranges.md)
- [Core Domains: Linux, AD, Web, Binary](../exam/core-domains.md)
- [Report Writing & Evidence](../exam/report-and-evidence.md)
- [A Practical Study Plan](../exam/study-plan.md)
- [Costs, Validity & CPD](../exam/cost-validity.md)
- [Careers After OSCP](oscp-careers.md)
- [Building a Safe Portfolio](safe-portfolio.md)
