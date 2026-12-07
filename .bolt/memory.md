# Project memory

## Product intent & audience

- Astro 5.2.5 static portfolio for an Electronics & Embedded Systems Engineer (embedded systems, IoT, firmware, microcontrollers, PCB design).
- Audience: recruiters/peers browsing on desktop and mobile; should read as a premium hardware-oriented engineering portfolio, not a generic software dev template.
- Six content routes (Home, About, Projects, Skills, Resume, Contact) plus custom 404.

## Brand personality & voice

- Technical depth, hardware orientation, attention to detail, engineering professionalism; restrained and authentic rather than flashy.

## Visual design & UX direction

- **Theme D (target design system):** dark industrial/editorial — charcoal/graphite backgrounds, warm white typography, muted amber "engineering-gold" primary accent, steel-blue secondary, thin borders, smaller radii, mono uppercase section labels, strong hierarchy and intentional whitespace.
- Moderate visual intensity: no glow, neon, gradients, terminal/gaming aesthetics, or unnecessary animations; card hover limited to border color + small lift; drop glow shadows.
- Desktop shell: persistent left profile/sidebar (name, role, vertical nav with active accent bar, socials, copyright); mobile: compact top bar + collapsible menu.
- Old theme used `--navy-*`/`--slate-*`/`--accent` tokens — all references must be replaced (grep-check for stale values).
- Modal/mobile details preserved: `ProjectModal.astro` uses `100vh`→`100dvh` sizing, safe-area insets via `env(safe-area-inset-*)` (viewport-fit=cover set), absolute 34px close button, slide-up animation; focus trap, Escape, backdrop close, scroll locking must remain intact.
- Contact form thank-you animation lacks a reduced-motion guard (known debt to fix in redesign).

## Decisions, constraints & rationale

- Full Theme D redesign of existing site (not new project); phased plan agreed: tokens/global → layout/sidebar/nav → homepage → projects+modal → other pages → responsive/verification.
- **dvh over vh on mobile:** `100vh` includes area behind address bar; `100vh` kept as fallback.
- **Safe-area insets:** applied once per axis (modal body padding-top/bottom, close button top/right).
- Preserve: data structures, routes/404, project modal + architecture diagram (recolor only), GitHub/LinkedIn/email links, resume PDF, Formspree form, canonical/OG metadata, sitemap, robots.txt, domain/Vercel config. No new dependencies; no unrelated refactoring.
- Do not invent project details, hardware photos, GPIO pin assignments, or physical test results; maintain simulation-vs-physically-validated distinction.
- **Lost work:** a prior session's Theme D edits were not on disk (project reverted to original theme); plan covers full implementation from scratch.

## Open questions & assumptions

- Prior redesign loss reason unknown — verify file state before each phase to avoid stale assumptions.
- Build must be run and reported honestly; interactive behavior (modal, Formspree submission, resume download, mobile dvh/safe-area, nav toggle) requires manual browser/physical-device testing — build success alone doesn't validate it.