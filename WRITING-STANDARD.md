# CSIX OSCP — Writing Standard (approved 27 Nov 2026)

This file is the contract for every article in this repo. The approved reference
implementation is `csix-ecsa/en/fundamentals/pentest-methodology.md` (~5,449
words) in the sibling ECSA repo. Read it before writing. Match or exceed its
depth and structure; never copy its sentences or cases.

## Hard format rules

- Pure Markdown, **no front matter**.
- First line is exactly `# <title from topics.json>`. No text before it.
- Last `##` heading is exactly `## See also` (EN) or `## Lihat juga` (ID).
- **4,200–5,500 words** per article. Shorter is a regression.
- No HTML except `<details>` / `<summary>` for answer keys.

## Required content blocks

1. **Learning objectives** — 5–8 measurable outcomes.
2. **Deep explanation** — prose plus **at least 2 tables**; define terms when first used.
3. **ASCII flow diagram** in a fenced code block whenever the topic has a process,
   including decision/stop branches.
4. **At least 2 fictional worked case studies** with context, constraints,
   explicit decisions, and a "what this teaches" lesson. No technical procedure.
5. **Practice by section** — at least 8 scenario questions with answer keys inside
   `<details>` blocks. Rehearse decisions, not vocabulary.
6. **Common mistakes** — a memorable list.
7. **Reusable templates / checklists** — something the reader can copy into notes.
8. **Glossary** — at least 8 terms in plain language.
9. **References and verification** — official and public framework sources with
   "verify current version" caveats.

## Safety and accuracy rules — read this twice

- Independent, **unofficial** study resource. OSCP, OSCP+, PEN-200, OffSec,
  Kali, and other credential or product names are trademarks of their owners.
  No affiliation, no official courseware, no exam dumps, noreproduced labs.
- **Authorized testing only.** This site teaches process, judgment, evidence,
  reporting, and defense. **No commands, payloads, exploit steps, privilege
  escalation recipes, evasion techniques, pivoting procedures, or
  weaponization.** Core domains (Linux, Active Directory, web, binary, cloud)
  are taught conceptually: what the concept is, what evidence would prove it,
  how to reason about it, how to document it, and how to defend it. Where the
  official syllabus names a technique, describe the *idea and the defensive
  lesson* — never the steps.
- The brand used across this site is **CSIX OSCP**. OffSec's PEN-200 page was
  checked **27 Nov 2026** and presents **OSCP** and **OSCP+** (lifetime OSCP;
  OSCP+ as a time-limited designation with renewal paths). Treat every such
  detail as a dated observation, not a permanent fact. **Do not assert exam
  duration, question count, pass mark, price, retake rules, validity terms,
  CPD/CPE figures, or domain weights as fact** without an explicit dated
  official-source citation — and prefer "verify on the official page".
  Vendor statistics and learner quotes are **marketing claims**, not guarantees.
- Education, **not legal, financial, tax, or regulatory advice**.
- Companion CSIX links MUST use working published URLs under `https://siedysoes.github.io/csix-oscp/` (hash routes are acceptable); no owner placeholders remain.
  Never hardcode a GitHub owner.
- Internal relative Markdown link **text** must exactly match a title in
  `topics.json` for the same language; the **path** must be the target article's
  path from `topics.json`.

## Exact article titles

Read `topics.json` for the authoritative list. Never paraphrase a title.

### English

1. What Is OSCP
2. OSCP vs CEH, CPENT & OSCP+
3. Scope, Authorization & Ethics
4. Methodology Map: From Scope to Report
5. OSCP Exam Format & Domains
6. Labs, CTFs & Cyber Ranges
7. Core Domains: Linux, AD, Web, Binary
8. Report Writing & Evidence
9. A Practical Study Plan
10. Costs, Validity & CPD
11. Careers After OSCP
12. Building a Safe Portfolio
13. Next Certifications & Skills

### Bahasa Indonesia

1. Apa Itu OSCP
2. OSCP vs CEH, CPENT & OSCP+
3. Lingkup, Otorisasi & Etika
4. Peta Metodologi: Dari Lingkup ke Laporan
5. Format Ujian & Domain OSCP
6. Lab, CTF & Cyber Range
7. Domain Inti: Linux, AD, Web, Binary
8. Penulisan Laporan & Bukti
9. Rencana Belajar Praktis
10. Biaya, Masa Berlaku & CPD
11. Karier Setelah OSCP
12. Membangun Portofolio yang Aman
13. Sertifikasi & Skill Berikutnya

## Indonesian articles

- Write natural, professional Bahasa Indonesia — not literal translation.
- First line exactly matches the `id_lang.title` in `topics.json`.
- Final H2 exactly `## Lihat juga`.
- Link text uses the Indonesian titles from `topics.json`.
