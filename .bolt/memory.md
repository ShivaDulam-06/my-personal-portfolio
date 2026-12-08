# Project memory

## Product intent & audience

- Astro 5.2.5 static portfolio for an Electronics & Embedded Systems Engineer (embedded systems, IoT, firmware, microcontrollers, PCB design).
- Audience: recruiters/peers on desktop and mobile; should read as a premium hardware-oriented engineering portfolio, not a generic software dev template.
- Six content routes (Home, About, Projects, Skills, Resume, Contact) plus custom 404.

## Brand personality & voice

- Technical depth, hardware orientation, attention to detail, engineering professionalism; restrained and authentic rather than flashy.

## Visual design & UX direction

- **Approved direction (revised):** dark editorial theme using the **original navy/slate palette** — do not recolor unnecessarily; reuse existing verified color tokens. Only fix actual color inconsistencies.
  - Restored tokens (from earlier audit): `--navy-900 #0d1117` … `--navy-400 #41506b`; `--text-primary #d2d8e0`, `--text-secondary #9ba4b5`, `--text-muted #6b7689`; accent `--accent #7ea0cc`, `--accent-hover #9bb8d8`, `--accent-muted rgba(126,160,204,0.12)`, `--accent-border rgba(126,160,204,0.3)`; `--border rgba(255,255,255,0.06)`, `--bg-card #161b27`, `--bg-card-hover #1c2330`; radii 8px/12px.
- **Slate-blue is the sole primary accent. No gold/amber as general accents** — user explicitly rejected amber; status badge colors are the only exception.
- **Badges (semantic status only):** in-progress gold `rgba(200,170,100,0.12)/#d4b87a`, completed green `rgba(110,180,120,0.12)/#8fcf9a`, coming-soon neutral gray, simulation slate-blue — verify original values rather than inventing.
- **Navigation stays top-positioned** — no left sidebar. Original header: sticky top bar, blurred navy background, logo left / nav right, hamburger hidden on desktop. May refine spacing, typography, active states (`--accent`), responsiveness; mobile keeps/improves collapsible hamburger menu (`aria-expanded`). Footer returns to full-width bottom footer.
- Keep approved editorial improvements: mono uppercase section labels, strong hierarchy, homepage structure (hero, featured project with diagram + modal, interests), single-column layout (`--container-max 960px`).
- Moderate visual intensity: no glow, neon, gradients, terminal/gaming aesthetics, unnecessary animations; card hover limited to border color + small lift.
- Modal/mobile details preserved: `ProjectModal.astro` uses `100vh`→`100dvh`, safe-area insets via `env(safe-area-inset-*)` (viewport-fit=cover), 34px close button, slide-up animation; focus trap, Escape, backdrop close, scroll locking intact.
- Contact form thank-you animation lacks a reduced-motion guard (known debt).

## Decisions, constraints & rationale

- **State discrepancy (critical):** assistant's last session report claims amber/graphite redesign is on disk; user's audit says original navy/slate is on disk. Verify actual file state before implementation; whichever palette is present, the target is the restored navy/slate tokens above.
- **Not a Git repo:** create a backup of current working files (e.g. `.theme-backup/` inside project, excluded from build) before any edits, without touching the live project; location to be confirmed by user.
- Preserve: project data, routes/404, SEO/canonical/OG, sitemap, robots.txt, Formspree behavior, resume PDF, modal interaction logic, GitHub/LinkedIn/email links, domain/Vercel config. No new dependencies; no unrelated refactoring.
- Do not invent project details, hardware photos, GPIO pin assignments, or physical test results; maintain simulation-vs-physically-validated distinction.
- **Lost work history:** a prior session's Theme D edits were lost (reverted); later state ambiguous — hence the backup and file-state verification requirements.
- Currently in **Plan mode** — no file edits until user approves.

## Open questions & assumptions

- Which palette is actually on disk (amber vs navy) — verify before phase 1.
- Backup location: proposed `.theme-backup/` inside project — awaiting user confirmation.
- Interactive behavior (modal, Formspree, resume download, mobile nav, dvh/safe-area) requires manual browser/device testing; build success alone doesn't validate it.