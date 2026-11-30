# One Day One Startup (ODOS) 🎙️

> **A student startup interview series by the Entrepreneurship Development Cell (EDC), Coimbatore Institute of Technology (CIT).**

Bring your idea. Our hosts will question it, test it, and help you sharpen it in an online interview. Open to all students of Coimbatore Institute of Technology across every department.

---

## ✨ Features & Architecture

- **Scroll as Playback (Signature Feature):** Bottom-anchored podcast-style mini player where scroll progress reflects episode chapter playback with chapter jumping.
- **Stage Reveal:** Cinematic load sequence with ambient glow, sweeping spotlight beam, staggered headline mask reveals, and audio waveform ignition.
- **Living Waveform:** Audio wave reacts dynamically to pointer hover on desktop and scroll velocity on mobile.
- **Interactive Question Deck:** Swipeable, scroll-snap card deck exploring the 7 core pillars: Problem, Customers, Competitors & Alternatives, Pricing & Model, Marketing, Risk, and Growth.
- **Drawing Timeline:** How it works vertical milestone tracker dynamically draws down as you scroll, lighting up step numbers in sequence.
- **Stage Background Parallax:** Background radial glow layers drift gracefully with scroll progress.
- **Desktop Cursor Spotlight:** Soft radial stage light tracks pointer over the hero section.
- **Theme Switcher:** Light and dark studio themes adhering to system defaults with persistent manual toggle in `localStorage`.
- **Accessibility & Motion First:** Full `@media (prefers-reduced-motion: reduce)` support, zero layout shift, keyboard focusable (`:focus-visible`), and safe-area inset aware (`env(safe-area-inset-top/bottom)`).

---

## 🎨 Design Tokens

- **Headline Typography:** [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) (weight 800)
- **Body Typography:** [Figtree](https://fonts.google.com/specimen/Figtree) (weight 400, 500)
- **Palette (Phase 0 Brief):**
  - **Light:** Surface `#FFFFFF`, Background `#FAF8FF`, Accent `#5B3DF5`, Stage Light `#FFB84D`
  - **Dark:** Surface `#171330`, Background `#0D0A1F`, Accent `#A48BFF`, Stage Light `#FFD58A`

---

## ⚙️ Configuration

All dynamic variables are managed via a single configuration object in `<script>`:

```javascript
const CONFIG = {
  formUrl: "",          // Link to Google Form (when available)
  opensOn: "",          // e.g. "Dec 10, 2026"
  closesOn: "",         // e.g. "Dec 20, 2026"
  contactEmail: "edc@cit.edu.in",
  instagramHandle: "@edc_cit",
  instagramUrl: "https://www.instagram.com/edc_cit/"
};
```

*Note:* When `formUrl` is empty, registration buttons automatically display `"Registration opens soon"`.

---

## 🚀 Deployment

This is a zero-dependency static project and can be deployed in seconds:

### GitHub Pages
1. Go to repository **Settings** &rarr; **Pages**.
2. Select **Source:** `Deploy from a branch` &rarr; Branch: `main` &rarr; `/ (root)`.
3. Click **Save**.

### Vercel / Cloudflare Pages
- Push the repository to GitHub.
- Import the repo into Vercel or Cloudflare Pages.
- Framework Preset: **Other / Static HTML**.
- Output Directory: `./`.

---

## 🏛️ Credits & Attribution

An initiative of the **Entrepreneurship Development Cell (EDC)**, Coimbatore Institute of Technology (CIT), Coimbatore - 641 014.
