# Believe Conference — Next.js

Premium scroll-narrative website for Believe Conference, Dallas, August 2027.

Built with:
- **Next.js 14** (App Router)
- **GSAP + ScrollTrigger** — scroll-driven animation
- **Lenis** — inertial smooth scrolling
- **CSS Modules** — scoped, performant styles
- **SVG** — multi-layered glow paths for the journey arc

## Getting started

```bash
npm install
npm run dev
```

Opens at http://localhost:3000

## Build for production

```bash
npm run build
npm start
```

## Deploy to Vercel (the easy way)

1. Create a **new GitHub repository** (clean slate — don't reuse the static-html one)
2. Push this entire folder to that repo:
   ```bash
   git init
   git add .
   git commit -m "initial"
   git remote add origin https://github.com/YOUR_USERNAME/believe-conference-next.git
   git push -u origin main
   ```
3. In Vercel, click **Add New → Project**, pick your new repo, and click **Deploy**.
   Vercel will detect Next.js automatically — no settings needed.
4. Add `believeconferences.com` in **Settings → Domains** of the new project.
   DNS already points to Vercel from the old project, so just transfer the domain across
   (or update DNS records to point to this new project's URL).

## Project structure

```
app/
  layout.tsx        Root layout, fonts, metadata
  page.tsx          Main page composition
  globals.css       Design tokens, base styles
components/
  Nav.tsx           Sticky navigation
  Hero.tsx          Immersive stadium hero with countdown
  Verse.tsx         John 17:21 scripture banner
  JourneyArc.tsx    ⭐ The signature scroll-tracked line
  Manifesto.tsx     "We are not" / "Why we exist"
  Values.tsx        Three core values
  Speakers.tsx      Speaker grid
  FAQ.tsx           Accordion FAQ
  CTA.tsx           Partner / Register section
  Contact.tsx       Contact form
  Footer.tsx        Footer
  SmoothScroll.tsx  Lenis inertial scroll setup
  GrainOverlay.tsx  Film grain overlay
public/
  stadium.jpg       Hero image
```

## The Journey Arc explained

`components/JourneyArc.tsx` is the heart of the site. Four layered SVG paths
(progressively blurred) all draw simultaneously via `stroke-dashoffset` tied to
scroll progress. A "head" point follows the line's leading edge using
`getPointAtLength()` on the path. Milestone cards reveal at scroll thresholds
(18%, 42%, 68%, 92%) with GSAP `back.out` and `expo.out` easings.

The section is 480vh tall, pinned via `position: sticky`, so the user scrolls
through the line drawing for ~4 viewport heights before continuing down the page.

## Customizing

- **Conference dates**: `components/Hero.tsx` line ~25 — update target date
- **Milestone copy**: `components/JourneyArc.tsx` line ~26 — edit MILESTONES array
- **Speakers**: `components/Speakers.tsx` — fill in real names when announced
- **Colors**: `app/globals.css` — `--ember`, `--ember-soft`, etc.

## Accessibility

- Reduced-motion support — Lenis disabled, animations shortened
- All sections have semantic landmarks
- Form fields properly labelled
- Color contrast meets WCAG AA

## Performance

- All animations are GPU-accelerated (`transform`, `opacity`, `filter` only)
- Lenis sync with GSAP ticker — no double-RAF
- Single shared SVG path with `getTotalLength()` — no path recalculation per frame
- Critical fonts preconnected, images optimized via Next.js
