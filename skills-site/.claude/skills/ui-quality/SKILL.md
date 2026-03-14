---
name: ui-quality
description: Enforce high UI quality and prevent AI slop patterns when building any frontend page, component, or website. Use this skill whenever writing or reviewing HTML, CSS, or frontend code — especially when building a website, landing page, hero section, nav bar, or any visual UI. This skill should trigger any time a frontend interface is being created or modified.
---

# UI Quality Guardrail

This skill exists to prevent generic, forgettable "AI slop" aesthetics and enforce deliberate, human-feeling design. It applies whenever frontend code is being written or reviewed.

## Before You Write a Single Line of CSS

Commit to a design direction. Ask:
- What is the **tone**? (sharp/editorial, warm/organic, technical/utilitarian, playful, luxury?)
- Who is the **audience**? (AI club members, students, general public?)
- What should someone **remember** about this page 10 minutes after leaving?

Without answers to these, the result will be generic. Pick a direction and execute it with conviction.

## Anti-Patterns to Actively Avoid

These are signals that a page was generated carelessly. Avoid all of them:

### Visual / Aesthetic Slop
- **Purple-gradient-on-white** hero sections — the most overused AI-generated palette
- **Inter, Roboto, Arial, or system-ui** as the only fonts — pick something with character
- **Space Grotesk + teal/violet** — another extremely overused combo
- Symmetric, evenly-spaced card grids with no hierarchy variation
- Hero sections with: big centered headline + subtext + two CTA buttons + stock gradient background
- Fake "glassmorphism" that adds blur but no actual depth or purpose
- "Gradient mesh" backgrounds used indiscriminately on every element

### Interaction / Animation Slop
- **Scroll animations on every element** — NN/g research shows scroll-triggered text animations delay users and erode patience; use sparingly on secondary/supporting content only, never on primary text
- Staggered fade-ins on every list item, card, and heading — becomes repetitive noise
- **Auto-rotating carousels** — users can't control them, they're inaccessible, and conversion data consistently shows they underperform static alternatives
- Parallax on everything — pick one element where it creates genuine depth, not all of them
- Looping video/gif backgrounds that add no meaning and kill performance

### Layout / Structure Slop
- **Infinite scroll** without pagination fallback — breaks browser back button, hammers memory
- False bottoms — visual cues that suggest page end when content continues
- Mystery meat navigation — icon-only nav without labels (mobile hamburger is fine, but desktop nav should be legible)
- Full-viewport hero with zero content visible above the fold (outside of portfolios/art sites where that's intentional)
- Horizontal scroll on desktop without strong intentional justification

### Copy / UX Slop
- Confirm shaming ("No thanks, I hate saving money")
- Pop-ups that fire within 2 seconds of page load
- Cookie banners that obscure the entire page
- GDPR banners with dark patterns (accept is easy, decline requires 4 clicks)

### Copy / Voice Slop
These are the clearest signals that copy was written by AI for a generic audience:
- **Vague mission soup**: "We empower individuals to leverage cutting-edge solutions" — says nothing, sounds like everyone
- **Future-of-X clichés**: "Explore the future of AI", "Join us on our journey", "Transforming the way you…" — instant trust drain
- **Benefit-free feature lists**: "Robust. Scalable. Innovative." — adjectives with no proof or specificity
- **Fake urgency**: "Don't miss out", "Limited spots available" when nothing is actually limited
- **Corporate CTA copy on casual/community sites**: "Get Started Today", "Unlock Your Potential" — mismatched register
- **Placeholder energy**: generic section headings like "Our Mission", "What We Do", "About Us" with no personality underneath

## What Good Looks Like

### Typography
- Pair a **distinctive display font** (for headings) with a **readable body font** — they should create contrast, not compete
- Set a clear size scale: massive headline → medium subhead → comfortable body → small labels
- Don't be afraid of large, confident type — small fonts everywhere is timid
- Line height: 1.4–1.6 for body, 1.0–1.2 for display headlines
- **Match font personality to audience and context** — "distinctive" does not mean futuristic or geometric by default. Calibrate to the tone established in the design direction step:
  - Warm, approachable contexts (student clubs, community orgs, consumer apps): humanist sans-serifs or warm serifs — e.g., Plus Jakarta Sans, Outfit, Fraunces, Lora
  - Editorial or journalistic: serif display — e.g., Playfair Display, Libre Baskerville, Source Serif 4
  - Technical / precision tools: geometric or grotesque sans — e.g., DM Sans, Geist, IBM Plex Sans
  - Geometric/futuristic display fonts (Syne, Orbitron, Exo) signal sci-fi or tech-brand contexts — **do not use them on warm, community, or casual sites**

### Color
- Dominant color + sharp accent beats a rainbow of evenly-balanced pastels
- Use CSS custom properties (`--color-primary`, `--color-surface`, `--color-accent`) from day one
- Dark backgrounds are fine — just ensure contrast ratios pass WCAG AA (4.5:1 for body text)
- Limit the palette: 2–3 hues plus neutrals

### Motion
- One well-orchestrated **page load** (staggered reveals with `animation-delay`) creates more delight than scattered micro-interactions everywhere
- Hover states should be quick (150–200ms), not theatrical
- Scroll animations: fine on one or two supporting elements; not on headlines or primary content
- Always respect `prefers-reduced-motion` — wrap animations in a media query

### Layout
- Break the grid intentionally in at least one place — overlapping elements, diagonal crops, or asymmetric columns signal human design intent
- Use generous negative space OR controlled density — avoid the muddy middle
- Mobile-first: design the small screen layout first, then expand

### Copy
- Write copy **for the actual audience**, not a hypothetical general public. A student club sounds different from a SaaS startup — use the vocabulary, register, and energy that fits the context.
- **Be specific over impressive**: "We built a RAG pipeline on SDSU course syllabi" beats "We build innovative AI-powered tools". Specificity signals credibility.
- **CTAs should say what happens next**, not just cheerlead: "Join our Discord" > "Get Involved Today"; "See what we built" > "Explore Our Work"
- **Headlines should have a point of view**: "Build cool things with AI." is more memorable than "Welcome to the SDSU AI Club"
- **Match the energy of the community**: casual + curious for a club, precise + confident for a dev tool, warm + direct for a nonprofit

### Performance
- No jQuery, Moment.js, or Lodash for things the browser does natively in 2025
- Images: use `<img loading="lazy">`, provide `width`/`height` to prevent layout shift
- Inline critical CSS; defer non-critical styles
- Target < 100kb of JS for a marketing/informational page

## Checklist Before Declaring Done

Run through this before calling any UI complete:

- [ ] Could I describe the design direction in one sentence? (If not, it has no identity)
- [ ] Does the font choice feel intentional, not default?
- [ ] Is there a clear visual hierarchy — one dominant thing per section?
- [ ] Did I avoid every anti-pattern listed above?
- [ ] Do scroll animations exist on < 3 elements total on the page?
- [ ] Does it pass `prefers-reduced-motion`?
- [ ] Is the color contrast ratio at least 4.5:1 for text?
- [ ] Does it look good on a 375px mobile viewport?
- [ ] Is it under a reasonable JS payload for the page type?
- [ ] Would someone describe this as "designed" rather than "generated"?
- [ ] Does every headline have a point of view, not just a label?
- [ ] Is there a single piece of copy that could only have been written for *this* site and audience?
- [ ] Are CTAs specific about what happens next, not just cheerleading?
