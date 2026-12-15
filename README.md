<div align="center">

<img src="assets/banner.svg" alt="George Johnson: Associate Technical Writer, API documentation, release coordination" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=58A6FF&center=true&width=620&lines=Associate+Technical+Writer;API+Documentation+and+Docs-as-Code;Release+Coordination;Quarter+Planning+and+Prototypes" alt="Typing SVG" />

**I write API documentation and user guides for an enterprise SaaS platform. Alongside it, I do the work of an associate product manager: coordinating releases, planning quarters and building prototypes.**

**[View the live portfolio site](https://georgejohnsonoff-business.github.io/Portfolio/)**

</div>

```console
$ whoami
george-johnson
$ george --summary
role       Associate Technical Writer
domain     Enterprise B2B SaaS, API first, identity and access
writes     API reference · user guides · release notes
also       release coordination · quarter planning · prototypes
workflow   Docs-as-code · live API testing · audits
tooling    Python · JavaScript · React · Claude API · GitHub Actions
```

<div align="center">

![Merged PRs](https://img.shields.io/badge/Doc_PRs_merged-377-9ece6a?style=for-the-badge)
![Files](https://img.shields.io/badge/Files_changed-2%2C507-7aa2f7?style=for-the-badge)
![Pages audited](https://img.shields.io/badge/Pages_audited-196-bb9af7?style=for-the-badge)
![Prototypes](https://img.shields.io/badge/Prototypes_built-19-e0af68?style=for-the-badge)

<img src="assets/prs.svg" alt="Merged documentation PRs per month, 2026" width="100%" />

</div>

---

## 📚 Documentation: the main job

Click an item for the context, what I did and the outcome.

<details>
<summary><b>REST API reference</b> · 377 merged PRs</summary>

**Context.** An enterprise SaaS platform needs an accurate, consistent API reference, maintained in a shared docs-as-code repository.

**What I did.** Wrote and updated GET, POST and PUT pages on one structure: example request, parameters, example response, error codes. Called the real endpoints and captured real responses before publishing.

**Outcome.** 377 merged PRs and 2,507 files changed in 2026, about 110k lines added. Peak month: 70 merged PRs.

</details>

<details>
<summary><b>Release documentation</b> · 11 release epics</summary>

**Context.** Every quarterly release ships features that need docs on the day they go live.

**What I did.** Owned the documentation ticket for each released item, tracked the epics sprint by sprint, and chased pull requests that stalled or skipped required checks.

**Outcome.** One documentation epic per release window from April 2025 to December 2026.

</details>

<details>
<summary><b>Complex feature documentation</b> · Rules and stacking</summary>

**Context.** A promotion rules engine has settings, exclusivity, stacking, ranking and quantity conditions that interact.

**What I did.** Documented each rule, then planned a two-layer doc set: a core story plus per-flow documents that depend on it. Built an end-to-end walkthrough from a feedback session with the product team.

**Outcome.** A structured doc set with dependencies between pages made explicit.

</details>

<details>
<summary><b>Documentation tested against live systems</b> · Defects found</summary>

**Context.** Examples drift from real behaviour as features change.

**What I did.** Tested rewards and coupon features against a production environment. Found that a published update example fails, invalid values are rejected, one notification recipient type is silently dropped, and some returned types differ from the docs.

**Outcome.** Corrected examples and field types, each backed by a captured request and response.

</details>

<details>
<summary><b>Identity and access guides</b> · Guides + training</summary>

**Context.** Provisioning, single sign-on, roles and permissions are hard to explain to admins and customer success teams.

**What I did.** Wrote the guides, aligned permission docs to the live interface labels, produced a three-lesson training course on automated user management and a guided demo for a product launch day.

**Outcome.** Customer-facing material that matches the live product, plus training for the support team.

</details>

<details>
<summary><b>Documentation audits</b> · 196 pages, 230 URLs, 75 items</summary>

**Context.** Quality problems were being found page by page, after complaints.

**What I did.** Audited 196 pages for business examples (68 had none, 18 needed expansion), verified 230 URLs and found withdrawn pages still reachable, and checked 75 backlog items against their tickets with a verdict for each.

**Outcome.** Hard numbers on gaps, and tickets reopened where work reported as done was not.

</details>

<details>
<summary><b>Review and sync tooling</b> · Public on GitHub</summary>

**Context.** Style mistakes were reaching manager review, and docs lagged code changes.

**What I did.** Built a draft reviewer that scores 0 to 100 using Claude and keeps a feedback log, a sync workflow using GitHub Actions, a timezone reference tool and a pull request tracker.

**Outcome.** Fewer repeat mistakes and a reusable documentation workflow.

</details>

## 🧭 Product coordination: beyond the title

<details>
<summary><b>Multi-region sign-in rollout</b> · 4 regions</summary>

**Context.** A new sign-in experience had to go live region by region without disrupting existing customers.

**What I did.** Helped coordinate release dates by region, drafted communication for password-only and single sign-on organisations, compared old and new login traffic by brand, and followed up open questions after the first launch.

**Outcome.** First region went live on 11 November 2026 with no failures seen. Two more followed; the last was still being finalised.

</details>

<details>
<summary><b>Security assessment release</b> · 8 pages</summary>

**Context.** A security assessment required role-based access checks on pages that had none.

**What I did.** Supported the release: audited page permissions in a tracking sheet, wrote a guide and an announcement for customer success, and aligned the release plan with them.

**Outcome.** Eight pages gated behind roles, and the field teams briefed before release.

</details>

<details>
<summary><b>Sprint release tracking</b> · Tracker app</summary>

**Context.** Release items, tickets and docs drifted out of sync across sprints.

**What I did.** Ran sprint release checklists, reviewed the fortnightly demos, and built a release tracker web app and a documentation sprint tracker.

**Outcome.** One place to see what shipped, what is documented and what is blocked.

</details>

<details>
<summary><b>Quarter planning</b> · 60+ items, 5 quarters</summary>

**Context.** A backlog spread across quarters had inconsistent ranking, ownership and readiness.

**What I did.** Consolidated the items, ranked them per quarter with size, design status and one-pager links, checked each for a spec or design request, and ran prioritisation analysis for the next release.

**Outcome.** A ranked, auditable plan from April 2026 to June 2027.

</details>

<details>
<summary><b>Permission model</b> · Prototype + PRD</summary>

**Context.** Admins build custom permission sets in a UI that did not match the newer design.

**What I did.** Compared the live UI with the new design in a change log, built a working React prototype (55 commits) and drafted the PRD for giving organisation owners new standard permissions by default.

**Outcome.** A clickable prototype and a PRD with goals, requirements, scope and open questions.

</details>

<details>
<summary><b>Automated user provisioning</b> · 12 prototypes</summary>

**Context.** Enterprises needed users created and removed automatically from their identity provider.

**What I did.** Prototyped the provisioning log and user journey, separated the request log from the audit log, and specified safeguards for dormant users, role mapping and token generation.

**Outcome.** Journey and log behaviour settled before build, plus a training demo.

</details>

<details>
<summary><b>Single sign-on and MFA</b> · Prototypes</summary>

**Context.** Customers needed sign-on set up per brand with MFA exceptions and a way back in if it fails.

**What I did.** Prototyped setup, MFA settings, OTP recovery and just-in-time login, and wrote up the edge cases and break-glass exceptions.

**Outcome.** Agreed screen behaviour and edge cases for the team.

</details>

<details>
<summary><b>Multi-organisation accounts</b> · 2 prototypes + one-pager</summary>

**Context.** Large groups rebuilt the same role in every organisation.

**What I did.** Drafted a phased one-pager for a shared role library defined once at the account level, and built a platform console and an owner workspace prototype.

**Outcome.** A phased plan the team could scope, with the screens to match.

</details>

<details>
<summary><b>Audit logging</b> · 49-case test plan</summary>

**Context.** Actions on API clients, authentication and provisioning needed an auditable trail.

**What I did.** Drafted designs and PRDs, prototyped the six screen states with exact on-screen copy, wrote a 49-case test plan and checked an engineering build against its requirement.

**Outcome.** Specs, prototypes and test evidence for each audit trail.

</details>

## ⚙️ Toolkit

REST and OpenAPI · Markdown · Git and GitHub PRs · GitHub Actions · curl and API testing · Jira · React and Vite prototypes · HTML, CSS, JavaScript · Python · Claude API · Google Sheets and Apps Script · Vercel

## 🛠️ Built in my own time

| Project | What it does |
| --- | --- |
| [doc-reviewer](https://github.com/georgejohnsonoff-business/doc-reviewer) | Scores a draft 0 to 100 on structure, style and date rules using Claude, with a feedback log |
| [doc-review-app](https://github.com/georgejohnsonoff-business/doc-review-app) | A code change in a PR updates the API reference and a change log automatically |
| [Jo-home-automation](https://github.com/georgejohnsonoff-business/Jo-home-automation) | Climate Brain: a room climate controller driven by dew point physics, with a no-hardware simulation mode |
| [spendwiselygeorge](https://georgejohnsonoff-business.github.io/spendwiselygeorge/) | Personal expense tracker on GitHub Pages |

## 🏆 Recognition

| When | Award | For |
|---|---|---|
| Feb 2026 | **Product Rockstars** | Documentation and training for a platform-wide time zone change across several products and many APIs. The nominating product lead wrote: *"They were bold and effective in their delivery, ensuring the training was both clear and convincing, while providing a level of documentation detail that is truly impressive."* |
| Dec 2025 | **Spot Award** | Certificate of appreciation for outstanding contributions, dedication and excellence in demonstrating the core value of "Making Customer Successful". |

## 📬 Contact

- Email: [georgejohnsonoff@gmail.com](mailto:georgejohnsonoff@gmail.com)
- Phone: +91 90747 94320
- Portfolio: [georgejohnsonoff-business.github.io/Portfolio](https://georgejohnsonoff-business.github.io/Portfolio/)
