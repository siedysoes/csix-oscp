# csix-oscp

![csix-oscp banner](assets/banner.svg)

**Free bilingual (EN/ID) OSCP study guides — scope and ethics, methodology, labs and cyber ranges, core domains, report writing, exam verification, and careers. Authorized testing only. No exploit steps.**

[![CI](https://github.com/siedysoes/csix-oscp/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-oscp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-oscp/)
[![OffSec](https://img.shields.io/badge/OffSec-OSCP%20%2F%20PEN--200-22d3ee)](https://www.offsec.com/courses/pen-200/)

`csix-oscp` is a structured knowledge base about the **OffSec Certified
Professional (OSCP)** path and its companion PEN-200 training. OffSec's course
page was checked **27 Nov 2026** and presents both **OSCP** and **OSCP+**;
details such as exam format, validity, and renewal can change, so verify them
on the [official page](https://www.offsec.com/courses/pen-200/) before making
any decision.

This site explains what the credential is, how it compares with CEH, CPENT,
and OSCP+, how a penetration test is scoped and authorized, how the workflow
runs from planning to reporting, how to practise safely in labs, how to reason
about Linux, Active Directory, web, and binary concepts, how to write evidence
that survives review, and what careers the credential can support.

Each article is a **full study guide** (about 4,200–5,500 words) with learning
objectives, deep explanations, tables, ASCII decision diagrams, fictional
worked cases, scenario exercises with answer keys, reusable templates, a
glossary, and dated verification notes. The material is meant to be studied,
not skimmed.

> ⚠️ **Independent study resource.** OSCP, OSCP+, PEN-200, OffSec, Kali, and
> other credential or product names are trademarks of their respective owners.
> This project is **unofficial** and **not affiliated with or endorsed by
> OffSec**. It contains no official courseware, no lab reproductions, no exam
> dumps, and no copyrighted content. Exam duration, question count, pass mark,
> price, retake policy, validity terms, CPE figures, and domain weights are
> deliberately not stated as permanent facts — verify everything on
> [offsec.com](https://www.offsec.com/courses/pen-200/).
>
> 🛡️ **Authorized testing only.** These guides teach process, judgment,
> evidence, reporting, and defense. They contain **no commands, payloads,
> exploit steps, privilege-escalation recipes, evasion techniques, pivoting
> procedures, or weaponization**. Technical topics are described conceptually:
> what the idea is, what evidence would prove it, how to document it, and how
> to defend against it. Practise only in labs you own or systems you have
> explicit written permission to test.
>
> 📄 **Not advice.** This is education, not legal, financial, tax, or
> regulatory advice. Vendor statistics and learner stories are marketing
> claims, not guarantees.

> 🌐 **Read it on the web:** **https://siedysoes.github.io/csix-oscp/**

## What's inside

### Fundamentals (4 articles)

| Article | You'll learn |
|---------|--------------|
| [What Is OSCP](en/fundamentals/what-is-oscp.md) | What the credential represents, current branding, and who it suits |
| [OSCP vs CEH, CPENT & OSCP+](en/fundamentals/oscp-vs-others.md) | Focus, audience, and prerequisites — verify each issuer |
| [Scope, Authorization & Ethics](en/fundamentals/scope-and-ethics.md) | Rules of engagement, stop conditions, privacy, and written permission |
| [Methodology Map: From Scope to Report](en/fundamentals/methodology-map.md) | The end-to-end workflow at a conceptual level |

### Exam & Practice (6 articles)

| Article | You'll learn |
|---------|--------------|
| [OSCP Exam Format & Domains](en/exam/exam-format.md) | How to verify current format officially, plus a PEN-200 objective map |
| [Labs, CTFs & Cyber Ranges](en/exam/labs-and-ranges.md) | Safe lab design, isolation, snapshots, and cleanup |
| [Core Domains: Linux, AD, Web, Binary](en/exam/core-domains.md) | Conceptual maps with evidence questions and defensive takeaways |
| [Report Writing & Evidence](en/exam/report-and-evidence.md) | Turning observations into clear, reviewable evidence and reports |
| [A Practical Study Plan](en/exam/study-plan.md) | A routine built on notes, deliberate practice, and report writing |
| [Costs, Validity & CPD](en/exam/cost-validity.md) | Cost components and validity/continuing-education caveats |

### Career Paths (3 articles)

| Article | You'll learn |
|---------|--------------|
| [Careers After OSCP](en/career/oscp-careers.md) | Pentester, VAPT analyst, consultant, and adjacent roles |
| [Building a Safe Portfolio](en/career/safe-portfolio.md) | Lab-based write-ups that demonstrate skill without harming anyone |
| [Next Certifications & Skills](en/career/next-steps.md) | Logical next steps plus blue-team skills for a T-shaped profile |

Every article exists in **English** (`en/`) and **Indonesian** (`id/`).

## Read on the web

The site is a static single-page app (no server, no tracking) served by
GitHub Pages — it renders the Markdown files from this repo live:

- 🌐 **https://siedysoes.github.io/csix-oscp/**
- Language toggle **EN ↔ ID** in the top bar
- Search box filters topics as you type
- In-article links navigate without page reloads

## Repository layout

```
csix-oscp/
├── index.html        # web app shell
├── app.js            # router + search + language toggle
├── style.css         # dark theme, cyan branding
├── topics.json       # topic manifest (titles + paths, EN/ID)
├── assets/           # banner and vendored renderer
├── en/               # English articles
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── id/               # Indonesian articles
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── scripts/          # manifest and link validator
└── .github/workflows # CI: link + manifest validation
```

## Contribute

1. Fork and add/edit Markdown under `en/` (and translate under `id/`).
2. Register new topics in `topics.json` (both languages).
3. Open a pull request — CI checks that all links and manifest entries resolve.

Article style: pure Markdown, no front matter, `# Title` first line,
one `## See also` section with relative links at the end.
`WRITING-STANDARD.md` defines the full depth and safety contract.

## Related CSIX repos

- [CSIX CPENT](https://siedysoes.github.io/csix-cpent/) — EC-Council practical path
- [CSIX ECSA](https://siedysoes.github.io/csix-ecsa/) — legacy VAPT analyst path
- [CSIX Pentest](https://siedysoes.github.io/csix-pentest/) — broader fundamentals

## Languages

- English (this file)
- [Bahasa Indonesia](README.id.md)

## License

MIT — see [LICENSE](LICENSE). Content is free to learn from, share, and adapt
with attribution. OSCP, OSCP+, PEN-200, and OffSec are trademarks of their
owners; this project is an independent, unofficial study resource. Practice
only with authorization.
