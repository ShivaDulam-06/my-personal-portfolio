# Project memory

## Product intent & audience

- Astro 5.2.5 static portfolio for an Electronics & Embedded Systems Engineer (embedded systems, IoT, firmware, microcontrollers, PCB design).
- Audience: recruiters/peers on desktop and mobile; should read as a premium hardware-oriented engineering portfolio, not a generic software dev template.
- Six content routes (Home, About, Projects, Skills, Resume, Contact) plus custom 404.

## Brand personality & voice

- Technical depth, hardware orientation, attention to detail, engineering professionalism; restrained and authentic rather than flashy.

## Visual design & UX direction

- **Approved direction:** dark editorial theme with the **navy/slate palette** — reuse existing verified color tokens; only fix actual color inconsistencies.
  - Tokens: `--navy-900 #0d1117` … `--navy-400 #41506b`; `--text-primary #d2d8e0`, `--text-secondary #9ba4b5`, `--text-muted #6b7689`; accent `--accent #7ea0cc`, `--accent-hover #9bb8d8`, `--accent-muted rgba(126,160,204,0.12)`, `--accent-border rgba(126,160,204,0.3)`; `--border rgba(255,255,255,0.06)`, `--bg-card #161b27`, `--bg-card-hover #1c2330`; radii 8px/12px.
- **Slate-blue is the sole primary accent. No gold/amber as general accents** (user explicitly rejected amber); status badge colors are the only exception.
- **Badges (semantic status only):** in-progress gold `rgba(200,170,100,0.12)/#d4b87a`, completed green `rgba(110,180,120,0.12)/#8fcf9a`, coming-soon neutral gray, simulation slate-blue — verify original values rather than inventing.
- **Navigation stays top-positioned** — no left sidebar. Sticky top bar, blurred navy background, logo left / nav right, hamburger hidden on desktop; mobile keeps collapsible hamburger (`aria-expanded`). Footer is a full-width bottom footer.
- Editorial style: mono uppercase section labels, strong hierarchy, single-column layout (`--container-max 960px`), continuous-scroll homepage.
- Moderate visual intensity: no glow, neon, gradients, terminal/gaming aesthetics, unnecessary animations; card hover limited to border color + small lift.
- Modal/mobile details preserved: `ProjectModal.astro` uses `100dvh`, safe-area insets via `env(safe-area-inset-*)` (viewport-fit=cover), 34px close button, slide-up animation; focus trap, Escape, backdrop close, scroll locking intact.
- Contact form thank-you animation lacks a reduced-motion guard (known debt).

## Decisions, constraints & rationale

- **Homepage Featured Projects (approved):** max three curated projects, followed by a prominent "View All Projects" link to `/projects/`. Do not force three — only show projects with genuine work. DAMS (Smart Agriculture Monitoring System) is always featured first, keeping its Completed and Wokwi Simulation badges. Per current data, only DAMS qualifies (STM32 Sensor Node is In Progress but placeholder content; rest are Coming Soon); section grows as entries earn their place. Homepage filters existing `projects` data (DAMS via `featured` flag) — no new data fields. All five entries stay on the Projects page, including In Progress/Coming Soon placeholders. Heading styled as mono uppercase section label; featured cards keep diagram/badges/tags/modal-trigger pattern.
- **State discrepancy (critical):** prior session report claimed an amber/graphite redesign on disk; user's audit says navy/slate. Verify actual file state before implementation.
- **Not a Git repo:** back up current working files (e.g. `.theme-backup/` inside project, excluded from build) before edits; location pending user confirmation.
- Preserve: project data, routes/404, SEO/canonical/OG, sitemap, robots.txt, Formspree behavior, resume PDF, modal interaction logic, GitHub/LinkedIn/email links, domain/Vercel config. No new dependencies; no unrelated refactoring.
- Do not invent project details, hardware photos, GPIO pin assignments, physical test results, images, progress, or completion claims; maintain simulation-vs-physically-validated distinction.
- **Lost work history:** a prior session's Theme D edits were lost/reverted — hence backup and file-state verification requirements.
- **Plan mode active:** no file edits until the complete plan is finalized and user-approved (homepage featured-projects plan is drafted, awaiting approval).

## Open questions & assumptions

- Which palette is actually on disk (amber vs navy) — verify before implementation.
- Backup location `.theme-backup/` — awaiting user confirmation.
- Whether to feature In Progress projects for a fuller section: deferred; user may opt in later with one change.
- Interactive behavior (modal, Formspree, resume download, mobile nav, dvh/safe-area) requires manual browser/device testing; build success alone doesn't validate it.