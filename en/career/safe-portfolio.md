# Building a Safe Portfolio

> **Independent, unofficial study resource.** OSCP, OSCP+, PEN-200, OffSec,
> Kali, and other credential or product names are trademarks of their owners.
> This site is not affiliated with or endorsed by them and contains no official
> courseware, exam dumps, reproduced labs, or copyrighted material. Every
> example assumes a lab you own, a range whose rules you follow, or work covered
> by explicit written permission **that includes publication**. This article
> covers process, judgment, evidence, and defence: no commands, payloads,
> exploit steps, escalation, evasion, pivoting, or weaponizable artifacts.
> It is education, not legal, financial, tax, or regulatory advice.

A portfolio is a promise to a stranger: *you can trust me with a boundary
because I can show how I kept one*. It is not a shelf of badges or a scrapbook
of captures. Three modest documents a reviewer can read in ten minutes and
question for an hour are enough: each says what was allowed, what was observed,
what was concluded, what was **not** established, and what a defender could
change.

The governing rule: a portfolio must never create a new victim. Testing
permission and publication permission are separate grants. A capture from your
own machine can still expose a relative's device name, an employer's wallpaper,
or a customer's data in a tab. Once online, assume it is cached and copied
before you can change your mind.

The boundary that authorises work is covered in
[Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md); evidence
phases are mapped in
[Methodology Map: From Scope to Report](../fundamentals/methodology-map.md);
reporting is covered in [Report Writing & Evidence](../exam/report-and-evidence.md).

## Learning objectives

After working through this article you should be able to:

1. State four purposes a portfolio serves and name an artefact for each.
2. Sort any artefact into **safe to share**, **keep private**, or **never publish**, with a recorded reason.
3. Apply minimum-necessary disclosure to an image, a report, and a repository, including metadata and history.
4. Write a lab-scoped note separating observation, inference, limitation, and a defensive change.
5. Explain why testing permission differs from publication permission, and what to request in writing.
6. Apply URL, static-site, naming, copyright, and trademark care to a public portfolio.
7. Score a portfolio with a reviewer's rubric and repair the weakest artefact before adding another.
8. Produce a write-up template, a disclosure checklist, and a pre-publication decision record.

If you can do items 2, 3, and 4, your portfolio can be read without creating
new exposure. If you cannot, more artefacts only spread the risk.

---

## What the portfolio is for

Hiring is a risk decision. A manager is asking whether you will respect a
change window, stop when a system behaves strangely, and write a report someone
can act on. Adjectives do not answer that; artefacts do.

| Purpose | Reader is looking for | Weak substitute |
|---|---|---|
| Judgement | A named boundary, an honoured stop, a refused assumption | A list of tools used |
| Communication | One finding explained to an engineer and to a manager | Raw output with no interpretation |
| Learning over time | Dated revisions, including a withdrawn claim | One polished document with no history |
| Restraint | Details deliberately omitted, with reasons | "I could have gone further" |
| Evidence discipline | A short chain from observation to claim | A pile of unexplained captures |

A **hiring reviewer** wants caution and reasoning; a **defender** wants a
control lesson; **you** want a record that survives memory decay. A minimal
portfolio has three items: a bounded lab write-up, a methodology or control map,
and a self-assessment containing a correction made after review.

Be precise about credentials. The OffSec PEN-200 page was checked on **27 Nov
2026** and presents **OSCP** and **OSCP+**; treat that as dated. Do not assert
duration, question count, pass marks, prices, retake rules, validity, credit
figures, or domain weights without a dated official citation; prefer "verify on
the official page". The artefact carries the weight; the credential is context.
See [Careers After OSCP](oscp-careers.md).

---

## Evidence you can produce safely

An **artefact** is a dated record another person can inspect. The safest ones
are built from your own reasoning and your own synthetic environment.

| Artefact | Safe form | Risky form |
|---|---|---|
| Lab note | Owned machines, invented names, dated boundary | Notes naming a relative's device or real address |
| Sanitised report | Fictional organisation, regenerated exhibits, stated limit | Client document with logos, IDs, names, live URLs |
| Methodology map | Phase-to-gate chart naming each artefact | Engagement checklist with client exceptions |
| Control design | Safeguard, failure modes, verification condition | Live configuration with real values |
| Self-assessment | Dated reflection naming a withdrawn claim | Self-praise or an invented score |
| Competition note | Post-event, rules-compliant, reframed as a lesson | Live flags, exact reproduction, platform links |
| Exhibit image | New synthetic page with neutral labels | Cropped real capture with tabs or metadata |
| Activity journal | Your log, generic labels, owned windows | Exported logs with usernames or tenant data |

Keep raw notes private and publish a **derived** note. A methodology map shows
structure without exposure. A control design names a safeguard, its assumption,
and the observation that would prove it works. A self-assessment shows
coachability better than an unchallenged report.

**Synthetic** means invented environments and identities; a **fictional
composite** combines scenarios and implies no real organisation. Both are valid
when labelled. Do not launder a real incident into fiction by changing only the
company name: industry, city, dates, unusual tools, and event sequence still
identify the source.

---

## Safe to share / keep private / never publish

"Keep private" means usable in a private review or interview, not on a public
site. "Never publish" means no release at all, including a paraphrase or hint.

| Artefact or detail | Safe to share | Keep private | Never publish |
|---|---|---|---|
| Lab notes | Owned lab, invented names, boundary line | Raw notes with real hostnames | Material copied from a course or colleague |
| Report excerpts | Written-approved sample of exact text and images | Draft with internal identifiers | Unapproved client report, even without logo |
| Screenshots | Newly generated synthetic interface | Real capture awaiting regeneration | Capture with personal data or third-party systems |
| Real-system findings | Generic control lesson with no source detail | Facts held for an approved audience | An unintentional weakness, or any locating hint |
| Competition material | Post-window lesson, rules respected | Solve notes during a restricted period | Live flags, handles, step-by-step reproduction |
| Logs | One invented conceptual line | Your detailed logs with generic labels | Exported logs with real users or tenant data |
| Metadata and history | Fresh export with properties checked | Drafts in a private workspace | Revisions containing earlier sensitive content |
| Credentials | A note that no real secrets were used | Nothing: do not store real secrets | Any real key, session value, password, record |
| Names and quotes | Role labels and dates; consent obtained | Named reviewer before consent | Someone's words without permission |
| Branding | Your own plain title page | Client templates in approved storage | Logos, slides, vendor templates, courseware |
| Credential claims | Verified, dated statement of your own status | Unverified assumptions about status | Invented exam details, scores, "official" material |

Two rules deserve emphasis: **ownership of a file is not ownership of the
information inside it**, and **unclear permission is no**. Silent competition
rules, a vague "feel free to talk", or borrowed tutor material all mean private.

---

## The publication decision flow

The diagram describes decisions, not technical procedure. `STOP` means the item
does not go public in its current form; it may still be useful privately.
`REDACT` means rebuild or substitute, then re-enter the flow. `PUBLISH` is the
last branch, reached only after two independent review passes.

```
                  +----------------------------------+
                  |  Candidate item, draft version 1 |
                  +----------------+-----------------+
                                   v
                  +----------------------------------+
                  | 1. Do I own it, or hold written   |
                  |    permission for THIS version?  |
                  +---+--------------------------+---+
                      |NO                        |YES
                      v                          v
            [ STOP — private ]      +---------------------------+
            | record the reason;    | 2. Could it identify a    |
            | no near-copy or hint  |    person or real system? |
            +-----------------------+---+-------------------+---+
                                        |YES                |NO
                                        v                   v
                         +------------------------+  +----------------+
                         | 3. Can identifiers go  |  | 4. Does it     |
                         |    without killing the |  |    teach a     |
                         |    lesson?             |  |    decision?   |
                         +---+---------------+----+  +--+---------+--+
                             |NO            |YES       |NO       |YES
                             v              v          v         v
                     [ STOP —      [ REDACT —   [ STOP —    [ continue ]
                      rebuild       regenerate    drop        |
                      synthetic     + recheck     filler      v
                      lab ]         -> step 2     only  +----------------+
                                                        | 5. Factual pass|
                                                        |  + disclosure  |
                                                        |  pass, two     |
                                                        |  different eyes|
                                                        +--+---------+---+
                                                           |FAIL     |PASS
                                                           v         v
                                                    [ REDACT ]  [ PUBLISH ]
                                                    recheck     source label
                                                    -> step 2   + date + limits
```

The first gate has no "almost authorised" branch. An item with no teaching value
stops at step 4: clutter is not portfolio material.

---

## Minimum-necessary disclosure

**Minimum-necessary disclosure** means sharing only the detail the reader needs
for the decision at hand. Decide the lesson first, then construct evidence that
carries nothing else.

| Data class | Default action | Safe substitute |
|---|---|---|
| Names, usernames, emails | Remove | Role labels: operator, reviewer, owner |
| Hostnames, addresses, domains | Replace | Reserved names such as `lab-a.example.test` |
| Engagement timestamps | Generalise | "Week two", or a date in your owned lab |
| Real interface captures | Regenerate | Synthetic page, neutral labels, no live links |
| Keys, tokens, personal records | Never include | A note that no real secrets were used |
| Internal paths, project IDs | Replace | Generic categories: configuration file, asset A |
| Log excerpts | Rewrite | One invented conceptual line |
| Logos, templates | Remove | A plain title page of your own |
| File properties | Strip, then verify | Freshly exported file with no hidden fields |
| Version history | Treat as published | Clean repository from sanitised files |

A dark box can leave selectable text; a crop can leave a reflection,
notification, tab title, or wallpaper. **Combination risk** is re-identification
by joining harmless details: industry, city, month, and role can point to one
person even with every name gone. Unique error strings and codenames act as
fingerprints.

Prefer **regeneration**: build a harmless page with the same layout and capture
that. Reopen every export as a reader would. If a real weakness is found
unintentionally, stop, report it privately through the owner's channel, and do
not publish, hint, or reuse it. Any disclosure obligation belongs to the owner
and applicable local rules; that is process guidance, not legal advice.

---

## Lab-scoped write-ups that teach defence

Use six beats: **question** (what you wanted to learn), **boundary** (owned
systems, exclusions, stop condition), **observation** (a dated fact from a
generic source), **inference** (a claim separated from fact), **limit** (what
you did not establish and why elsewhere matters), and **defensive change** (a
control plus a way to know it works).

Write at the level of conditions and signals: "An internal function relied on
network placement instead of an access check" teaches as much as a route and
harms nobody. Avoid a "try this at home" tone. Include failed paths — the
control that blocked you, the discarded hypothesis — because defenders learn
more from a blocked attempt.

Priority is a reasoned judgement using exposure, prerequisites, impact, and
compensating controls, with a note that lab impact is illustrative. Include
**positive findings**: controls that worked. For an approved excerpt, publish
only text and images cleared in writing. If refused, publish methodology,
control design, or the lesson, never a veiled version of the same facts.

Competition material needs its own care: read the rules, wait out any required
period, and keep the note private when rules are unclear. A flag is a receipt,
not evidence of judgement. The artefact is the assumption exposed, the
corresponding defensive check, and the question a puzzle cannot answer about
production. See [Labs, CTFs & Cyber Ranges](../exam/labs-and-ranges.md).

---

## Evidence handling and chain of custody

**Chain of custody** means a record of what was collected, where it lives, who
can read it, how long it is kept, and how it is destroyed. Use three zones:
**private originals** in approved storage, a **working** zone for derived
drafts, and a **public** zone with only files that passed both review passes.
Never move a file straight from private to public.

A work laptop may be managed or synced to a corporate tenant, and an unapproved
tool can take data outside your control. Use approved storage, an agreed
retention period, and a destruction event with an owner and date. If no rule
exists, ask rather than invent one.

| Handling question | Defensible answer | Fragile answer |
|---|---|---|
| Where are originals? | Named approved private location | "In my downloads" |
| Who can read them? | Named roles only | "Anyone on the shared drive" |
| How long are they kept? | Fixed period with a reason | "Until I tidy up" |
| What is public? | Exact filenames and versions | "Everything in that folder" |

---

## Naming, disclosure etiquette, and coordination

**Naming etiquette** means neutral titles that reveal no target, person, or
unwanted chronology. File names, commit messages, slide titles, image alt text,
and link slugs are all publication surfaces. Use "access-check assumption in a
synthetic web lab", not a title containing a customer name or platform handle.

**Disclosure etiquette** means coordinating before exposing. For a real system,
report through the owner's channel and let the owner manage timing; no teaser,
cryptic claim, or redacted capture while a fix is in progress. Ask before naming
a reviewer; a role label and date are often enough, and peer checks should be
recorded.

Employers may require review of external writing; client agreements may
restrict samples after engagement ends. Request written review of the **exact
draft**, including images. If approval is withheld, publish material with no
employer or client facts. "I cannot show that; here is the control lesson" is
professional. Avoid **lab laundering** — dropping "lab" so synthetic work sounds
like client work. Clearly labelled synthetic work is respected when reasoning is
good.

---

## URL, static-site, and repository hygiene

A public portfolio is usually a static site backed by a repository. Both layers
publish more than the visible page.

| Surface | Safe habit | Common leak |
|---|---|---|
| Page URL | Neutral slug | Slug repeating the removed target name |
| Repository name | Generic portfolio name | Directory named after a client |
| Commit history | Sanitised files from the first revision | Raw file committed early, "deleted" later |
| Branches and pull requests | Same checks as the main branch | Sensitive draft in an unmerged branch |
| Issue tracker | Your questions and reviewer feedback | Pasted tickets or colleague names |
| Image assets | Regenerated images, checked properties | Original with personal data in metadata |
| Example configuration | Placeholders and invented values | Real address, internal ID, token-like string |
| Build output | Generated only from sanitised sources | Old build directory with earlier captures |
| Analytics and comments | Reviewed against your own policy | Third-party scripts collecting visitor data |
| Link targets | Checked before publication | Link to a live platform or private document |

Deletion does not erase earlier revisions, forks, caches, or mirrors. Start
clean, review the full history, and avoid forks you do not control. Build
locally, inspect output, exclude drafts, and confirm no hidden directory is
served. After release, visit as a stranger: open every link, view source, and
try a guessed path.

---

## Copyright and trademark care

**Copyright** controls copying of a work; **trademark** identifies a source of
goods or services. Your notes are all rights reserved by default. To invite
reuse, state a licence in a `LICENSE` notice and read its text. You can licence
only your prose, diagrams, and synthetic examples. Client templates, slides,
captures, vendor reports, and reviewer comments belong to their owners.

Credential names need similar care: describing your own study differs from
implying endorsement. Do not use a vendor logo as a banner, present unofficial
notes as courseware, or reproduce lab material. State that the resource is
independent and verify programme detail on the official page with a date. If
local law or an employment agreement adds duties, follow it; verify locally.
This is not legal advice.

---

## How reviewers read a portfolio

Reviewers scan the index, open one artefact, then probe it in conversation. A
ninety-second scan looks for a title, source label, date, boundary, and working
link. The next minute tests one claim: what was observed, what was assumed, what
would prove a fix. "What did you not do, and why?" cannot be faked by polish.
"Confidential material is withheld by design" teaches more than a vague story
with names removed badly.

Self-score each artefact from 0 to 3. A zero is a repair task, not a reason to
start another project; read the zeros first.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Boundary | None stated | Implied in prose | Inclusions and exclusions listed | Plus stop condition and source on page one |
| Source honesty | Lab as client work | Unclear | Labelled | Labelled with permission scope and date |
| Evidence | Unexplained captures | Some captions | Few exhibits tied to claims | Regenerated exhibits tied to specific claims |
| Reasoning | Conclusion only | Fact and guess mixed | Observation/inference separated | Plus limits and confidence explicit |
| Defensive value | Nothing to change | Generic advice | One control option | Options, trade-offs, owner, verification |
| Communication | Jargon only | One audience | Clear summary and detail | Two audits for two audiences, both short |
| Learning trajectory | Single document | Dated, unchanged | Dated revisions | Withdrawn claim and correction recorded |
| Response to review | Absent or defensive | Verbal acknowledgement | Change described | Change visible with role and date |
| Safety and restraint | Sensitive detail exposed | Partial redaction | Withheld with reason | Decision record and second disclosure pass |

A score of 3 means another person can audit your reasoning without asking for
context.

---

## Three fictional case studies

These are fictional composites with context, constraints, decisions, and
lessons only — no technical procedure and no real organisation implied.

### Case 1 — Dina and the "private" home lab

**Context.** Dina built a home lab to study access control. Her draft images
showed a personal email tab, a title using a local business name, a home network
notification, and a device-name document property. She had shared it with two
classmates.

**Constraints.** She owned the virtual machines, so testing authority was
clear; publishing those cues was not. Blurring would not reliably remove every
signal, and copies already existed outside her control.

**Decisions.** She withdrew the draft before indexing, asked the classmates to
delete copies, and rebuilt images in a fresh synthetic environment with reserved
names. Originals went into approved private storage with a withhold note. The
public version states "synthetic home lab; no external systems involved". A
classmate who had not produced the artefacts did the disclosure pass, found a
remaining property field, and she recorded the fix.

**What this teaches.** Owning the lab does not make every cue publishable.
Harmless details combine into identification, regeneration beats editing, and a
recorded withheld item shows more judgement than pretending the first draft
never existed.

### Case 2 — Marek and the approved-but-silent engagement

**Context.** Marek completed an authorised internal exercise for a fictional
firm. The letter allowed him to "discuss the work publicly", but client policy
required written approval for samples and none was given. His draft held
internal URLs, role names, a dashboard image, and a logo template.

**Constraints.** Renaming the firm would not help: the product combination and
the unusual sequence of observations were distinctive. His employer also
required review of external writing connected to client work.

**Decisions.** He sent the exact draft for written review; the client declined.
He published three items with no client facts: a methodology map with gates and
stop conditions, a control-design diagram with a verification condition, and a
dated reflection on qualifying an impact claim when prerequisites were
uncertain. The real report stayed in approved storage and informed interviews
only generally; the refusal was recorded without naming the client.

**What this teaches.** Permission to work is not permission to show. When a real
artefact cannot be shared, reasoning and defensive ideas still can be. Saying
why evidence is private is a positive signal.

### Case 3 — Sofia and the competition window

**Context.** Sofia solved several training challenges and kept detailed notes.
One event forbade solution write-ups until after the closing date; another
discouraged exact reproduction. Her notes included platform links, teammate
handles, and a flag image. She had no client work and no formal reviewer.

**Constraints.** Flags prove puzzle completion, not judgement about scope or
defence. Publishing inside a restricted window could spoil the event, and she
could not name teammates without consent.

**Decisions.** She waited until the rules allowed publication, then rewrote two
notes as defensive lessons: an assumption about a trust boundary, and a control
that failed when input was unvalidated. Flags, handles, links, and reproduction
steps were removed. Each note has a limitation section and a verification
condition. A third artefact is a self-assessment of boundary questions she would
ask before real work, reviewed by a study partner recorded by role, not name.

**What this teaches.** The artefact is the reasoning, not the receipt. Obey event
timing, reframe competition work as a control lesson, and add boundary
discipline a flag cannot demonstrate. Informal peer review still counts when
recorded.

---

## Common mistakes worth memorising

- **Screenshot worship.** A capture treated as proof, not evidence tied to a claim.
- **Lab laundering.** Dropping "lab" so synthetic work sounds like client work.
- **Permission confusion.** Assuming testing approval covers publication.
- **Blur theatre.** Hiding text while metadata and reflections remain.
- **Combination blindness.** Forgetting place, date, and role can identify one person.
- **Flag hoarding.** Publishing receipts with no inference or lesson.
- **Trophy inflation.** Unverified credential status presented as current fact.
- **Weaponised write-ups.** Teaching a route, not the control that stops it.
- **History amnesia.** Deleting a file while ignoring revisions and forks.
- **Licence trespass.** Republishing courseware, templates, or client documents.
- **Quantity spiral.** A tenth shallow item instead of repairing the second.
- **Review avoidance.** Publishing alone, then blaming reviewers.

---

## Reusable templates and checklists

### Write-up template

```
Title:          [neutral; no target, person, or unusual date]
Source:         [owned lab / range rules / written-approved sample]
Date:           [YYYY-MM or owned-lab window]
Question:       [one sentence: what I wanted to learn]
Boundary:       [included; excluded; stop condition; who approved]
Observation:    [dated fact, generic source, no identifier]
Inference:      [my claim, explicitly separated from the fact]
Limit:          [what was NOT established, and why elsewhere matters]
Defensive idea: [control or check a defender could adopt]
Verify by:      [observable condition that would show it works]
Positive finding: [a control that blocked or contained the work]
Feedback:       [reviewer role, date, change made]
Status:         [public / private — reason if private]
```

### Disclosure checklist

- [ ] Source is owned, synthetic, or covered by written publication permission.
- [ ] Permission covers this exact version, including images and quotes.
- [ ] No names, usernames, emails, or personal identifiers remain.
- [ ] No real hostnames, addresses, domains, or internal project names remain.
- [ ] No keys, session values, passwords, or personal records appear anywhere.
- [ ] Images regenerated, or checked for tabs, notifications, reflections, backgrounds.
- [ ] File properties and embedded comments stripped, then reopened and verified.
- [ ] Log excerpts, if any, invented and conceptual.
- [ ] Logos, templates, and third-party diagrams removed or replaced.
- [ ] Slugs, file names, alt text, and commit messages checked for identifiers.
- [ ] History, branches, builds, and forks contain only sanitised content.
- [ ] Competition rules read, and any waiting period ended.
- [ ] Reviewer consent obtained before naming or quoting anyone.
- [ ] Licence covers only material the author owns.
- [ ] Source label, date, and limitations appear on the first page.
- [ ] A second person completed the disclosure pass.
- [ ] Private originals are in approved storage with a retention decision.
- [ ] Withhold or never-publish decision recorded with its reason.
- [ ] Published URL checked as a stranger would see it.

### Portfolio index template

| # | Artefact | Source label | Date | Skill shown | Defender lesson | Link | Review status |
|---|---|---|---|---|---|---|---|
| 01 | | owned lab / range / approved sample | | | | | self / peer reviewed |

### Pre-publication decision record

```
Artefact:          [name and version]
Right to share:    [owned / range rules / written permission reference]
Publication scope: [exact files, text, and images approved]
Harm check:        [who could be identified or affected]
Combination check: [place + date + unusual detail reviewed]
Disclosure actions:[regenerated / removed / generalised / withheld]
Reviewers:         [factual pass / disclosure pass, roles and dates]
Decision:          [PUBLISH / REDACT / STOP] + one-sentence reason
Review date:       [when to look again]
```

### Evidence-handling note

```
Private originals: [approved location; not linked from public index]
Access roles:      [who may read originals]
Retention:         [period and reason]
Destruction:       [owner, trigger event, agreed method]
Public files:      [exact filenames and versions]
```

---

## Practice by section

Rehearse each decision before opening the key.

### Set A — Permission and classification

**Q1.** Your own lab note contains a screen name matching a local business;
publication of that name was never discussed. What is the branch?

**Q2.** A client says "feel free to talk about the project" but approves no
text or images. Can you publish a sanitised report?

**Q3.** A competition's rules say nothing about write-ups. What do you do?

<details>
<summary><strong>Answer key — Set A</strong></summary>

**A1.** `STOP` for the current version, then `REDACT` by regenerating in a
synthetic environment and re-entering the flow. Owning the lab does not grant
permission to publish a third party's name.

**A2.** No. Approval to discuss is not approval to publish a specific artefact.
Request written approval of exact text and images; if refused, publish
methodology or control-design material with no client facts.

**A3.** Treat silence as no. Ask the organisers, wait for a stated window, or
keep the note private. Never publish live flags, handles, or exact reproduction.

</details>

### Set B — Redaction and narrative

**Q4.** Which is safer: blurring a real capture or generating a new synthetic
page, and why?

**Q5.** Rewrite for a defender without a recipe: "I reached an internal function
that should not have been reachable."

**Q6.** Your write-up calls a finding "critical" because a tool labelled it so.
What is missing?

<details>
<summary><strong>Answer key — Set B</strong></summary>

**A4.** Generating a new page. Blur can leave selectable text, metadata,
reflections, tabs, or notifications, and combination details can survive.

**A5.** State a condition and a control: an internal function relied on network
placement instead of an access check; restrict it by role and segment, then
verify role assignments and reachability. Keep observation, inference, and limit
separate.

**A6.** A written rationale: exposure, prerequisites, impact, compensating
controls, evidence for each, and a note that lab impact is illustrative. A
borrowed label is not a challengeable argument.

</details>

### Set C — Site, history, and rights

**Q7.** A sensitive file was committed early and deleted in a later revision.
Is the repository safe to share?

**Q8.** Which files may you place under a licence of your own choosing?

**Q9.** A page body is clean but its URL slug reveals a client codename. What
do you do?

<details>
<summary><strong>Answer key — Set C</strong></summary>

**A7.** No. Earlier revisions, branches, forks, and caches may retain it. Start
a clean repository with sanitised files from the first revision and review the
whole history.

**A8.** Only what you own: your prose, diagrams, and synthetic examples. Client
templates, courseware, logos, platform captures, and reviewer comments are not
yours to licence. Read the licence text itself.

**A9.** Treat the slug as published content. Change it, rebuild the site, and
recheck outgoing links and generated output before release.

</details>

### Set D — Review and accuracy

**Q10.** A reviewer cannot tell which index items are labs. What do you fix first?

**Q11.** A CV line claims a current credential status you have not verified on
the official page. What is wrong and how do you fix it?

**Q12.** An interviewer asks for a real example; you only have synthetic work.
What do you say?

<details>
<summary><strong>Answer key — Set D</strong></summary>

**A10.** Add a source label, date, and boundary line to every index entry, then
repair the strongest artefact before starting another project. Reviewers scan
first and read deeply second.

**A11.** It may misrepresent status and imply details you cannot support. Verify
on the official page with a dated citation, then state a narrow accurate claim
or omit it. Do not invent an exam format, validity term, or score.

**A12.** Say plainly the work was a synthetic lab, then walk through boundary,
observation, inference, limitation, and defensive change. Add that confidential
material is withheld by design and that the decision is recorded.

</details>

---

## Glossary

| Term | Plain-language meaning |
|---|---|
| **Artefact** | A dated record someone can inspect to judge your work |
| **Boundary** | The line between what you may assess or share and what you may not |
| **Chain of custody** | A record of what was collected, where it lives, who handled it |
| **Combination risk** | Identification caused by joining harmless details |
| **Disclosure pass** | A review of only what a published item reveals |
| **Fictional composite** | An invented scenario from several cases, implying no real case |
| **Flag** | A competition receipt; puzzle completion, not judgement |
| **Lab laundering** | Presenting synthetic work as client work |
| **Minimum-necessary disclosure** | Sharing only what the reader needs to decide |
| **Positive finding** | A control that worked and is worth recording |
| **Publication permission** | Explicit approval to share specific material |
| **Regeneration** | Building clean evidence afresh, not editing an original |
| **Retention decision** | A choice on how long evidence is kept and when it is destroyed |
| **Static site** | Served files; slugs, builds, and hidden paths publish too |
| **Withhold** | Deliberately not publishing, with the reason recorded |

---

## References and verification

- **OffSec PEN-200 page** — checked **27 Nov 2026**; presents OSCP and OSCP+.
  Verify duration, format, validity, renewal, prices, and domains on the official
  page. None are stated here as fact.
- **NIST SP 800-115, *Technical Guide to Information Security Testing and
  Assessment*** — public process reference from 2008; check its status and any successor.
- **NIST NICE Cybersecurity Workforce Framework (SP 800-181)** — public work
  vocabulary; verify the current revision.
- **PTES (Penetration Testing Execution Standard)** — public engagement
  structure; terminology changes, so verify the source.
- **OWASP ASVS and OWASP Testing Guide** — web-focused references for defensive
  lessons; both versioned, so confirm the release.
- **MITRE ATT&CK** — a living knowledge base for defensive reasoning, not
  instructions; record the snapshot date.
- **Hosting, repository, and licence documentation** — history, caches, and
  deletion behaviour change; read current docs and never assume deletion erases a file.
- **Employer policies, engagement letters, competition rules, and local privacy
  rules** — these take precedence and vary by jurisdiction. Verify locally. This
  is education, not legal, financial, tax, or regulatory advice.

## See also

- [Scope, Authorization & Ethics](../fundamentals/scope-and-ethics.md)
- [Methodology Map: From Scope to Report](../fundamentals/methodology-map.md)
- [Report Writing & Evidence](../exam/report-and-evidence.md)
- [Labs, CTFs & Cyber Ranges](../exam/labs-and-ranges.md)
- [Careers After OSCP](oscp-careers.md)
- [Next Certifications & Skills](next-steps.md)

Companion guides on the published site (placeholder URLs — replace with the
repository owner before deploying):

- [Building a Safe Portfolio](https://siedysoes.github.io/csix-oscp/en/career/safe-portfolio.html)
- [Careers After OSCP](https://siedysoes.github.io/csix-oscp/en/career/oscp-careers.html)
- [Report Writing & Evidence](https://siedysoes.github.io/csix-oscp/en/exam/report-and-evidence.html)
- [Scope, Authorization & Ethics](https://siedysoes.github.io/csix-oscp/en/fundamentals/scope-and-ethics.html)
- [Next Certifications & Skills](https://siedysoes.github.io/csix-oscp/en/career/next-steps.html)
