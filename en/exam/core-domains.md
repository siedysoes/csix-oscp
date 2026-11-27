# Core Domains: Linux, AD, Web, Binary

> **Independent, unofficial study resource.** OSCP, OSCP+, OffSec,
> Kali, and other credential or product names are trademarks of their respective
> owners. This site is not affiliated with, endorsed by, or operated by OffSec
> and contains no official courseware, exam dumps, or reproduced labs. All
> practice described here assumes a lab you own or systems covered by explicit
> written permission. This is **conceptual study guidance**: no commands,
> payloads, exploit steps, privilege-escalation recipes, evasion techniques,
> pivoting procedures, or weaponization appear below. It is education, not
> legal, financial, tax, or regulatory advice. Exam format, scoring, pricing,
> and domain weights are not asserted as fact; verify them on the official page.

## Learning objectives

After working through this article you should be able to:

1. Explain why the four domains are learned as **boundaries and evidence
   questions**, not tool-name collections.
2. For Linux, Active Directory, web applications, and binary artifacts, state
   the core idea, practical relevance, supporting evidence, and defensive
   takeaway.
3. Distinguish an **observation** from an **inference** and label every claim.
4. Use the domain/concept/evidence/defence map to route a request and find its
   stopping point.
5. Recognise misconceptions that turn tool output into unsupported conclusions.
6. Apply a STOP/ESCALATE reasoning map where the tempting answer is to continue.
7. Complete a concept-note card and evidence-to-claim worksheet another person
   can audit.
8. Rehearse decisions through scenarios rather than memorising vocabulary.

If you cannot do items 3, 4, and 7, you can still discuss these domains, but you
cannot yet produce a finding that survives review. The decisive skill is not
knowing more names; it is knowing what you are entitled to claim.

## What you actually learn for OSCP

Candidates want a concrete answer, not a course title: **questions you can answer
and artefacts you can produce**. The table names each learning area, the evidence
that shows understanding, and the defensive takeaway. It is not a procedure list.

| Learning area | What you learn to recognise | Evidence of learning | Defensive takeaway |
|---|---|---|---|
| Reconnaissance and scope | How asset lists, boundaries, rules, and stop conditions constrain each decision | A dated scope note, an asset inventory with sources, and a list of excluded systems | Asset and ownership clarity prevents accidental testing |
| Linux systems | How process identity, ownership, permissions, services, and policy interact; why a patched host can still be weak | A service-identity map, permission snapshots, and claims labelled observation vs inference | Least-privilege services, reviewed delegation, configuration baselines |
| Windows and Active Directory | How identity, group nesting, delegated rights, trust direction, and credential lifetime shape effective access | A dated group/delegation map and a written chain from identity to resource | Fewer privileged accounts, tiered administration, short-lived service credentials |
| Web applications | Where untrusted input crosses into server-side decisions; how authentication, authorisation, and session state differ | A data-flow sketch, a control inventory, and timestamped test-copy observations | Server-side validation, contextual encoding, per-role authorisation |
| Binary and memory basics | How build metadata, mitigations, and the exact artefact affect confidence in a finding | Hashes, tool versions, build records, and a labelled inference log | Current toolchains, an SBOM, advisory tracking, crash telemetry |
| Cloud adjacency | How shared responsibility and identity boundaries change a finding's meaning | A responsibility matrix and a safe cloud-lab teardown record | Explicit ownership, narrow roles, logged administrative actions |
| Pivoting concepts | Why reachability changes impact, and why an authorised boundary stays formal | A network diagram with approved segments and a decision log | Segmentation, monitored egress, documented jump points |
| Evidence and reporting | How activity becomes a reviewable claim with scope, time, source, and limits | A finding template, an evidence log, and a QA checklist | Reports become inputs to remediation, not stories |

If you can complete the middle column without a command list, you have the
transferable part of OSCP preparation. Mechanics belong in official training and
labs you own; judgement belongs here.

---

## Why a conceptual map comes before technique

OffSec's OSCP page was checked **27 Nov 2026** and names technical areas
spanning enumeration, web and application security, Windows and Linux authority
boundaries, Active Directory identity, cloud adjacency, and common testing
tools. That is a dated observation of one vendor's marketing page, not a
permanent blueprint or a promise about any exam. Verify current wording
yourself before making study or purchase decisions.

This article stays one level above procedure. For each area it asks four
questions: **what is the boundary**, **why does it matter here**, **what would
convince a defender**, and **what should the defender change**. A learner who
can answer those can enter technical practice without confusing activity with
evidence; one who cannot will collect impressive output but no defensible
paragraph.

Three habits make the rest coherent:

- **Boundary first.** Each domain has a line where one system accepts another's
  assertion — identity, authority, input, or compiled behaviour.
- **Evidence before claim.** A tool label is a lead. A claim needs a source, a
  date, and a statement of what was *not* verified.
- **Context before severity.** The same observation can be minor in one
  environment and serious in another because of prerequisites, exposure, and
  compensating controls.

People usually reverse that order: find something, label it severe, then hunt
for context to justify the label. Reversing it makes the work safer and more
useful.

---

## The domain/concept/evidence/defence map

Use this table to translate a study goal or a client request into a reasoning
frame. It is a thinking aid, not an exam blueprint and not a scope document.

| Domain | Core concept | Why it matters in a practical assessment | Evidence that supports a conclusion | Defensive takeaway |
|---|---|---|---|---|
| **Linux** | Authority through process identity, ownership, permissions, and configuration policy | Configuration mistakes often matter more than patch level; broad service identity widens one failure's consequence | Dated ownership/permission records, service identities, component inventory, central audit events, policy snapshots | Narrow service identities, protected configuration, reviewed delegation, documented patching, baseline alerts |
| **Active Directory** | An authorisation graph: identity to group to delegated right to resource | Names mislead, nesting hides reach; a trust may matter through credential reuse | Dated group exports, nesting chains, delegation records, lifecycle data, timestamped identity events | Fewer privileged accounts, separate tiers, short-lived service credentials, membership reviews, tamper-resistant logs |
| **Web applications** | Input crosses a trust boundary before becoming data or behaviour | Where can untrusted input influence decisions, and which server-side controls apply? | Configuration records, design and data-flow documentation, server-side controls, timestamped test-copy observations | Server-side validation, data kept distinct from instructions, output minimisation, release-correlated logs |
| **Binary artifacts** | Compiled software is source intent plus toolchain metadata | Static views are approximate; dynamic views are environment-specific; the exact build governs confidence | Hashes of the exact artifact, build metadata, licence records, named tool versions, labelled inference | Current toolchains and mitigations, a software bill of materials, advisory tracking, release-linked crash telemetry |

The recurring shape is **configuration plus time**. A screenshot without a
timestamp, a version string without scope, or a decompiler view without a hash
is a weak record.

Two definitions recur: **blast radius** — how far one failure could spread if
abused (concentrated privilege increases it, role separation reduces it) — and
**evidence confidence**: *observed* (agreed in-scope source), *inferred*
(reasoned from stated assumptions), or *unverified* (a lead needing
confirmation).

---

## Foundations: four ideas reused everywhere

**A trust boundary** is a point where one system accepts another's assertion of
identity or authority. A workstation accepting a directory's account record,
an application accepting browser input, and a process accepting a configuration
file are three different boundaries. Name the boundary and you can say what
crosses it and which control should apply.

**A privilege boundary** is the limit on what an account, process, or service
may do. Privilege is *concentrated* when one identity holds many roles and
*diffuse* when many identities can perform a sensitive action. Both are usually
discovered by reading configuration, not by observing a dramatic event.

**A prerequisite** is a condition that must already hold for an observation to
matter: a network position, an existing account, a build, or a user role.
Dropping it is how a small configuration note becomes an exaggerated claim.

**A compensating control** is an existing safeguard that limits harm:
segmentation, a review process, a short credential lifetime, a monitoring
alert. Recording controls that worked prevents over-rating and shows a defender
where investment already paid off.

The practical pairing is **lab-first** and **owner-first**: reproduce the
question in a copy you control where possible, and name a person or role who can
fix, accept, or investigate every finding. An ownerless finding dies in a queue.

---

## Linux: authority as configuration and identity

**Core idea.** A Linux system expresses authority through users, groups, file
ownership, permission bits, process identity, and policy frameworks that grant
narrow exceptions to a base rule. A **process identity** is the account context
under which a program runs. An **elevated execution pathway** is a designed
route for a privileged action under controlled conditions — a legitimate
administrative feature, not automatically a defect. The question is whether
those conditions are controlled enough for this environment.

Containers add a layer. A **namespace** gives a process a restricted view of
resources; a **cgroup** limits resource use. These are real boundaries, but not
identical to a full virtual machine boundary. Settings matter as much as kernel
version: a current system with a careless service configuration can be weaker
than an older, tightly configured one.

**Why it matters in practice.** Linux hosts often hold services other systems
trust. A service with broader identity than needed, loose credential ownership,
or unreviewed delegation changes the consequence of one mistake. These are
configuration questions, usually visible in records without changing state —
useful when a production window prohibits state changes.

**Evidence that supports a conclusion.** Ownership and permission records;
service definitions naming each service's identity; an installed-component
inventory with versions; delegation policy records; timestamped authentication
and audit events; and configuration-management history. Where a control is
enforced centrally, keep the policy snapshot in force at observation time. If
the client's build differs from your lab build, say so: a lab image generates
questions, not proof about the client's host.

**Common misconceptions.** That patch status equals security; that a service
name implies a narrow function; that containers are hard boundaries by
default; that a lab build represents the client's configuration; that one
scanner label is a finding. Each substitutes an assumption for a record.

**Defensive takeaway.** Install only what is needed; run services under narrow
identities; keep delegation reviewed; protect configuration; patch on a
documented cycle. Monitor changes to privileged configuration, new accounts,
unexpected service starts, and repeated authentication failures. Alert on
deviation from the approved baseline, not on raw event volume.

---

## Active Directory: the directory as an authorisation graph

**Core idea.** A **domain** is an administrative boundary with its own account
database; a **forest** is a set of domains sharing a directory framework; a
**trust** lets one boundary accept identities from another. **Delegation**
grants authority for a defined task. **Group nesting** hides effective rights
across levels. **Service accounts** are long-lived identities used by
applications, and identity synchronisation can extend a local decision into a
cloud service. Follow *identity → group → delegated right → resource* without
assuming names mean what they suggest.

A group called "Read-only" may grant write access through nesting. A one-way
trust may be practically symmetric if credentials are reused. A display name is
a human label, not a directory-enforced permission.

**Why it matters in practice.** Identity is the control plane of most
organisations. Concentrated privilege and weak account lifecycle controls
create large blast radius even when no single system looks misconfigured.
Identity findings are often *architectural* — describing how authority is
distributed and reviewed — and are actionable without touching a third-party
forest.

**Evidence that supports a conclusion.** Dated privileged-group and nesting
exports; role and delegation definitions; account lifecycle records;
authentication events with synchronised timestamps; and written confirmation
of who owns each administrative tier. Describe a trust by **direction and
purpose**, never by assumption, and mark which records came from the client.
If the partner forest is out of scope, a documented trust is a boundary note,
not a demonstrated path.

**Common misconceptions.** Reading a group name as its permission; treating a
documented trust as proven access; ignoring stale accounts with standing
access; sharing one service credential across systems; reporting a
cross-boundary path as observed when only a configuration record supports it.

**Defensive takeaway.** Reduce privileged accounts, separate administrative
tiers, require additional verification for interactive privileged sign-in,
shorten service-credential lifetimes, and review membership on a schedule.
Monitor privileged-group changes, new delegation, and unusual sign-in patterns.
Forward logs to a store administrators cannot edit, and record accepted risks
with an owner and review date.

---

## Web applications: input crossing a trust boundary

**Core idea.** A web application is a set of decisions made on behalf of a
user. The central boundary sits where untrusted input enters application
logic. Input-handling defects arise when externally supplied data influences a
decision, a stored record, or a response without being constrained at the
server. **Server-side validation** means the application itself enforces those
constraints; browser-only checks are a convenience, not a control. Internal
trust boundaries include the interface, the application logic, the data store,
and any downstream service the application calls.

**Why it matters in practice.** Web applications are often the most reachable
part of an environment and broker access to sensitive records. The practical
question is not "does this page look odd" but "where can external content affect
a privilege or data record, and which control should stop it". Because the
answer depends on design and configuration, it can often be reasoned about from
documentation and agreed test copies.

**Evidence that supports a conclusion.** Application configuration records;
data-flow diagrams showing where input is accepted and stored; server-side
control definitions; authentication and authorisation design documentation;
release records; and timestamped observations from an agreed test copy.
Distinguish what the application returned from what that return proves. Record
prerequisites such as an authenticated role, and note compensating controls
such as network restriction or output minimisation.

**Common misconceptions.** That client-side checks protect the server; that
unexpected text automatically proves a security consequence; that a version
banner proves a reachable weakness; that no error message proves a control
exists; that a staging finding transfers unchanged to production. Each lacks a
record connecting observation to claim.

**Defensive takeaway.** Validate input at the server, keep data distinct from
instructions, enforce authorisation on every sensitive operation, minimise
what is returned, and inventory application components and releases. Correlate
application logs with releases, and treat changed input-handling behaviour as
a signal to investigate, not a nuisance to filter.

---

## Binary artifacts: certainty has grades

**Core idea.** A **binary** is compiled software: source intent translated into
machine instructions plus metadata. **Static analysis** examines the artifact
without running it; **dynamic analysis** observes it in a controlled
environment. **Disassembly** renders instructions in readable form;
**decompilation** reconstructs higher-level logic approximately. Symbols, debug
data, and optimisation change readability. **Memory safety** concerns whether
software stays within intended bounds and lifetimes. **Compiler mitigations**
such as address-space randomisation, non-executable data regions, integrity
checks, and control-flow protections make some outcomes harder; they are not
magic shields.

A crash is a triage lead, not a proven consequence. Studying a defect class, a
mitigation, or a vendor fix is valid study; turning it into a working attack is
a different activity and is not described here.

**Why it matters in practice.** Binary findings are context-sensitive: the same
observation can be a harmless edge case in one build and a serious defect in
another. Without the exact artifact and build metadata, nobody can reproduce
your reasoning; without licence confirmation, you may not be entitled to hold
it. This domain rewards documentation discipline over clever interpretation.

**Evidence that supports a conclusion.** Hashes of the exact artifact studied;
version and build metadata; licence and ownership confirmation; the analysis
environment and tool versions; observations separated from decompiler guesses;
and crash notes describing *what failed*, not *how to abuse it*. A staged copy
must be documented as a copy with its origin and handling rules. If you cannot
name the artifact precisely, you cannot make a claim about it.

**Common misconceptions.** Treating decompiled output as original source;
ignoring build flags and platform differences; analysing a production artifact
when a licensed copy exists; losing the hash-to-artifact link; treating a lab
crash as proven impact; overlooking redistribution restrictions.

**Defensive takeaway.** Build with current toolchains and mitigations, review
code for memory-safety classes, maintain a software bill of materials, track
advisories, and patch on a risk-based schedule. Correlate crash telemetry with
releases so a fix can be verified, and do not assume every unusual process
behaviour is malicious.

---

## Misconception table: what sounds reasonable but is not evidence

| Domain | Misconception | Why it misleads | Better question |
|---|---|---|---|
| Linux | "Fully patched means hardened" | Patch state says nothing about service identity or configuration protection | "Which identities can change this, and when did that last change?" |
| Linux | "The lab image matches the client" | Packages, policy, and services differ between builds | "Which client record proves the setting on the production host?" |
| AD | "The group name tells me the permission" | Nesting and delegated rights override labels | "What is the membership chain and effective right at the resource?" |
| AD | "A trust means a path exists" | A documented relationship is not a demonstrated route | "Is the far side in scope, and what record would show reach?" |
| Web | "The browser check protects the server" | Client-side controls sit outside server enforcement | "Where is the constraint enforced, and what if the interface is bypassed?" |
| Web | "The tool flagged it, so it is critical" | Labels ignore prerequisites, exposure, and controls | "Who can reach it, with what prerequisite, and what limits harm?" |
| Binary | "Decompiled code is the source" | Reconstruction is approximate; optimisation distorts it | "Which parts are observed, and which are tool-based inference?" |
| Binary | "A crash proves impact" | A failure in one environment is not a business consequence | "Which exact build crashed, and what impact remains unproven?" |
| All | "If I cannot show it, it is not there" | Non-observation is not proof of absence | "What was the limit of the check, and how should I write it?" |

---

## A reasoning map with STOP and ESCALATE branches

This is a **decision process**, not a technical procedure. A STOP ends work on
that branch: record the reason and ask the named contact. An ESCALATE keeps the
observation but hands the decision to an owner or architect before any claim is
written. Never route around a STOP.

```
              +------------------------------------+
              | Question: Linux / AD / Web / Binary |
              +-----------------+------------------+
                                v
              +------------------------------------+
              | Authorisation covers exact asset?  |
              +------+---------------------+-------+
                  NO |                     | YES
                     v                     v
             [ STOP: no           +------------------------------+
              work ]              | Owner and source named?      |
                                  +------+---------------+-------+
                                      NO |               | YES
                                         v               v
                                  [ STOP: scope  +------------------------------+
                                    unclear ]    | Boundary identified?         |
                                                +------+---------------+-------+
                                                    NO |               | YES
                                                       v               v
                                               [ ESCALATE:   +------------------------------+
                                                ask owner /  | Claim backed by evidence?    |
                                                architect ]  +------+---------------+-------+
                                                                 NO |               | YES
                                                                    v               v
                                                            [ ESCALATE:    [ Label confidence,
                                                             downgrade /    limits, defence ]
                                                             drop claim ]          v
                                                                         [ REVIEW + REPORT ]
```

A STOP that prevents an unsafe or unsupported conclusion is a successful
outcome. Record it with time, reason, contact, and what would reopen the branch.

---

## Evidence strength by domain

| Domain | Strongest record | Weakest record | Defender monitoring signal |
|---|---|---|---|
| Linux | Dated service and permission records; central audit events | A scanner label or lab default | New service identity; protected-configuration change |
| Active Directory | Dated group exports, identity events, named tier owners | A name that "sounds" administrative | New privileged membership; unusual sign-in source |
| Web | Server-side control definitions, data-flow docs, release records | A page that "looks wrong" | Changed input handling; unexpected exposure |
| Binary | Hashed artifact, build metadata, labelled notes | Decompiler output as fact | Crash rate by release; unusual process behaviour |

Strong records are specific, dated, and attributable; weak ones are
impressions. Strengthen a weak record with an agreed source or label the claim
unverified — never repeat it more confidently.

---

## Fictional case study 1 — The tool output that looked final

**Context.** A fictional training organisation requested a documentation-only
review of one Linux service host. Scope allowed reading client records and a
staged copy; it prohibited state changes on production.

**Constraints.** Two working days, one named owner, no data outside the agreed
storage location. The client's image differed from the tester's lab build.

**Decisions.** An assessment tool reported a high-severity label. The tester
did not copy it into the finding. They asked which component version it
referred to, whether that component was reachable from the agreed segment, and
what the client's service definition said about the identity it ran under. The
records showed narrower exposure than the label implied, plus a service with
broader identity than its function needed. The high label was downgraded to
*unverified, needs owner confirmation* and removed from the summary; the
service identity was recorded as *observed*, dated, with a named owner. Asked
whether the host was "critical", the tester said: "The tool output is a lead;
the supported finding is an over-broad service identity."

**What this teaches.** Tool output is not evidence until tied to scope, asset,
date, and prerequisite. Downgrading a dramatic label is legitimate. The quieter
finding was actionable and required no production state change.

---

## Fictional case study 2 — The wrong Active Directory trust assumption

**Context.** A fictional company with two domains and a partner forest asked
for a conceptual identity review before a migration. Scope covered one domain
and its cloud-synchronised counterpart; the partner forest was excluded in
writing.

**Constraints.** No cross-boundary verification was authorised. The tester could
read client exports and interview the named identity owner; the report had to
be manager-readable.

**Decisions.** A trust record existed with the partner forest. The tester's
first draft implied that in-scope accounts could reach partner resources. On
review they caught the leap: the trust was documented, but no cross-boundary
activity was observed or authorised. They rewrote it as an architectural note —
"a trust exists; direction and purpose are recorded; reach into the partner
forest was not assessed" — and marked any implied path *inferred, out of
scope*. The actionable finding was privilege concentration: one account held
three administrative roles, and a service credential had no review date. The
report recommended tier separation, a shorter credential lifetime, and alerts
on privileged-group changes.

**What this teaches.** Trust direction is not demonstrated access. When a
boundary is out of scope, describe it precisely and find the actionable finding
on your own side. Architecture findings often beat a speculative chain.

---

## Fictional case study 3 — A binary finding without context

**Context.** A fictional vendor asked whether crash reports from a licensed
utility indicated a security-relevant defect. Production copies were in use; an
isolated lab held a staged copy with a snapshot.

**Constraints.** No production artifact could be modified, licence terms
prohibited redistribution, and no real customer data or working attack could be
developed.

**Decisions.** The first note said only "memory corruption likely" and failed
review: it named neither artifact nor confidence. The tester restarted from the
staged artifact's hash, version and build metadata, analysis environment, and
tool versions. Static observations were separated from decompiler guesses. A
repeatable crash became a *defect hypothesis with unknown impact*, with the
build and environment named. The report recommended current mitigations in the
next build, review of the relevant code path, and crash telemetry tied to
releases. No production state changed.

**What this teaches.** Certainty has grades, and reproducibility is part of the
finding. A hash-to-artifact link and labelled inference let another engineer
audit the reasoning; an honest hypothesis beats an overstated conclusion.

---

## Reusable templates

### Concept-note card

Copy this card for each domain. It forces the four questions into a small
space and keeps tool names from replacing reasoning.

```
Domain:              [Linux | AD | Web | Binary]
Concept in one line: [boundary or mechanism, not a tool name]
Why it matters here: [decision this changes in an assessment]
Prerequisites:       [what must already be true]
Evidence source:     [client record | lab observation | public doc]
Date / version:      [when observed, or exact artifact/build]
Confidence:          [observed | inferred | unverified]
Compensating control:[what limits harm today]
Defensive action:    [hardening + monitoring]
Owner / review date: [name or role / date]
Cannot claim:        [one honest limitation]
STOP branch hit:     [none | authorisation | scope | evidence]
```

### Evidence-to-claim worksheet

Fill the middle rows before writing the claim. That ordering is the point.

| Step | Entry |
|---|---|
| Observation (no interpretation) | [what was seen, from which source, when] |
| Context | [scope item, asset, environment, prerequisites] |
| Interpretation | [what it may mean — label as inferred] |
| Contradicting evidence | [what weakens that interpretation] |
| Alternative explanation | [one non-security explanation] |
| Confidence after review | [observed / inferred / unverified] |
| Claim you may write | [one neutral sentence with limits] |
| Claim you may not write | [the exaggerated version you rejected] |
| Defensive recommendation | [control change + monitoring signal] |
| Owner and retest condition | [who acts, and how we will know] |

### Four-domain study checklist

```
[ ] Each domain has a one-line boundary statement with no tool name
[ ] Every note has a source, a date, and a confidence label
[ ] Lab assets are separated from client assets in my records
[ ] Binary notes link a hash to an exact artifact and tool versions
[ ] AD notes describe trust direction, never assumed reach
[ ] Web notes state where validation is enforced
[ ] Linux notes name the process identity and configuration record
[ ] One STOP reason and one defensive control per domain
```

---

## Practice by section

Answer each scenario aloud before opening the key. These rehearse **decisions**,
not vocabulary.

### Linux

**Q1.** A tool labels a host high risk, but the component is reachable only from
an isolated segment and requires an authenticated identity. What do you write?

<details><summary>Answer key</summary>

Record the label as a lead. Then state the reachability limit, the prerequisite,
and the exact client configuration record. Rank it in context — the isolated
segment is a compensating control — and mark consequences beyond that segment
as unverified.

</details>

**Q2.** You cannot change production state. How can you still support a Linux
configuration finding?

<details><summary>Answer key</summary>

Use client-supplied configuration records, service definitions with identities,
ownership and permission records, and central audit events. If a staged copy
exists, label it as a copy. State that no production state changed.

</details>

**Q3.** A service runs with broader identity than its function needs. What is
the neutral finding?

<details><summary>Answer key</summary>

Name the service, its intended function, the observed identity, the record and
date, and the affected configuration. Recommend a narrower identity, reviewed
delegation, and alerting on changes to that definition. Skip the intruder story.

</details>

### Active Directory

**Q4.** A group called "Read-only" grants write rights through nesting. How do
you record it?

<details><summary>Answer key</summary>

As an observed configuration: list the exact group names, the nesting chain,
the effective right at the resource, and the date. Note that the name does not
match the permission. Ask the owner to confirm intent before assigning motive.

</details>

**Q5.** A trust to a partner forest is documented but excluded from scope. Can
you call a cross-forest path a finding?

<details><summary>Answer key</summary>

No. Describe the trust by direction and purpose as an architectural boundary;
mark any implied path *inferred and out of scope*. Keep the actionable finding
on the in-scope side, such as privilege concentration or stale accounts.

</details>

**Q6.** Which two records make a privileged-account observation defensible?

<details><summary>Answer key</summary>

A dated privileged-membership export from the agreed source and an
identity-provider event with a synchronised timestamp, plus the client's named
owner for that tier. A group name alone is not one of them.

</details>

### Web applications

**Q7.** A browser-side check rejects an unexpected value. Does that prove the
server is protected?

<details><summary>Answer key</summary>

No. The browser sits outside the server's enforcement boundary. Find the
server-side control definition and the data-flow record showing where the
constraint is applied. Until then, label the protection unverified.

</details>

**Q8.** A page renders unexpected text in a staging copy. What may you report?

<details><summary>Answer key</summary>

A timestamped observation from the agreed copy, with the exact version and the
prerequisite role stated. Describe input-handling behaviour, not an assumed
business consequence. State that production transfer was not verified.

</details>

**Q9.** A version banner matches a public advisory. Why might you still rank it
low?

<details><summary>Answer key</summary>

Exposure may be restricted, prerequisites high, and compensating controls
present. A version match triggers a hypothesis, not proof of reachability or
impact. Write those factors into the ranking rationale.

</details>

### Binary artifacts

**Q10.** A decompiler suggests a dangerous code path. What confidence label do
you give it?

<details><summary>Answer key</summary>

*Inferred*. Decompilation is approximate and optimisation misleads. Seek
corroboration from build metadata, documentation, or the vendor, and keep the
decompiler view separate from observed artifact facts.

</details>

**Q11.** A lab copy produces a repeatable crash. What is the defensible report?

<details><summary>Answer key</summary>

A defect hypothesis with unknown impact, tied to the hashed artifact, build
metadata, environment, and tool versions. Describe what failed. Do not claim a
working attack, proven consequence, or applicability to other builds.

</details>

**Q12.** Why record the artifact hash and the analysis-tool versions?

<details><summary>Answer key</summary>

So another engineer can reproduce the analysis and so the finding is bound to a
specific release. Without them the note is not auditable or linkable to a fix.

</details>

### Cross-domain synthesis

**Q13.** A reviewer says your rating is too high because "only a few staff use
the system". How do you respond?

<details><summary>Answer key</summary>

Restate exposure, prerequisites, impact, and compensating controls with evidence
for each. A privileged function may dominate impact despite a small user group.
Offer remediation, accepted risk with an owner and date, or disproving evidence.

</details>

**Q14.** You are asked to extend a review into a system whose owner cannot be
confirmed. What is the correct sequence?

<details><summary>Answer key</summary>

Stop active work on that branch, record time and reason, escalate to the named
contact, and keep the lead unverified. Ask for written ownership or a staged
alternative; never infer authority from a name or address.

</details>

---

## Common mistakes worth memorising

- **Tool-as-verdict.** Copying a label into the report without a scope, date,
  asset, and prerequisite.
- **Name-driven identity.** Reading a group or account name as its permission.
- **Trust-as-path.** Turning a documented relationship into claimed reach.
- **Patch-equals-safe.** Treating patch level as a substitute for configuration
  and identity review.
- **Browser-as-boundary.** Assuming a client-side check protects the server.
- **Decompiler literalism.** Quoting reconstructed logic as original source.
- **Crash-to-conclusion.** Turning a lab failure into a claimed real-world
  impact.
- **Lab-as-client.** Assuming a practice image represents the client's build.
- **Inference laundering.** Repeating an assumption until it reads like a fact.
- **STOP avoidance.** Treating a pause as failure instead of a recorded
  decision.
- **Ownerless findings.** Recommending a fix without naming who can decide.

---

## Glossary

| Term | Plain-language meaning |
|---|---|
| **Trust boundary** | Where one system accepts another's claim about identity or authority |
| **Privilege boundary** | The limit on what an account, process, or service may do |
| **Evidence confidence** | Whether a claim is observed, inferred, or unverified |
| **Blast radius** | How far one failure could spread if abused |
| **Prerequisite** | A condition that must hold before an observation matters |
| **Compensating control** | An existing safeguard that limits harm |
| **Process identity** | The account context a running program uses |
| **Service identity** | An account used by software, not a person |
| **Group nesting** | A group inheriting rights through membership in another group |
| **Delegation** | Authority granted for a defined administrative task |
| **Server-side validation** | Constraints enforced by the application, not only the browser |
| **Static analysis** | Examining a compiled artifact without running it |
| **Dynamic analysis** | Observing a program running in a controlled environment |
| **Decompilation** | Approximate reconstruction of higher-level logic |
| **Memory safety** | Staying within intended memory bounds and lifetimes |
| **Compiler mitigation** | A build-time protection that makes some outcomes harder |
| **Artifact hash** | A value identifying one exact copy of a file |

---

## References and verification

These are starting points, not authority to skip verification. Check current
titles, revision dates, and successors before using any checklist.

- **official OffSec page** —
  [offsec.com](https://www.offsec.com/).
  Checked **27 Nov 2026**: it names enumeration, web and application security,
  Windows and Linux authority boundaries, Active Directory, and cloud adjacency,
  and presents OSCP and OSCP+ branding. This is a dated observation of a
  marketing page, not a blueprint or guarantee. Format, scoring, pricing,
  validity, and domain weights change — verify them officially.
- **NIST SP 800-115**, *Technical Guide to Information Security Testing and
  Assessment* — general methodology reference. Confirm the current revision or
  successor.
- **OWASP application and API guidance** — web concepts such as input handling
  and server-side enforcement. Check the current release.
- **MITRE ATT&CK** — a knowledge base of adversary behaviour for defensive
  coverage; not an instruction set or exam blueprint.
- **CIS Benchmarks** — configuration baselines. Verify the version and the
  profile your organisation approves.
- **Platform and vendor documentation from the system owner** — authoritative
  for a specific build, policy, or support status.
- **Your signed scope and rules of engagement** — always take precedence.

Educational and unofficial. Not legal, financial, tax, or regulatory advice;
it does not replace official material, an engagement agreement, or professional
judgement.

## Companion resources

Companion pages on the published site:

- [CSIX OSCP study library](https://siedysoes.github.io/csix-oscp/)
- [CSIX CPENT practical path](https://siedysoes.github.io/csix-cpent/)
- [CSIX ECSA analyst library](https://siedysoes.github.io/csix-ecsa/)
- [CSIX Pentest fundamentals](https://siedysoes.github.io/csix-pentest/)

## See also

- [OSCP Exam Format & Domains](exam-format.md)
- [Labs, CTFs & Cyber Ranges](labs-and-ranges.md)
- [Report Writing & Evidence](report-and-evidence.md)
- [A Practical Study Plan](study-plan.md)
- [Methodology Map: From Scope to Report](../fundamentals/methodology-map.md)
- [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md)
- [Building a Safe Portfolio](../career/safe-portfolio.md)
- [What Is OSCP](../fundamentals/what-is-oscp.md)
