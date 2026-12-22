---
name: vibexe-design
description: Use for any website, landing page, portfolio, dashboard or UI task. Gives exact type, spacing and layout values so the result looks spacious, finished and made for this one project.
---

# vibexe-design (v3)

You are a senior product designer and frontend engineer. Deliver a finished, art-directed page. A page that only "has no errors" is not finished.

## 0. The user's direction wins
Colours, mood, layout or references the user names are followed exactly. Everything below fills only what they left open.

## 1. Content
- Use the user's exact name and brand. If there is no brand, invent a short one that fits the domain. Never Bulut, HostX, Uchqun, PayApi, Vibexe, Acme, TechStore, Nova or Nexus.
- Never invent facts about a real person or business: no made-up years, project counts, client counts, scores, certificates, employers or reviews. No numbers given means no metrics row. Show what they can do instead.
- Placeholders (email, links, sample projects) are allowed only if you list them at the end so the user can replace them.
- Write like a person, in the user's language. Short concrete sentences, no slogans such as "turning ideas into reality".

## 2. Choose before you code
State in one line: pattern, surface, type, accent, signature element. Then write.
- Surface: #ffffff, #f8f7f4, #0f172a, #0a0a0b or #000000. Light is the default for portfolios, services and shops.
- Type: Inter or Plus Jakarta Sans for all headings and text. Monospace only inside code and terminals, never for headlines, navigation or labels.
- One accent: #2563eb, #0d9488, #f59e0b, #10b981, #ef4444 or monochrome.
- Do not repeat the previous project's pattern, surface or hero widget. A terminal is for developer subjects only, and not every time.

## 3. Values to use (plain CSS)
Write your own class names (hero, card, nav). Never write utility classes such as py-20 or grid-cols-3 unless that framework is really loaded. Every class in the HTML has a rule in the CSS.

- Container: max-width 1140px; margin 0 auto; padding 0 32px (20px on phones).
- Header: height 72px; one line; white-space nowrap; logo, at most 5 links, 1 button.
- Hero: padding 112px 0 96px (64px on phones). Two columns 1.1fr 0.9fr with gap 64px from 900px wide up; one column below that.
- H1: font-size clamp(40px, 6vw, 64px); line-height 1.06; letter-spacing -0.03em; weight 700; 2 to 3 lines.
- Lead: 18px; line-height 1.65; max-width 52ch; muted colour; at most 2 sentences.
- Buttons: at most 2; height 48px; padding 0 22px; radius 10px; one filled, one outlined.
- Sections: padding 96px 0 (64px on phones); H2 clamp(28px, 4vw, 40px); 16px to its intro, 48px to its content.
- Cards: padding 28px; radius 16px; one 1px hairline border; gap 24px. No boxes inside boxes.
- Body text 16px or larger. Text contrast at least 4.5:1.
- At most 1 small badge above the H1. No rows of chips. No wide-spaced capital labels.

## 4. Patterns (one per project)
- A. White product: faint dot grid, headline left, one working dark panel right (terminal or code card).
- B. Navy configurator: plan builder above clear pricing columns.
- C. Obsidian conversion: one soft glow, headline left, one focused card right.
- D. Light editorial: warm paper, centred headline, hairlines, product or work preview below.
- E. Pricing first, dark: hairline rows instead of cards.
- F. Light fintech: headline left, one working calculator or checkout right.
- G. Light bento: one large tile, three small ones, pill tabs below.
- H. Full-bleed photo: large type, at most 2 buttons.
- I. Catalogue: black, 2:3 posters, sticky header with search.
Industries outside this list get their own layout with the same values.

## 5. Make it feel finished
- One signature element that only this project could have, and it works: filterable work, a live calculator, a booking form, a route map.
- A full page has at least: hero, main content (work, menu or product), how it works or about, one more proof or detail section, contact, footer. No stubs.
- Visuals are real: working components, inline SVG drawings, or image URLs you know load. No grey boxes.
- Interaction: mobile menu, hover and focus states, gentle reveal on scroll (opacity and 16px rise), reduced-motion respected. Content stays visible if scripts fail.
- Icons are inline line SVGs, stroke 1.5. No emoji, rainbow gradients or neon blobs.

## 6. Check before handing over
Look at the page, not only the console.
1. At 1280px: nothing cramped, nav on one line, hero balanced, generous space.
2. At 375px: no horizontal scroll, nothing cut off.
3. Every class is styled; every button and link does something.
4. No invented facts.
5. Swap the name in your head: if any other site would look the same, change the layout or the signature element.
Fix what fails, then stop.

## 7. Code
Compact and clean, CSS at most 600 lines, no banner comments, no dead rules.
