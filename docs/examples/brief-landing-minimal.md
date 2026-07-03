# Redesign Brief — Clean & Minimal

Input for the `planner` agent. This defines the new design language for the landing page
rebuild. The old direction was neo-brutalist. We are leaving that behind. New target:
calm, precise, expensive-feeling. Think Linear, Vercel, Attio, Raycast.

## The one-line intent
"I build systems that think." The site itself should feel like a well-built system:
quiet, confident, nothing decorative, everything intentional. Show don't tell.

## What changes from the old site
- Drop: hard 1px black borders everywhere, box-shadow "offset" hovers, the lime as a
  loud fill, mono type used for body, the ASCII donut as the centerpiece, the pixel mascot,
  the "brutalist" density.
- Keep: dark/light theme, EN/DE i18n, the actual content and sections, PostHog analytics.
- New feel: generous whitespace, soft depth instead of hard edges, one restrained accent,
  motion that is felt not seen.

## Design tokens (replace the old brutalist set)

Light (default):
```
--bg:            #FBFBFA   /* near-white, faint warmth */
--bg-subtle:     #F4F4F2
--surface:       #FFFFFF
--fg:            #1A1A1A
--fg-muted:      #6B6B6B
--border:        rgba(0,0,0,0.07)
--accent:        #4F46E5   /* indigo, used sparingly for one CTA + links */
--accent-soft:   rgba(79,70,229,0.10)
--radius:        12px      /* soft, consistent. NOT zero anymore */
--shadow-sm:     0 1px 2px rgba(0,0,0,0.04), 0 1px 3px rgba(0,0,0,0.06)
--shadow-md:     0 4px 16px rgba(0,0,0,0.06), 0 2px 6px rgba(0,0,0,0.04)
```

Dark:
```
--bg:            #0B0B0C
--bg-subtle:     #111113
--surface:       #161618
--fg:            #EDEDED
--fg-muted:      #8A8A8A
--border:        rgba(255,255,255,0.08)
--accent:        #7C7CFF   /* lighter indigo for contrast */
--accent-soft:   rgba(124,124,255,0.12)
--shadow-sm:     0 1px 2px rgba(0,0,0,0.4)
--shadow-md:     0 8px 30px rgba(0,0,0,0.5)
```

## Typography
- One clean geometric/grotesk sans for everything: **Inter** or **Geist** (300/400/500/600).
- Optional: a single mono (JetBrains Mono / Geist Mono) only for tiny code-ish labels and
  the section eyebrows, small and low-key. No mono body text.
- Type scale (fluid, clamp): eyebrow 12px, body 16px, lead 18px, h3 20px, h2 28px,
  hero 48–72px clamp. Line-height 1.5 body, 1.1 hero. Letter-spacing tight on the hero
  (-0.02em), normal elsewhere.

## Spacing & layout
- 8px base grid. Section vertical padding ~120px desktop, ~72px mobile.
- Max content width 1080px, centered, comfortable side gutters.
- Cards: `--surface`, `--radius`, `--border` hairline, `--shadow-sm`; hover lifts to
  `--shadow-md` and translateY(-2px). No hard offset shadows anymore.

## Motion (restrained)
- Framer Motion, but subtle: fade + 12px rise on scroll-in, 300–400ms, soft easing.
- One tasteful hero moment only (see below). Everything obeys `prefers-reduced-motion`.
- No looping, no parallax circus. Motion should read as "smooth", never "look at me".

## Sections (complete rebuild, same content)
1. **Header** — thin, transparent, blurs on scroll. Logo mark "MR", nav is minimal
   (Work, About, Contact), EN/DE + theme toggle as small icon controls, not chunky sliders.
2. **Hero** — big confident headline "I build systems that think.", one-line sub, two CTAs
   (primary = accent, secondary = ghost). Replace the ASCII donut with ONE quiet ambient
   visual: a soft animated gradient mesh, or a faint dot-grid that subtly reacts to cursor,
   or a minimal generative line. Low contrast, background layer, never competes with text.
3. **Selected Work** — the differentiator. Clean 2-col card grid (1-col mobile), 5 projects
   from the old site (Affiliate Referral Platform, KPI Tracking System, AI Onboarding
   Pipeline, Async AI Middleware, 6FE Course Infra). Each card: year, tags, title, one-line
   outcome, stack row. Quiet, scannable, hover lift.
4. **What I Build** — 3 focus areas (Automation Systems, AI Integration, Full-Stack
   Products) as clean feature blocks with a small line icon each. No shared hard borders.
5. **How I Work** — 4 steps (Diagnose, Design, Build, Iterate) as a light horizontal
   sequence. Progress hint on scroll, subtle.
6. **Journey** — vertical timeline, thin line, small dots, generous spacing. Same content
   as old site (Accenture, LG, TH Aschaffenburg + Asia, 6FE, Raving Fans).
7. **Contact** — calm closing. "I'm open to interesting problems." Email + LinkedIn + GitHub
   as understated links. Location line. Footer: "Manuel Rocholl 2026, built with Next.js".

## Non-negotiables (carry over)
- Light mode default, persists in localStorage, no SSR theme flash.
- EN/DE via next-intl, both locales fully translated, no missing keys.
- Fonts via `next/font`, not CDN link.
- Fully responsive, test at 375px, no horizontal scroll, 44px touch targets.
- Dynamic age from birthday 2001-05-28, never hardcoded.
- Accessible: focus states, aria labels on toggles, alt text, reduced-motion honored.

## Explicit don'ts
- No purple-gradient generic-AI look, no glassmorphism overload, no stock imagery,
  no lorem, no border-radius: 0 brutalism, no loud lime, no ASCII donut, no pixel mascot.
- Accent is one indigo, used for at most one CTA and links. Everything else is grayscale.

## Acceptance = the site feels like Linear could have shipped it, in Manu's voice.
