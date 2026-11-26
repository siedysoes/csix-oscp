# Scope, Authorization & Ethics

> **Independent, unofficial study resource.** OSCP, OSCP+, PEN-200, OffSec,
> Kali, and other credential or product names are trademarks of their
> respective owners. This site is not affiliated with, sponsored by, or
> endorsed by OffSec. It contains no official courseware, exam questions, or
> reproduced lab material. Everything discussed here assumes either a lab you
> own or a system covered by explicit written permission. This article is about
> **process, judgment, evidence, and defense** — it contains no commands,
> payloads, exploit steps, privilege-escalation recipes, evasion techniques,
> pivoting procedures, or weaponization guidance.
>
> **Education, not advice.** This is educational, not legal, financial, tax, or
> regulatory advice. It does not replace a signed engagement agreement, your
> organisation's policies, or a qualified professional's judgment. When
> permission is unclear, ask the system owner in writing and, where
> appropriate, seek qualified local advice.

## Learning objectives

After studying this article you should be able to:

1. Distinguish **permission** from **authority** and explain why both must be documented before technical work begins.
2. Map each authorisation artefact to the question it must answer, and spot a missing artefact before the engagement starts.
3. Write a scope statement naming inclusions, explicit exclusions, and a process for assets in the uncertain middle.
4. Define stop conditions and apply a **GO / NO-GO / ESCALATE** decision to a new target, technique, or discovery.
5. Recognise third-party and shared infrastructure from a name, address, or hosting relationship, and pause rather than assume.
6. Apply data-minimisation, privacy, and evidence-custody habits to the artefacts an engagement produces.
7. Identify a conflict of interest or ambiguous permission and choose an ethical next action instead of improvising.

If you cannot do objectives 2, 4, and 7, you may be technically capable but
not yet safe in someone else's environment. These are habits, not talents,
and can be rehearsed on paper.

---

## Why the paper comes before the keyboard

A security test is a **bounded, authorised, evidence-producing activity**. Its
boundary is defined not by what technology *allows* but by what the system
owner *agreed to*. A flawless check against an unapproved asset is not brave
testing; it is unauthorised access, a probable contract breach, and possibly a
criminal matter depending on jurisdiction — which is why this article offers
no legal conclusions.

Three ideas anchor everything below.

**Permission is not authority.** The engineer who asks you to "take a look"
may be sincere and unable to authorise a production test. Authority sits with
the entity that owns or is legally responsible for the asset. Establish who
that is before work begins.

**Silence is not consent.** If a document does not mention an asset,
technique, or window, the default is *not included*. Scope lists permissions,
not prohibitions with everything else allowed.

**Curiosity is not a justification.** Finding an interesting system mid-test
creates a temptation to follow it. Record the observation and ask, rather than
investigate and apologise later.

Getting this wrong is expensive. An unapproved check can degrade a service,
expose personal data, overwrite evidence an incident team needs, or damage a
relationship with a third party whose platform you never had permission to
touch. Even when nothing breaks, an out-of-scope action erodes the trust that
enables future engagements. The paperwork protects everyone, including you.

---

## Authorization: what permission actually means

**Authorization** is a documented decision by an entity with authority to
permit a specific activity against specific assets, under specific conditions,
for a specific period. **Rules of engagement (RoE)** supply the operational
detail: timing, contacts, prohibitions, stop triggers, and information
handling. A signed scope with no communication plan is fragile; a friendly
email with no boundary is dangerous.

No single artefact does the whole job. Names vary between organisations, but
the questions below are constant.

| Authorisation artefact | Question it must answer | Failure when missing |
|---|---|---|
| Signed scope statement | Which exact assets, apps, locations, and data sets may be assessed? | Tester assumes a domain includes every subdomain |
| Rules of engagement | How, when, and with which limits may work proceed? | No agreed window, contact, or intensity ceiling |
| Proof of signatory authority | Can this person approve *these* assets? | An engineer approves a production test they cannot authorise |
| Third-party consent | Does the owner of shared or hosted infrastructure agree? | Traffic reaches another tenant through a shared address |
| Data-handling schedule | What may be collected, where stored, who sees it, when destroyed? | Personal data lands in an unapproved channel |
| Communication plan | Who is called, when, and on which channel? | Nobody answers during an outage |
| Conflict-of-interest disclosure | Could a relationship bias the work? | A vendor writes the remediation section that favours itself |
| Change-control record | Who approved the late addition of a target or technique? | "Just check this too" becomes an undocumented expansion |
| Retest and closure agreement | How is a fix verified, and when is the work closed? | Findings stay open with no owner |

Two points matter. An artefact is only as good as its **specificity**: "test
our systems" answers nothing, while "assess the two named production
applications during the agreed night window" answers a great deal. And it must
be **current**: a scope signed for last year's infrastructure does not cover
this year's migration. Date every document and re-check it each engagement
day. Read the authorisation like a sceptical auditor: could a stranger identify
asset, activity, time, people, and limits without a follow-up? If not, the
answer is "not yet".

Authority may sit with an asset owner, an accountable executive, or a
contracting entity through procurement. Larger organisations use a delegated
matrix: system owners approve their own applications, a central team approves
cross-zone work, and a privacy function approves work with personal data. Do
not guess — ask who must sign and record it.

Your own lab is authorised by you, but still benefits from a written boundary.
List the virtual machines and note the networking: a bridged adapter can
quietly touch a home router that was never in scope.

---

## Rules of engagement: the operating agreement

If scope is a map, RoE is the driving code: short enough to read before a
check, precise enough to settle a dispute at 02:00. A practical RoE answers:

- **Window and timezone** — approved dates and hours, plus any blackout period.
- **Technique classes** — at a conceptual level, which *categories* of activity are permitted, and which prohibited outright.
- **Intensity limits** — agreed ceilings on traffic volume or concurrency so a test does not degrade a service.
- **State-change policy** — may anything change in production, or is demonstration confined to a lab or staging copy?
- **Communication** — primary contact, emergency contact, check-in time, channel.
- **Stop conditions** — observable events requiring an immediate pause.
- **Evidence and data rules** — what may be captured, how labelled, where stored, who may read it, when destroyed.
- **Third-party boundaries** — hosted services, shared addresses, partners, and providers excluded unless separately approved.
- **Change authority** — who may vary the RoE, and in what form.

Write it in plain language: a rule nobody understood is not a rule, and a
technical constraint should carry a reason the client can see. The RoE
protects both sides — the organisation from disruption, you from accusation.
Verbal variations are dangerous because they leave your word against someone's
memory.

---

## Defining the boundary: in, out, and the uncertain middle

A scope statement with only inclusions is incomplete. The useful version has
three columns: **in**, **explicitly out**, and **uncertain pending
confirmation**. The third is where judgment lives; it prevents both
optimistic assumptions and paralysis.

| Example item | In scope | Explicitly out | Uncertain — escalate |
|---|---|---|---|
| Web application | The named production hostname in the register | Partner portal on a subdomain owned by another company | New subdomain pointing to a legacy host with no owner |
| IP range | The exact range named in the scope | Addresses of customers sharing the segment | An address in range running a service the client disclaims |
| Cloud environment | The named tenant identified by account ID | Other tenants, including one sharing a public address | Staging subscription claimed by two teams |
| Data | Configuration records and synthetic accounts | Production customer records and real personal data | A log mixing synthetic and real identifiers |
| People and process | Agreed interviews with named staff | Social engineering of staff not listed | A "quick call" suggested to someone off the contact list |
| Third parties | A named managed service with written consent | Any unlisted CDN, DNS, or email host | A vendor support portal on the client's domain |

The **in** column is precise and boring. The **out** column protects people who
did not ask to be tested. The **uncertain** column is not permission — it is an
instruction to ask a specific question of a specific person.

Two traps deserve warning. A name is not an owner: a hostname on the client's
domain can point to infrastructure controlled elsewhere. An environment label
is not a guarantee: "staging" may hold copied production data, and "internal"
may be reachable from a shared network. Treat labels as hints, then verify.

When unclear, write one line and send it through the agreed channel: "The host
at [identifier] responds but is not in the register; it appears to be a
billing service. Do you confirm exclusion, or should we amend scope?" That
sentence has saved more engagements than any clever technical decision.

---

## Stop conditions and the decision diagram

A **stop condition** is an agreed, observable event requiring a pause and
escalation. Define these before the engagement; nobody thinks clearly while a
service is degraded. Good conditions are specific: "the named application is
unavailable for more than five minutes", "a real customer identifier is
observed", "an unregistered system responds", or "the contact is unreachable
for fifteen minutes". "If anything feels wrong" is not consistently
applicable.

The diagram is a **decision process**, not a technical procedure. At each new
target, technique, or discovery, start at the top. NO-GO means stop; ESCALATE
means ask in writing; GO means proceed only within existing limits.

```
                    +--------------------------------+
                    | New target, technique, or      |
                    | unexpected observation         |
                    +---------------+----------------+
                                    v
             +--------------------------------------------+
             | Written authority from empowered owner?    |
             +----+-----------------------------+---------+
                  | NO                          | YES
                  v                             v
          [ NO-GO: STOP ]            +---------------------------+
          No technical work;         | Asset + activity class in |
          request written approval    | signed scope?             |
                                     +----+--------------+--------+
                                          | NO           | YES
                                          v              v
                               [ ESCALATE:       +--------------------+
                                ask for written  | Third party /      |
                                scope change;    | shared infra?      |
                                do not probe ]   +--+------------+---+
                                                    |YES         |NO
                                                    v            v
                                         [ ESCALATE:    +-------------------+
                                          get owner     | Stop condition    |
                                          consent or    | crossed / contact |
                                          lab target ]  | unreachable?      |
                                                        +--+------------+---+
                                                           |YES        |NO
                                                           v           v
                                                   [ NO-GO:      [ GO: proceed
                                                    Pause,        within window
                                                    notify,       + limits; log
                                                    record ]      time/source ]
                                                                   |
                                                                   +--> loop back
                                                                        for next
                                                                        item
```

| Outcome | Meaning | Required action | Recorded by |
|---|---|---|---|
| **GO** | Authority, scope, ownership, and conditions all check out | Proceed within agreed limits; keep the log current | Tester |
| **NO-GO** | A mandatory condition is absent or a stop condition fired | Stop; do not resume until authority is restored | Tester, with contact notified |
| **ESCALATE** | A fact is unknown or a boundary is disputed | Ask a specific question; narrow the plan or await a decision | Tester raises, owner answers |

An escalation is not a failure — it is the right outcome when information
cannot support a decision. The failure mode is turning ESCALATE into a silent
GO because continuing felt easier than asking.

When a stop condition fires, the order is **stop, notify, record, wait**. Use
the agreed channel, not a casual message. Record what happened and what you
did *not* do. If told verbally to "carry on", reply: "Happy to — please confirm
in the agreed channel so we both have a record."

---

## Third-party and shared infrastructure

The most common hidden boundary error is assuming a name implies ownership. A
DNS record can point to a shared address; a cloud load balancer can serve
several tenants; a CDN can terminate traffic before it reaches the client's
application; a managed provider can operate the very system you were asked to
test. In each case, activity that looks aimed at the client can touch someone
else.

Answer these on paper, not by probing:

- Who holds the contract for the infrastructure behind the name?
- Is the public address exclusive to the client or shared?
- Do the provider's acceptable-use rules restrict testing?
- Does a partner, vendor, or managed provider operate part of the stack?
- Would traffic cross a network owned by an entity that has not consented?

Any unknown means ESCALATE. Offer three constructive options: obtain written
consent from the other owner, use a dedicated address or isolated staging
copy, or restrict work to documentation and configuration review. Options are
better than simply announcing a problem.

Shared infrastructure also raises privacy risk: another tenant's traffic may
be interleaved with the client's. Capture minimally and stop if a sample
contains another party's information.

---

## Data handling, privacy, and evidence custody

Engagements produce notes, screenshots, configuration records, logs, and
drafts. Each is a small container of risk. The principles below are common to
privacy frameworks and professional codes; legal requirements vary by
jurisdiction and sector, and this is not a statement of them.

**Data minimisation** means capturing the smallest amount that answers the
question. If a configuration record proves the point, you do not need a full
export; if synthetic data proves it, you do not need real records. If real
personal data appears unexpectedly, stop capturing, redact what you hold, and
report it through the agreed channel.

**Purpose limitation** means using data only for the agreed engagement.
Reusing client material in a blog post, training deck, or portfolio needs
separate permission and usually anonymisation. A "harmless" screenshot shared
publicly can breach a contract and destroy trust.

**Storage and access** means agreeing where evidence lives, who reads it, and
how it is protected in transit and at rest. Use the client's approved location
where one exists; avoid personal consumer accounts and unapproved chats for
raw evidence, and keep a simple access list.

**Retention and destruction** means writing the retention date into the RoE.
At closure, return or destroy material per the agreement and record that you
did. "Forever" is not a policy.

**Chain of custody** is the record of who handled an artefact, when, and why:
identifier, capture time, source, handler, location, and transfers. Its value
is that months later you can answer an awkward question with a record instead
of a memory. The reporting side is developed in [Report Writing & Evidence](../exam/report-and-evidence.md).

| Artefact | Minimum label | Handling rule | End state |
|---|---|---|---|
| Screenshot | Finding ID, time, source, scope reference | Redact unneeded identifiers | Approved store until retention date |
| Configuration record | Asset ID, owner, method class, timestamp | No live personal data unless approved | Archived or returned per RoE |
| Activity log | Window, source, check class, time | Available for client correlation | Attached to engagement record |
| Draft report | Version, date, distribution list | Agreed reviewers only | Superseded; old drafts archived |
| Out-of-scope observation | Time, identifier, how found, no activity | Escalation note, not a finding | Closed when boundary confirmed |

A practical test: if every artefact in your folder were published tomorrow,
would anyone be harmed? If yes, tighten the rules before collecting more.

---

## Conflicts of interest and professional integrity

A **conflict of interest** exists when a personal, financial, or professional
relationship could reasonably be seen to bias your judgment: testing a
system built by a relative, assessing a vendor whose shares you own, writing
remediation that favours a paying partner, or reviewing your own prior work.
Some conflicts can be managed by disclosure; others require you to decline or
recuse yourself.

The response is **recognise, disclose, manage or decline**. Disclose early and
in writing to the engaging party; disclosure is a control, not an admission.
Management steps include an independent reviewer, a second tester, or a clear
boundary around the disputed area.

Integrity also covers how you represent capabilities. Claiming a credential
you lack, inflating a result, or implying endorsement by a certification
provider damages the community. OSCP and OSCP+ are credentials from OffSec;
verify current details on the [official PEN-200 page](https://www.offsec.com/courses/pen-200/)
(page checked 27 Nov 2026 for branding context — verify before relying on any
specific claim). Independent study resources such as this are not official
material.

Finally, report what you observed. If a check failed, say so; if a control
stopped you, record it as a positive finding; if you inferred something, label
it inference. Turning assumption into fact may look impressive, but it is
neither defensible nor ethical.

---

## When permission is ambiguous

Ambiguity is normal: requests arrive as chat messages, meetings produce
imprecise agreements, and infrastructure changes faster than paperwork. The
mistake is resolving ambiguity in whichever direction lets you continue.

1. **Stop** the activity that depends on unclear permission.
2. **Name** the ambiguity precisely — asset, activity, time, or owner.
3. **Ask a closed question** answerable yes or no, to the owner, via the agreed channel.
4. **Record** the answer and update scope or RoE if it changes.
5. **Proceed only after** documentation, or choose a safe substitute such as a lab copy.

Phrases that should trigger this ladder: "just take a quick look", "I don't
see why not", "everyone knows it's ours", "it's only staging", and "the other
team probably won't mind". Each asks you to convert uncertainty into risk.
A professional reply is neither accusatory nor passive: "I can include that
as soon as the owner confirms in writing — shall I draft the note?"

One more case: the **unreachable approver**. If the signed contact cannot be
reached during an incident or window, the default is NO-GO for anything beyond
state-neutral observation. Waiting is cheaper than explaining an
unauthorised action later.

---

## Three fictional case studies

These cases are invented for learning. They contain no technical procedure —
only context, constraints, decisions, and lessons.

### Case 1 — Verbal permission only

**Context.** A retailer asks a consultant to "check our website" before a
board meeting. The conversation happens in a corridor; a marketing manager
says the site is "ours" and to "just take a quick look tonight". No document
is produced. The manager is not the IT owner, and the site runs on a platform
shared with other customers.

**Constraints.** Time pressure from the meeting. The manager insists there is
"no red tape". The platform's terms require separate authorisation for
testing. A lab copy of a similar application is available.

**Decision.** The consultant performs no active check against production. They
send a written note asking which hostnames are approved, who owns the hosting
contract, and whether platform permission exists. They offer a lab-based
demonstration using a client-supplied copy, labelled as not a production test.
When answers do not arrive, the engagement is recorded **NO-GO / awaiting
authority**; only a documentation review is delivered, with caveats about what
was not assessed.

**What this teaches.** Enthusiasm is not authority, and urgency is not a reason
to lower the bar. The consultant protected the client from an unauthorised
action on a shared platform and protected themselves from an unprovable
agreement. Offering a lab alternative kept the conversation useful.

### Case 2 — An out-of-scope system discovered mid-engagement

**Context.** A firm signs a scope covering one customer application and its
staging copy. During inventory work, the tester sees a hostname on the same
domain identifying a claims-processing service. It is not in the register. A
colleague suggests including it since it is "on the same domain and probably
internal".

**Constraints.** The RoE covers subdomains of the named application but says
nothing about other services. The claims service may hold real personal data.
The window ends in two hours. The primary contact is in a meeting; the
emergency contact is available.

**Decision.** The tester marks the hostname **uncertain**, performs no active
checks, and records how it was found. They call the emergency contact, state
that an unregistered service was observed, and ask whether it is excluded or
should be added by written change. It is excluded and owned by another
business unit. The tester logs the decision, leaves it untouched, and finishes
the original work. The observation appears as a scope note, not a finding.

**What this teaches.** Discovery is not permission; a shared domain does not
imply shared ownership. The correct move combined a stop, a specific question,
a written record, and continued work inside the original boundary. Note the
restraint: an out-of-scope system is a scope-hygiene observation, not a
vulnerability you are entitled to detail.

### Case 3 — A third-party hosted target

**Context.** A healthcare provider asks for an assessment of a patient
appointment portal. The hostname resolves to a shared address operated by a
cloud provider, and the application is built and run by an external vendor.
The provider owns the brand and data; the vendor owns the platform and
deployment.

**Constraints.** Procurement supplied a signed scope, but the vendor was not
consulted. The privacy function requires no real patient identifiers in any
artefact. The platform's acceptable-use policy restricts active testing. A
fixed regulatory reporting date creates pressure.

**Decision.** The tester separates three ownership questions — brand and data,
platform, and operations — and refuses to treat one signature as covering all
three. They request written vendor consent and platform authorisation, ask for
a dedicated staging copy with synthetic data, and offer a
documentation-and-configuration review as an interim deliverable. When
consent arrives for staging only, they work there, keep evidence synthetic,
and state in the report that production was **not assessed** and why. The gap
is logged as a limitation with an owner and a date.

**What this teaches.** Ownership is layered; one signature rarely covers every
layer. Privacy requirements shape what you may collect. Honestly documenting
a limitation beats implying full coverage — a reader can act on a known gap,
not on a false sense of completeness.

---

## Practice by section

Answer each question aloud or on paper before opening the key. These rehearse
decisions, not vocabulary.

### Authorization and artefacts

**Q1.** A project manager emails "you're approved to start" but no scope exists. What next?

**Q2.** The signed scope names a hostname but not its hosting provider. Which artefact is missing?

<details>
<summary>Answer key</summary>

**A1.** Treat the email as a request, not authority. Ask for the signed scope and RoE, confirm who can approve the asset, and do no technical work until they exist. Offer a lab alternative in writing if possible.

**A2.** Third-party consent or platform permission. It answers whether the infrastructure owner agrees to testing, including any acceptable-use restrictions on a shared environment.

</details>

### Scope boundaries

**Q3.** A subdomain of the client's domain responds but is not in the register. In, out, or uncertain?

**Q4.** A "staging" application contains rows that look like real customer records. What do you do?

**Q5.** Why is an explicit "out" column as important as "in"?

<details>
<summary>Answer key</summary>

**A3.** Uncertain. Record how you found it, do no active checks, and ask the owner to confirm exclusion or amend scope in writing.

**A4.** Stop collecting, redact what you hold, and raise it through the agreed channel. The label does not change the privacy reality.

**A5.** Because silence is not consent. The out column names assets and parties that must not be touched, so a crossing is recognised quickly instead of argued about later.

</details>

### Stop conditions and decisions

**Q6.** The emergency contact does not answer during the window. GO, NO-GO, or ESCALATE?

**Q7.** A stop condition fires midway. Give the four actions in order.

**Q8.** A colleague says "the client verbally agreed to continue". Why is that insufficient?

<details>
<summary>Answer key</summary>

**A6.** NO-GO beyond state-neutral observation, plus ESCALATE to the agreed path. An unreachable contact removes a safety condition.

**A7.** Stop, notify the named contact via the agreed channel, record what happened and when, and wait for written authorisation before resuming.

**A8.** A verbal variation is unprovable and may come from someone without authority. Follow the RoE rule naming who may vary it and in what form.

</details>

### Third parties and data

**Q9.** A public address is shared with other tenants. Name three options to offer.

**Q10.** A screenshot contains a real customer identifier you do not need. What do you do?

**Q11.** Why should a draft report carry a version number and distribution list?

<details>
<summary>Answer key</summary>

**A9.** Obtain written consent from the owner or platform, use a dedicated address or isolated staging copy, or restrict work to documentation and configuration review. Never probe the shared address "to check".

**A10.** Redact it, keep only what proves the point, and record the handling in your evidence notes. Report broader exposure per the RoE.

**A11.** So reviewers know which version they are commenting on and who has seen it. It prevents stale drafts being mistaken for the final record and supports access control.

</details>

### Ethics and ambiguity

**Q12.** You own shares in the vendor whose product you are testing. Give the three steps.

**Q13.** A manager says "everyone knows that system is ours". How do you respond?

**Q14.** A control blocks your progress and the client expected a dramatic result. How do you report it?

<details>
<summary>Answer key</summary>

**A12.** Recognise the conflict, disclose it in writing early, then manage it (independent reviewer, recusal, or boundary) or decline.

**A13.** Ask for the owner's name and written confirmation via the agreed channel. Treat "everyone knows" as unresolved and leave the system untouched.

**A14.** As a positive finding — a control that worked is evidence of value. Separate facts from inference and do not invent a grander chain.

</details>

---

## Common mistakes worth memorising

- **Corridor consent** — treating a verbal "yes" as a signed scope.
- **Name-equals-owner** — assuming a hostname implies ownership.
- **Scope creep by curiosity** — following a discovery without asking.
- **Default-in thinking** — assuming anything not excluded is permitted.
- **Verbal variations** — changing window, target, or technique without a record.
- **Evidence hoarding** — collecting more than needed, especially personal data.
- **Channel leakage** — sharing raw evidence in unapproved chats or public posts.
- **Frozen approvals** — reusing last quarter's scope for new infrastructure.
- **Stop-condition amnesia** — pausing but never notifying or recording.
- **Silent conflict** — hiding a relationship because disclosure feels awkward.
- **Coverage theatre** — implying full assessment despite an unresolved gap.
- **Advice creep** — presenting personal legal interpretations as advice.

---

## Reusable templates and checklists

Copy these into your notes. They are structures, not completed work — the
value comes from filling them honestly.

### Engagement authorisation checklist

```
[ ] Request recorded in writing (who asked, when, what they want)
[ ] Authorising owner identified; authority to approve confirmed
[ ] Scope signed and dated (assets named precisely)
[ ] Explicit exclusions listed (third parties, shared infra, data)
[ ] Uncertain assets listed with an owner and a question each
[ ] RoE agreed: window, timezone, technique classes, intensity limits
[ ] State-change policy agreed (lab / staging / none in production)
[ ] Primary, emergency, and escalation contacts reachable
[ ] Stop conditions defined in observable language
[ ] Third-party and platform permissions obtained where needed
[ ] Data schedule: minimisation, storage, access, retention, destruction
[ ] Chain-of-custody method agreed (labels, handler, location)
[ ] Conflict-of-interest check completed and disclosed
[ ] Change-control path agreed for additions or variations
[ ] Deliverables, review points, retest, and closure criteria agreed
[ ] Daily check-in time set; single source of truth named
```

### Scope statement template

```
Engagement:          [name and reference]
Prepared:            [date]
Authorised by:       [name, role, entity, signature date]
Authority basis:     [why this person can approve these assets]
In scope:            [exact hosts / addresses / apps / data]
Explicitly out:      [third parties, shared infra, data, techniques]
Uncertain:           [item | owner | question | status]
Window:              [dates, hours, timezone, blackout periods]
Technique classes:   [approved categories; prohibited categories]
Intensity limits:    [agreed ceilings, in plain language]
State changes:       [lab / staging / none in production]
Contacts:            [primary | emergency | escalation | channel]
Stop conditions:     [observable event -> action]
Data handling:       [minimisation | storage | access | retention]
Evidence custody:    [labelling | handler | location | transfers]
Third-party consent: [owner | status | date]
Conflicts:           [declared | management or recusal]
Change control:      [who may vary scope | required form]
Deliverables:        [draft | final | retest | closure]
```

### Escalation note template

```
Reference:      [engagement + sequence number]
Time/date:      [when observed]
Observation:    [fact only]
Boundary issue: [which scope / RoE clause is affected]
Action taken:   [stop / no activity / evidence minimised]
Question:       [closed, yes-or-no question]
Asked of:       [named owner, agreed channel]
Status:         [awaiting / answered / closed]
Decision:       [written answer and scope change, if any]
```

A well-kept escalation log is often the most valuable appendix in the final
report: it shows boundaries were respected even when the work got interesting.

---

## Glossary

| Term | Plain-language meaning |
|---|---|
| **Authorization** | Documented decision by an empowered owner permitting a specific test |
| **Authority** | Legitimate power to approve; enthusiasm is not the same thing |
| **Rules of engagement** | Operating agreement: timing, contacts, limits, stops, data rules |
| **Scope** | Precise permitted assets and activities, plus explicit exclusions |
| **Stop condition** | Observable event requiring an immediate pause and escalation |
| **GO / NO-GO / ESCALATE** | Proceed within limits, stop, or ask before acting |
| **Third party** | Entity owning or operating involved infrastructure that has not consented |
| **Shared infrastructure** | Resource used by multiple parties; activity can affect non-consenting users |
| **Data minimisation** | Collecting only the smallest amount that answers the question |
| **Chain of custody** | Record of who handled an artefact, when, where, and why |
| **Conflict of interest** | Relationship that could reasonably be seen to bias judgment |
| **Change control** | Agreed way to record and approve a variation to scope or RoE |
| **Scope limitation** | Documented coverage gap the reader must know about |

---

## References and verification

Public starting points, not substitutes for your policies or a signed
agreement. Standards and codes are revised; **verify the current version and
local applicability** before relying on any clause.

- **(ISC)² Code of Ethics** — a widely cited professional framework. Verify at
  [isc2.org](https://www.isc2.org/Ethics) (checked 27 Nov 2026; wording changes).
- **ISACA Code of Professional Ethics** — integrity, objectivity, and
  responsibility guidance. Verify at [isaca.org](https://www.isaca.org/) (checked
  27 Nov 2026).
- **EC-Council Code of Ethics** — public guidance for certified professionals;
  verify at [eccouncil.org](https://www.eccouncil.org/) (checked 27 Nov 2026).
- **OffSec PEN-200 / OSCP and OSCP+** — the official source for credential
  branding and program facts. The page was checked 27 Nov 2026 and presented
  both names; verify current details at
  [offsec.com](https://www.offsec.com/courses/pen-200/). This is not official
  course material.
- **PTES (Penetration Testing Execution Standard)** — community framework whose
  engagement phases include pre-engagement interactions and RoE. Verify at
  [pentest-standard.org](http://www.pentest-standard.org/).
- **NIST SP 800-115, *Technical Guide to Information Security Testing and
  Assessment*** — general planning guidance. Check current status, revisions,
  and successors at [nist.gov](https://www.nist.gov/).
- **OWASP** — public web-security guidance. Check the current release at
  [owasp.org](https://owasp.org/); checklists change.
- **CREST** — professional body with published codes of conduct. Verify at
  [crest-approved.org](https://www.crest-approved.org/) (checked 27 Nov 2026).
- **ISO/IEC 27001** — international standard for information security
  management. Edition and adoption status change; verify at
  [iso.org](https://www.iso.org/).
- **Privacy and data-protection guidance** — purpose limitation and
  minimisation appear in many frameworks. Requirements are jurisdiction- and
  sector-specific; consult the relevant official regulator and qualified local
  advice. This article is not legal advice.

Your signed scope, RoE, and organisational policies always take precedence over
any public framework. An unresolved conflict is a reason to escalate, not to
choose one silently.

## See also

- [Methodology Map: From Scope to Report](methodology-map.md)
- [Report Writing & Evidence](../exam/report-and-evidence.md)
- [Labs, CTFs & Cyber Ranges](../exam/labs-and-ranges.md)
- [Building a Safe Portfolio](../career/safe-portfolio.md)
- [What Is OSCP](what-is-oscp.md)
- CSIX ECSA companion guide — [scope and ethics in the ECSA track](https://siedysoes.github.io/csix-ecsa/en/fundamentals/scope-and-ethics/)
- CSIX Pentest companion guide — [broader security-testing fundamentals](https://siedysoes.github.io/csix-pentest/)
