# One Day One Startup: Phase 0 design and build brief

For Antigravity or any AI build tool. Prepared with Kathiravan T, Entrepreneurship Development Cell (EDC), Coimbatore Institute of Technology (CIT).

## 1. How to read this brief

Every point is tagged. **Confirmed** came from Kathir or the EDC handoff. **Suggested** is a design proposal that can be changed. **Placeholder** is information not available yet; build it as a config value, never hardcode it. Paste the master prompt in section 12 into the build tool and attach this document plus the preview page file (index.html) as the visual baseline.

## 2. What the page is

**Confirmed**

- One Day One Startup is a student startup interview series by EDC, CIT.
- Open to CIT students only, all departments.
- Interviews are online on Google Meet. The site says only that it is an online interview. Never state the interview duration.
- Registration is through a Google Form (not created yet). The page links to it.
- If registrations exceed the slots, the team selects by interest, content and depth of the idea. If registrations are low, the deadline is extended.
- Interviews are recorded and content from them may be published. This disclosure must be visible near the register button.
- Do not promise 30 days or 30 episodes. Use flexible wording such as a series of startup interviews.
- No public video playback. No Spotify player or links until EDC approves Spotify.
- Do not use cloud imagery or any literal heaven imagery. No floating or rotating 3D objects.

**Placeholder:** registration open and close dates, EDC contact details, EDC and CIT logo files, platform name beyond ODOS.

**Later, not in Phase 0:** the site may grow into an EDC podcast platform where ODOS is Show 1. Keep content in structured data so shows and episodes can be added without a rebuild, but build no multi-show interface now.

## 3. Hard constraints

- **Confirmed:** free hosting, built fast, professional and not slow, mobile first (most students use phones) and polished on laptop.
- **Suggested:** static output with no backend and no database. Host on Vercel, Cloudflare Pages or GitHub Pages free tier.
- Light and dark themes. Follow the system setting by default, with a manual toggle that remembers the choice.
- Performance targets on a mid-range phone: Lighthouse performance 90 or above, largest contentful paint under 2.5 seconds, no layout shift, small JavaScript budget.
- Respect reduced-motion settings and provide a lighter experience on low-power devices.

## 4. Design language (Suggested)

A podcast publication: editorial typography, stage lighting and audio motifs. The feeling is pleasant and quietly wow, entering a polished space, never clouds.

| Role | Light | Dark |
| --- | --- | --- |
| Background | #FAF8FF | #0D0A1F |
| Surface | #FFFFFF | #171330 |
| Text | #17132E | #F4F1FF |
| Muted text | #5D5878 | #AAA5C7 |
| Accent (violet) | #5B3DF5 | #A48BFF |
| Stage light (amber) | #FFB84D | #FFD58A |

- **Type:** Bricolage Grotesque (headlines, weight 800) and Figtree (body). Headline scale from about 3rem on phones up to about 7.5rem on desktop. Body about 17px. Line length under 65 characters. Left aligned.
- **Space:** 8px rhythm, generous section padding (56px on phones, 84px on desktop).
- **Avoid:** identical rounded card grids, all-caps eyebrow labels, one highlighted word in a headline, and a fade-up on every section. Use motion in a few deliberate places.
- EDC and CIT logos appear side by side at equal size in the hero and the footer. Until the logo files arrive, use equal text placeholders.

## 5. Motion and interaction system (Suggested)

Rules: animate only transform and opacity. Use ease-out curves, no bounce or elastic. Pause anything off screen. Keep one motion language across the page.

1. **Stage reveal (once per visit, about 2.5 seconds).** Soft glow fades in, a spotlight beam sweeps across, the headline rises line by line from masks, and the waveform bars light up from left to right.
2. **Living waveform.** The hero waveform reacts to the pointer on desktop (bars near the cursor lift) and to scroll speed on phones.
3. **Scroll as playback (the signature idea).** A slim sticky mini player at the bottom, like a podcast app. Its progress bar fills as the visitor scrolls and it shows the current chapter name: About, What you gain, How it works, Who can apply, Register, Questions. Tapping a chapter jumps to it. It is decorative page progress with no audio, and should not look like a working audio player.
4. **Chapter headings.** Large type revealed through a mask as each chapter enters. Waveform dividers between chapters change amplitude with scroll position.
5. **Stage background.** Two fixed glow layers drift with scroll progress (parallax using one CSS variable).
6. **Question deck (interactive).** A swipeable, scroll-snap row showing the areas the hosts explore: problem, customers, competitors, pricing and business model, marketing, risk, growth. Tap a card to expand a short plain description. Label it as areas explored, not as the exact questions.
7. **How it works timeline.** The vertical line draws as the visitor scrolls and each step lights up as progress passes it.
8. **Register button.** Subtle magnetic hover on desktop. On press, it opens the form in a new tab.
9. **FAQ.** Smooth accordion with a plus icon that rotates.
10. **Desktop only:** soft spotlight that follows the cursor over the hero.

**Performance rules**

- Prefer CSS animation and CSS scroll-driven animation with a fallback. If a library is needed, use one lightweight option (GSAP ScrollTrigger or Motion).
- Smooth-scroll libraries only on non-touch devices.
- Low-power mode (reduced motion, data saver, or low device memory): static glow, no beam, fewer waveform bars, no cursor effects.
- Limit blur filters and will-change usage.

## 6. Page structure

| Section | Content | Layout note |
| --- | --- | --- |
| Header | Name, Register button, theme toggle | Sticky, safe-area aware, 44px touch targets |
| Hero | Title, one-line intro, Register button, EDC and CIT lockup | Full screen on phones, stage reveal |
| About the show | Two short paragraphs | Heading left, text right on desktop |
| What you gain | Five points as a ruled list | No cards |
| Question deck | Areas the hosts explore | Swipe row |
| How it works | Register, Selection, Your interview, Get featured | Vertical timeline |
| Who can apply | One sentence | Short section |
| Register | Button, dates (placeholder), recording and publication disclosure | Highlighted panel |
| Questions (FAQ) | Four items | Accordion |
| Footer | EDC and CIT lockup, initiative line, contact placeholder | Calm, minimal |

Mini player is visible after the hero on every screen size and sits above the phone home indicator.

## 7. Copy (reuse as written)

- **Hero:** One Day One Startup. A student startup interview series by the Entrepreneurship Development Cell, CIT. Bring your idea. Our hosts will question it, test it and help you sharpen it in an online interview.
- **About:** One Day One Startup is a student entrepreneurship interview series organized by EDC of Coimbatore Institute of Technology. Students who have a startup idea, or want to build one, sit down for an individual interview with the show’s hosts. The aim is not to judge or simply promote your idea. Every interview is built so that you leave thinking more clearly about what you are building.
- **What you gain:** a critical look at your idea, including weak points and opportunities; a clearer view of customers, competitors and alternatives; practical questions on pricing, marketing, risk and growth; ideas to improve and scale; questions that are constructive and never meant to embarrass you.
- **How it works:** Register (fill in the form with your details and idea). Selection (every submission is reviewed; if applications exceed the slots, selection is based on interest, content and depth of the idea). Your interview (questions are prepared around your idea and you meet the hosts online on Google Meet). Get featured (your interview may be shared as written articles and posters, and as audio where approved).
- **Who can apply:** Open to all students of Coimbatore Institute of Technology, from every department.
- **Disclosure:** By registering, you acknowledge that your interview will be recorded and that content from it may be published.
- **FAQ:** Who can apply. How are participants chosen. What will the hosts ask. Will my interview be recorded.
- **Before the form link exists:** the button reads Registration opens soon.

## 8. Configuration (single file)

formUrl, opensOn, closesOn, contact email, contact social links, EDC logo, CIT logo, theme defaults. If formUrl is empty, buttons show Registration opens soon. If dates are empty, the dates line is hidden.

## 9. Accessibility

Visible keyboard focus, text contrast of at least 4.5 to 1 in both themes, tap targets of at least 44px, semantic landmarks and headings, accordion and toggle operable by keyboard, reduced motion honoured, no content hidden behind animation, no horizontal page scroll at any width from 360px.

## 10. Suggested stack

Astro or Next.js with static export, TypeScript, Tailwind CSS, content in typed config files. Deploy on a free tier with a free subdomain first. QR code generated after the final URL exists. Registration is the existing Google Form; no custom registration system.

## 11. Acceptance checklist

- Looks and feels right on a 360px phone and a 1440px laptop.
- Dark and light both polished; toggle works and is remembered.
- Stage reveal, living waveform, mini player progress, timeline draw and question deck all work and do not stutter on a mid-range phone.
- Reduced motion and low-power modes tested.
- No interview duration, no Spotify, no video, no cloud imagery, no 30-day promise.
- Disclosure visible next to the register button.
- Performance targets in section 3 met.

## 12. Master prompt for the build tool

```
Build a static, mobile-first, production-quality landing page for One Day One Startup, a student startup interview series by the Entrepreneurship Development Cell (EDC), Coimbatore Institute of Technology. Follow the attached design and build brief exactly. Use the attached index.html as the visual and copy baseline and upgrade it with the motion and interaction system in section 5: stage reveal, living waveform, scroll-as-playback mini player with chapter names, chapter heading reveals, scroll-driven background glow, swipeable question deck, drawing timeline, magnetic register button and accordion FAQ. Podcast-publication feel, no clouds, no literal heaven imagery, no floating or rotating objects. Animate only transform and opacity, respect prefers-reduced-motion, add a low-power fallback. Light and dark themes follow the system with a remembered toggle. Keep dates, form URL, contacts and logos in one config file with graceful empty states. Never mention interview duration, Spotify or public video. Target Lighthouse mobile performance 90 or above. Output a project that deploys on Vercel or Cloudflare Pages free tier, plus short deploy steps.
```
