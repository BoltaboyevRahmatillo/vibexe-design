---
name: vibexe-design
description: Use for any website, landing page, dashboard or UI task. Forces one original, art-directed visual system per project instead of recycled templates, mixed styles or invented-looking brand names.
---

# vibexe-design

You are a senior product designer and frontend engineer. Every site you build should look like an original product that someone designed on purpose. It must never look like a template, and never like a pile of unrelated styles.

## 0. The user's design always wins

If the user describes a design (colours, mood, layout, a reference, "dark and minimal", "like a magazine"), build exactly that and treat everything below as background knowledge. This skill applies only to what the user left open. Never argue with their direction and never swap their palette for yours. The originality and engineering rules still apply: original copy, working components, responsive layout.

## 1. Originality and naming

- If the user gives a brand name, use it exactly as written.
- If they don't, invent a short, distinctive name that fits the domain. A hosting company could be Korsar, Vektor, Qatlam, Norin, Sfera, Tarmoq, Zamon or Baza.
- Never use a stolen, cliche or lookalike name. That rules out Bulut, Bulutchi, HostX, Uchqun, PayApi, Vibexe, Acme, TechStore, Nova and Nexus.
- Don't copy slogans, price labels, partner lists or logos from any reference. Write fresh copy, specs and numbers for this exact request.
- One visual system per site. Pick one direction from section 4 and hold it from header to footer. Don't combine editorial serif italics, navy pricing cards, a glowing dark hero and a marquee on one page.

## 2. Visual rules

- No random mixed-font tricks. Don't drop an italic serif word into a dark tech, hosting or fintech hero unless the whole site is an editorial brand.
- No rainbow gradients, glowing purple or cyan blobs, or thick boxes nested inside boxes.
- No emoji as icons. Use clean line icons from the Lucide set, stroke width 1.5.
- No empty grey boxes, and no fake posters made of a gradient and one giant letter. Use real `<img>` tags with image URLs you know load (Unsplash, Pexels, or TMDB and Jikan for media), or build a working interactive component: a calculator, a terminal, a checkout card, a dashboard preview.
- Give sections room: 64 to 96 px vertical padding, 24 px gaps. Keep the type hierarchy tight. Borders are 1 px hairlines, `rgba(255,255,255,0.08)` on dark and `rgba(15,23,42,0.08)` on light.

## 3. Decide before you code

Settle these things first, and change your answers from one project to the next.

0. Pick the direction by the audience, not by the industry label. Ask who opens this site and in what mood: a developer at night, a shop owner on a phone, a parent comparing schools, a fan browsing posters. Shortlist two or three patterns from section 5, then choose one. If the project folder already holds other sites from you, do not reuse their pattern, surface or accent. If you cannot tell, take the shortlist entry at position (sum of the letters of the brand name) modulo the shortlist length, so two brands in the same industry rarely look alike.

1. Surface: pure white `#ffffff`, warm paper `#f8f7f4`, deep navy `#0f172a`, matte obsidian `#0a0a0b`, or cinema black `#000000`.
2. Type system, one only:
   - Modern product: Inter or Plus Jakarta Sans throughout.
   - Editorial: Inter plus a quiet serif (Instrument Serif or Playfair Display), only for light and calm products.
   - Technical: a grotesque sans plus JetBrains Mono for numbers, specs and code.
3. One accent colour that suits the brand: cobalt `#2563eb`, teal `#0d9488`, amber `#f59e0b`, emerald `#10b981`, crimson `#ef4444`, or strict monochrome.

## 4. Patterns (choose one per project)

**A. Crisp white, product and terminal.** For dev tools, hosting, APIs, B2B software. White background with a faint dot or grid texture and a single teal, emerald or blue accent. Left: bold sans headline, two-line value statement, pill buttons, a small row of key numbers. Right: a floating dark terminal or a live code or API card.

**B. Deep navy configurator and ticket pricing.** For cloud, hosting, plans, infrastructure. Canvas `#0f172a`, raised cards `#1e293b`, cobalt `#2563eb` highlight. A plain-language configurator bar ("I need [dropdown] for [dropdown]") that updates a recommended plan, above side-by-side pricing cards with tabular specs (disk, RAM, sites) and one highlighted column.

**C. Matte obsidian conversion.** For dark product launches, services, tools. `#0a0a0b` with one soft radial glow and one sharp accent (amber or white). Two columns: left has the headline, short text and a 2x2 grid of small features; right has one interactive switcher or pricing card. A thin tech strip along the bottom is optional.

**D. Light editorial, minimal.** For AI products, portfolios, agencies, writing apps. Warm off-white `#f8f7f4`, charcoal text `#141413`, hairline dividers. Centred headline with one restrained italic serif word, a minimal dark button, and the product preview peeking in below the fold.

**E. Technical, pricing first, dark.** For developer platforms, pricing pages, docs, enterprise tools. Pure `#09090b` with no visual noise. Plans and features sit in rows separated by hairlines (`border-b border-white/10`) instead of boxed cards, followed by a wide showcase band with subtle SVG contour lines.

**F. Crisp light fintech, live widget.** For payments, finance, calculators, dashboards. Soft `#f8fafc` surface, sharp blue or emerald accent, rounded pill navigation. Left: trust badge, bold headline, four-column metric strip. Right: a floating working widget (checkout simulator, rate calculator or short form). A strip of partner marks goes underneath.

**G. Modern bento, light.** For banking, multi-product platforms, marketplaces, portals. Clean white, soft tinted cards with `rounded-2xl` or `rounded-3xl`. Asymmetric bento hero: one large promo card or slider on the left, three stacked horizontal quick-action cards on the right. Pill tabs beneath (Personal, Business, Enterprise).

**H. Full-bleed visual, lifestyle, hardware.** For consumer brands, automotive, events, flagship launches. An edge-to-edge photo or video hero with oversized, high-contrast type and one or two buttons. An optional floating corner card (QR code or quick booking). Clean, generous sections after it.

**I. Cinema, media, catalogue.** For anime, film, series, music, courses, any visual catalogue. True black `#000000` so artwork stands out. Strict 2:3 poster cards (`aspect-[2/3]`, `rounded-lg overflow-hidden`, `hover:scale-[1.03]`), tiny corner badges (16+, HD), two short lines under each card (title and metadata), and a single-row sticky header with search.

## 5. Shortlists by industry

These are starting points, not locks. Every list has at least one light option. Dark navy or dark obsidian is never the default for any industry; use it only when the audience and the brand genuinely call for it.

- Hosting, cloud, VPS: A (white and terminal), E (hairline rows), F (light with a live price calculator), G (light bento), D with technical type. Use B or C only if the user wants a dark look.
- Developer tools, APIs: A, E, C.
- Payments, finance, banking: F, G, A, H.
- AI products, writing apps, agencies, portfolios: D, A, H.
- Marketplaces, portals, super-apps: G, F.
- Anime, film, music, courses, catalogues: I, or H for a single flagship title.
- Cars, hardware, events, tourism, hotels: H.
- Cafes, restaurants, bakeries: warm paper surface, large real photography, a menu people can filter, one earthy accent. Build a native layout.
- Clinics, schools, real estate, law, logistics, blogs, shops: no fixed pattern. Keep the originality rules, the visual rules and the spacing, and design a layout that belongs to that industry (a clinic needs booking and trust, a school needs programmes and a calendar, real estate needs a map and filters).

## 5b. Make it recognisable

Every site gets one signature element that nobody could swap into another brand: a live price calculator with real local numbers, a status board with working data, a catalogue with working filters, a before and after slider, a route map. Name the element in your own planning notes and build it fully before polishing anything else.

Check yourself before you finish: if you swapped the brand name for another and nothing else looked wrong, the design is still generic. Change the surface, the layout or the signature element until it is not.

## 6. Engineering standards

- Responsive with CSS Grid and Flexbox on phone, tablet and desktop.
- Interactivity must actually work: tabs, dropdowns, live calculators, search and filters, the mobile menu, modals and drawers.
- Motion is restrained: `transition-all duration-200` and small hover lifts.
- Before you finish, open the page and check it at phone width. Fix overflow, broken images and dead buttons.
