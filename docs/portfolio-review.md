# Portfolio review and improvement plan

_December 2026. Reviewed: this repo's source, the live site (gaurav-fun.vercel.app) at iPhone and 1440px widths, the résumé PDF, a production build and the public GitHub profile._

## Verdict

The work itself is much stronger than in most portfolios from engineers with two years of experience: real systems (offline sync, access control, a platform, a design system), real numbers, and project pages already laid out as problem → what I built → impact. **The way it's presented is what holds it back.** Three problems:

1. **The first screen shows a Pokémon theme, not my skills.** My role, and the one sentence that says what I do, are set in a 9–10px pixel font. On a phone, the whole first screen of the live site is the sprite.
2. **Nothing can be checked.** All nine case studies are private work with no screenshots, diagrams or code. Where a hiring manager would go to check (GitHub, the side projects, this repo), the material is weak.
3. **The site goes against my own claims.** I claim code splitting, testing and accessibility. The site ships one 184 KB (gzipped) bundle, has no tests and fails colour contrast in about 20 places.

Fixing those moves the portfolio from "interesting but hard to judge" to "clearly strong."

## Strengths to keep

- **Substance.** A hybrid logical clock with a transactional outbox, a sync test harness that simulates satellite networks, RBAC (role-based access control) with a privilege ceiling, moving auth tokens to httpOnly cookies, and a CRA → Vite migration with before/after numbers. These are stories that win interviews at this level.
- **Project pages** in `src/pages/ProjectPage.tsx` look clean and professional on desktop.
- **The résumé PDF is good:** one page, readable by applicant-tracking software, and each bullet leads with a number.
- **Quality details:** focus moves to the heading on page change, reduced-motion settings are respected everywhere, the theme is set before the first paint, and content lives in `src/data/site.ts`. Work happens in pull requests with clear commit messages.
- **Personality.** The site is memorable. The problem is where the theme sits, not that it exists.

---

## Critical (do before the next application)

### C1. The portfolio repo links to someone else's site
The "website" field of `gauravBangade/Gaurav` is `gauravfun.vercel.app` (no hyphen). It currently serves "ARCADE100 — 100 Instant-Play Browser Games". Set the correct URL and add a description and topics. Five minutes.

### C2. The GitHub profile undermines the site
The hero, the footer and the résumé all link to it. A recruiter finds:
- no bio, no pinned repos and no profile README;
- 9 public repos, mostly 2023–24 learning repos with no descriptions (`HTML`, `lyrics`, `data-science`) plus 2 forks;
- 55 public contributions this year.

InquireAI and Artisan Studio, listed on the site and the résumé, aren't among the public repos.

- **Fix:** write a 3-line profile README, pin the strongest repos, archive the learning repos, and either publish those two side projects or remove them.

### C3. Rebuild the hero so it can be scanned in 6 seconds
In `src/components/site/TrainerCardHero.tsx`, the role, company and focus appear under the labels "Class / Guild / Region / Quests / Skill dex / Play time". The value proposition (`profile.intro`) sits in the pixel-font dialog box.

- **Fix:** a plain-type hero above the fold: name, role, years of experience, one sentence, three proof points and two buttons (example below).
- Move the trainer card underneath, or to the Party page.
- The uncommitted holo-cards change that fixes the phone layout goes in the right direction, but the text is still hard to read.

### C4. Say what I'm looking for
Neither the site nor the résumé gives a target role, remote or relocation preference, or notice period. Indian recruiters screen on notice period first. Add one line to the hero and to the contact page.

### C5. Make the claims believable
- CVMS says "Founder, architect and main author". The partner portal says "Founded the backend and frontend" for a project with only a handful of merged PRs.
- There's no team context anywhere: how big the team was, who reviewed the work, or what others built.
- When one claim reads as inflated, readers discount all the others.
- **Fix:** use "Architect & lead engineer", add team size and personal scope to every project, and say what is actually shipped for work still in development.
- Make the numbers match: the meta description in `index.html` says "~1,180 PRs across 15+ repos" while the site says "960+".

## High impact

### H1. Add something visual to every case study
No page shows UI I built, and for frontend roles that is the biggest gap. Options, from safest to riskiest under an NDA:
- Architecture diagrams drawn from scratch: CVMS module layers, the ship ⇄ shore sync flow, the privilege ceiling. No company code, and they say a lot.
- Screenshots with demo data, cleared in writing by my manager.
- A 60–90 second screen recording of the Voyage Estimator or the helpdesk.
- Short code excerpts written fresh for the site, such as a 40-line HLC.

These also fill the empty right-hand column on project pages at desktop width.

### H2. Restructure the Work page
Nine pages for one job reads as one job sliced nine ways, and they overlap: Vite migration, Code quality and Access control are all cross-cutting, and the experience highlights repeat the project blurbs.

- **Four deep case studies:**
  - CVMS, with the partner portal folded in as proof the platform works for a second product
  - Ecosail Global & helpdesk
  - Ensign
  - "Ecosailer: frontend at scale", merging Code quality, the Vite migration and the `any` removal
- **Shorter entries:** Voyage Estimator and Access control.
- Make the previous/next links follow the Work page grouping; today they follow the order of the `projects` array.

### H3. Write each case study around decisions, not feature lists
Add these sections: _My role & team · Constraints · Key decisions and what I rejected · Results · What I'd do differently_. In the code, that means new `team`, `decisions`, `lessons` and `media` fields on `Project`. Hiring managers judge seniority from trade-offs.

### H4. Replace volume numbers with outcome numbers
See [Volume → outcome](#volume--outcome).

### H5. Make this repo show the skills I claim
- **Lazy-load `/json-toolkit` and `/party`.** `src/App.tsx` imports JsonToolkit directly and there's no `React.lazy` anywhere. Every visitor downloads React Flow and the Pokémon move effects in one 552 KB chunk (184 KB gzipped), while the project pages claim code splitting.
- **Add tests and CI.** Vitest tests for `jsonToGraph` and `fillRows`, a Playwright smoke test with an axe accessibility check, and GitHub Actions running lint, typecheck, tests and a Lighthouse budget.
- **Prerender each route with its own title and link preview.** Today, `/work/cvms` shared on LinkedIn previews as the home page.
- **Write a short "How this site is built" page.** Cover the animation loop, setting the theme before first paint, focus management and reduced motion. This turns the Pokémon layer from a liability into evidence.

### H6. Fix the accessibility failures
A frontend reviewer running axe finds these in seconds.
- **Contrast** (light theme, on the page background; AA needs 4.5:1):

  | Token | Contrast |
  | --- | --- |
  | `text-ink/45` | 2.9:1 |
  | `text-ink/50` | 3.35:1 |
  | `text-ink/55` | 3.9:1 |
  | `text-ink/60` | 4.57:1 (passes, barely) |
  | `text-ink/65` | 5.4:1 |

  These are used in about 20 places: metric labels, the tech-stack lines on cards, `PIXEL_LABEL`. Make `/65` the lightest muted text.
- **The skills marquee scrolls on a 40-second loop with no way to pause it.** WCAG 2.2.2 requires a pause for anything that moves on its own for more than 5 seconds. A static grid is also easier to scan.
- **7–8px pixel-font labels** ("When", "My part", "Built with", status tags) should be at least 11px, or set in Inter.

### H7. Take the theme out of the navigation and the first load
- Move **Party** out of the main navigation (today it's one of four links, level with Work and Resume) into the footer.
- **Drop the Pokéball intro.** It covers the page for about 1.8 seconds on a first visit.
- **Use a clean link-preview image.** The current one is the trainer card, and the description ends "Also: Pokémon."
- **Buy a custom domain** (around $12 a year) instead of `gaurav-fun.vercel.app`, which is printed in the résumé header.
- **Hold off on the holo-tilt work.** Tilting text-heavy cards makes them harder to read. If kept, use it on the hero only.

### H8. Position for frontend roles
- For frontend applications, the résumé headline should read "Frontend Engineer, React & TypeScript"; keep the full-stack version for other roles.
- The skills carousel lists **TanStack Start** third, but no project and nothing in the résumé backs it up, and an interviewer will ask.
- Swap Git, Python and LangChain out of the featured skills for Accessibility, Playwright/Testing Library and Design systems.
- The bottom quarter of the résumé page is empty. Use it for "Selected public work" once there is some.

## Nice to have

- **JSON Toolkit:** turn it into a short case study. Parse in a Web Worker, handle 10 MB files and lift the 350-node cap. This kind of tool is common (JSON Crack already exists), so stand out on performance.
- **Ecosailer and Ecosail Global** pages have no problem statement, and their impact sections are thin.
- **README** says no products are named, which is out of date.
- **A recommendation quote** from a lead or manager.
- **One public write-up,** e.g. "Testing offline sync under 10 simulated satellite networks."

---

## Project by project

- **CVMS** is the flagship.
  - Drop "Founder" and state what's shipped: "foundation merged; partner portal runs on it".
  - Add the sync-flow and module-layer diagrams, plus a decisions section.
  - Open the impact section with the sync test harness, which is unique.
  - Replace "~8,000 lines of docs" with what those docs achieved.
- **Ecosail Global & Helpdesk** is the best purely frontend story, and it's buried last.
  - Promote it and add a problem section.
  - Explain how real-time updates work (WebSocket → Redis → Channels → TanStack Query cache invalidation).
  - The fix for stale JS chunks after a deploy is a detail that reads as senior; expand it into a short story.
- **Ensign** is shown rather than explained.
  - Show how the tokens are layered (primitive → semantic → component) and how dark mode works.
  - Add light/dark screenshots, and explain how use is enforced (lint rules) and how it's distributed.
  - "26 sections" is a volume number.
- **Ecosailer** has the most production scale but the weakest page.
  - There's no problem or impact section and no scale figures (vessels, tenants, users).
  - Pick two features and go deep, for example the speed–power curve dashboard and the responsive reporting wizards.
- **Voyage Estimator:** say who uses it and what decision it supports.
  - Turn "55 tests" into what they check, e.g. "formula chain checked against [N] reference cases".
  - Give one concrete "data, not a deploy" example.
- **Access control:** draw the privilege ceiling as a diagram.
  - "71 permission keys" means nothing to a reader; show a before/after instead.
- **CRA → Vite and Code quality:** merge both into the Ecosailer case study.
  - Give absolute numbers (build [X]s → [Y]s).
  - The ESLint ratchet behind the `any` removal is a strong story; expand it.
- **Partner portal:** merge it into CVMS.
- **InquireAI and Artisan Studio:** without links they can't be checked and read like tutorial projects. Publish them or drop them.

## Skills gaps for frontend roles

1. **Next.js, SSR or React Server Components.** None appears anywhere, and they show up in a large share of React job listings.
2. **Frontend testing.** Vitest, Playwright, Testing Library and MSW are claimed, but there are no public tests.
3. **Web performance.** Beyond "60 fps" and build speed, there's nothing on Core Web Vitals, bundle analysis, virtualization or profiling.
4. **Accessibility.** Done well but never claimed. Claim it once H6 is fixed.
5. **Design-system tooling:** Storybook, visual regression testing, a versioned package.

## New projects (pick 1–2)

1. **An offline-sync lab (highest value).** Built from scratch with no company code, and public.
   - Two browser "nodes" (ship and shore), each with its own IndexedDB.
   - A network panel for latency, packet loss, partitions and clock skew.
   - An outbox and a hybrid logical clock, with live convergence checks.

   This turns the most impressive private claim into something anyone can click, and nobody else's portfolio has one.
2. **A public emissions explorer in Next.js.** EMSA publishes EU MRV emissions data publicly. Ship lookup, a CII calculator and fleet charts, with a statically generated page per ship.
   - Covers SSR, data visualisation, performance and domain knowledge.
   - Check the employment contract for a non-compete clause first.
3. **Alternative to #2:** a small open-source design system with Storybook, axe tests and Playwright visual tests, published to npm.

More CRUD apps won't help at this level.

## Volume → outcome

| Now | Measure | Rewrite as |
| --- | --- | --- |
| 960+ merged PRs | Scale: vessels, fleets, reports per day | "Frontend for a SaaS used on [N] vessels across [M] fleets" |
| 10× fewer polling requests | Requests/min before and after; what changed | "[X] → [Y] requests/min per session by [what changed]" |
| ~3× faster builds | CI logs | "Production build [X]s → [Y]s; dev start [A]s → [B]s" |
| ~8,000 lines of docs | Who used them | "Onboarded [N] Django developers to NestJS; first PRs within [X] weeks" |
| 26 sections, 2 themes | Adoption | "Dark mode across [N] screens with no per-screen CSS" |
| 71 permission keys | Before/after | "[N] endpoints moved from implicit to explicit permissions; no role drift between installations" |

Where a number isn't available, use an honest qualitative outcome ("support tickets about X stopped").

## Examples

### Hero (replaces the pixel card above the fold)

> **Gaurav Bangade**
> Frontend-focused Software Engineer · React & TypeScript · 2 years
> I build React apps that ship crews use over satellite links, and the platform and design system other engineers build on.
> Offline sync tested under 10 simulated networks · Design system adopted by 2 products · Zero `any` types in a production codebase
> **[See my work]  [Résumé PDF]**
> Open to frontend roles · Pune or remote · [notice period]

### Card blurb

- **Before:** "A plugin-based, offline-first ship–shore platform — sync tested row by row under simulated satellite outages."
- **After:** "The platform Ecosail's next products are built on. Ships keep working offline at sea and sync with shore when the link returns. I designed it and built the sync layer."

### Bullet

- **Before:** "Cut polling traffic 10×."
- **After:** "Cut polling traffic 10× ([X] → [Y] requests/min per open session) by [what changed] on [N] screens."

### Case-study outline (CVMS)

> **CVMS: offline-first ship–shore platform**
> _Architect & lead engineer · Aug 2026–now · team of [N] · Foundation merged; partner portal runs on it_
>
> **Context** (2 sentences): separate Django apps, and vessels offline for [hours/days].
>
> **Constraints:** satellite links with [latency/cost]; ship clocks hours off; a Django team new to Node.
>
> **Key decisions:**
> - _Modular monolith, not microservices._ One team and one deploy per vessel node; boundaries enforced by lint instead of network calls. Trade-off: [what was given up].
> - _Outbox as a database trigger, not dual writes._ A change and its sync event commit together, so a crash can't lose one. Cost: logic lives in SQL.
> - _Hybrid logical clock, not wall-clock time._ Keeps causal order without trusting ship clocks. Considered [CRDTs / vector clocks]; rejected because [reason].
>
> **How I made it testable:** the sync test harness, with a diagram and one scenario's result.
>
> **Results:** [convergence under N profiles, adoption, onboarding time]
>
> **What I'd do differently:** [one honest lesson]

## Suggested order

1. **Days 1–2:** C1–C5, plus the contrast fixes in H6 and the navigation, intro and preview changes in H7. Mostly settings and copy.
2. **Weeks 1–3:** H1–H4 for the four flagship case studies. Ask the manager for scale numbers and for permission to share screenshots.
3. **Week 3:** H5 (lazy routes, tests, CI, prerendering).
4. **Weeks 4–8:** new project #1.
