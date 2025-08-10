# basedandbankrupt.com — Landing Page Concepts (Hero + Features only)

Context: Waitlist-based landing page to validate the idea. Scope limited to two sections:
- Hero (headline, subhead, primary CTA, optional secondary CTA)
- Features (3–6 value props) 

Primary messaging: A playful but sincere place where underfunded founders list micro-needs (the shopping list) for their projects, and everyday backers fund specific items for rewards/badges. Not “serious venture investing” — more like a fun, guilt-free dopamine back.

Global requirements for every variation:
- Clear headline that explains the concept in one line.
- Subheadline that explains how it works in two lines max.
- Primary CTA: “Join the Waitlist.” Secondary CTA (optional): “See Example Projects.”
- Features section: 3–5 concise bullets with micro-copy.
- Shopping-list motif appears somewhere (icon, graphic, or copy).
- Accessibility: AA contrast minimum, keyboard focus visible, semantic HTML.
- Performance: Inline critical CSS for above-the-fold hero, defer the rest.
- Analytics: Basic pageview + CTA click tracking ready to wire later.

Implementation defaults (unless variation says otherwise):
- Tech: Lightweight static HTML + Tailwind CSS + Alpine.js (or no JS if possible)
- Fonts: Use free Google Fonts (self-host later if needed)
- Icons: Tabler or Phosphor
- Illustrations: SVGs (simple, inline)

---

## 1) Bare-bones Brutalist
- Vibe: Loud, utilitarian, honest. Big type, thick borders, no gradients.
- Colors: #000000, #FFFFFF, Accent #FFE500
- Fonts: Inter (sans), Space Mono (for accents)
- Hero layout: Left-aligned huge H1, chunky CTA button; right side minimal “shopping list” card mock (3 items with checkboxes).
- Hero copy:
  - Headline: “Fund tiny needs. Save scrappy projects.”
  - Subhead: “Founders post a shopping list. You back an item. They ship. You collect badges.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Micro-backing: “Back a concrete item — hosting, icons, coffee.”
  - Transparent roadmaps: “See exactly what your dollars unlock.”
  - Playful rewards: “Earn badges, climb the board, flex your taste.”
  - Zero-pressure: “Not an investment account. Just a guilty pleasure.”
- Visuals: Thick 1–2px black borders, all-caps labels.
- Motion: None or subtle hover scale.
- A11y: Focus ring in #FFE500, large type.
- Build notes: Pure HTML + Tailwind; one SVG checklist card.
- Assets needed: 1 SVG checklist mock, 4 simple icons.

## 2) Soft Pastel Minimal
- Vibe: Calm, friendly, optimistic.
- Colors: #FAF7F5, #222222, Accents #FFC2D1, #B5EAEA
- Fonts: Sora (headings), Nunito Sans (body)
- Hero layout: Centered with soft card behind CTAs; gentle blob shape behind headline.
- Hero copy:
  - Headline: “Back the last mile.”
  - Subhead: “Some projects just need a little push. Pick an item, cheer a founder on.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Pick items you love
  - Track progress in real-time
  - Earn pastel badges
- Visuals: Organic blob SVG, pastel badges grid in features.
- Motion: Slow blob float.
- Build notes: Tailwind + small CSS keyframes.
- Assets: Blob SVG, 3 badge SVGs.

## 3) Neon Cyberpunk
- Vibe: Night-owl, indie hacker energy.
- Colors: #0B0B10, #12F7D6, #F806CC, #F9F871
- Fonts: JetBrains Mono (headings), Inter (body)
- Hero layout: Dark background, neon glow headline, terminal-style shopping list card.
- Hero copy:
  - Headline: “Micro-fuel for midnight builds.”
  - Subhead: “Donate to specific project needs — domains, icons, deploys. Collect neon cred.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Itemized support
  - Public changelogs
  - Neon badge tiers
  - Community picks
- Visuals: Glowing borders, terminal prompt caret.
- Motion: Neon pulse on hover.
- Build notes: Text-shadow for glow; prefers-reduced-motion fallback.
- Assets: 4 neon icons.

## 4) Newspaper Monochrome
- Vibe: Editorial, credible, tongue-in-cheek.
- Colors: #111111, #F5F5F5, #9E9E9E
- Fonts: Libre Baskerville (headings), Source Sans 3 (body)
- Hero layout: Left column “front page” headline; right column pull-quote style subcopy with CTA.
- Hero copy:
  - Headline: “Patrons of the Almost-Finished.”
  - Subhead: “Back the exact things scrappy founders need — no mystery funds.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Itemized transparency
  - Credible receipts
  - Public acknowledgments
- Visuals: Halftone dot texture, rules, column lines.
- Motion: None.
- Build notes: CSS columns for features; print-like feel.
- Assets: Halftone SVG.

## 5) Playful Sticker Sheet
- Vibe: Fun, quirky, friendly.
- Colors: #FFFFFF, #333333, Stickers: #FF6B6B, #FFD166, #4ECDC4, #A4B0F5
- Fonts: Poppins (headings), Karla (body)
- Hero layout: Sticker illustrations around headline; CTA as pill button.
- Hero copy:
  - Headline: “Sponsor the small stuff.”
  - Subhead: “Add a domain here, a logo there. Watch projects come alive.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Pick-list funding
  - Cute badges
  - Updates feed
  - Creator shoutouts
- Visuals: Sticker-like SVGs with white stroke.
- Motion: Gentle wiggle on hover.
- Build notes: SVG outlines, shadow for sticker lift.
- Assets: 6 sticker SVGs.

## 6) Premium Minimal (Gold Accents)
- Vibe: Luxe but understated.
- Colors: #0E0E10, #FFFFFF, Accent #C9A227
- Fonts: Playfair Display (H1), Inter (body)
- Hero layout: Huge serif headline, thin divider, small supporting copy.
- Hero copy:
  - Headline: “Back brilliance, one line item at a time.”
  - Subhead: “A tasteful way to keep the coolest projects alive.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Curated projects
  - Elegant rewards
  - Zero overwhelm
- Visuals: Thin hairlines, gold micro-accents.
- Motion: Micro hover underline animations.
- Build notes: High-contrast; careful with gold contrast.
- Assets: Minimal icons in gold.

## 7) Cozy Hand-Drawn
- Vibe: Warm, human, sketchbook.
- Colors: #FFF7E9, #2D2A26, Accents #FF9F1C, #2EC4B6
- Fonts: DM Serif Display (H1), Work Sans (body)
- Hero layout: Hand-drawn checklist doodle next to headline; CTA inside a rough-outline button.
- Hero copy:
  - Headline: “Help ship the last 10%.”
  - Subhead: “Founders share what they need. You pick the pieces you want to fund.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Doodle badges
  - Progress sketches
  - Honest updates
  - Small asks, big vibes
- Visuals: SVG hand-drawn lines, rough underline.
- Motion: Slight jitter effect on hover.
- Build notes: SVG paths with stroke-dasharray animation.
- Assets: Hand-drawn icon set.

## 8) Glassmorphism Frosted
- Vibe: Modern, airy.
- Colors: Gradient bg (blue/purple): #0EA5E9 → #7C3AED; Frost cards #FFFFFF with 20% opacity
- Fonts: Urbanist (H1), Inter (body)
- Hero layout: Large gradient background, frosted glass hero card with CTA.
- Hero copy:
  - Headline: “A clear path to launch.”
  - Subhead: “Back specific needs, not vague promises.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Transparent lists
  - Track fulfillment
  - Badge gallery
- Visuals: Blurred glass cards for features.
- Motion: Parallax shine on cards.
- Build notes: backdrop-filter with fallback.
- Assets: SVG icons with white stroke.

## 9) Retro 90s Web
- Vibe: GeoCities nostalgia, fun but readable.
- Colors: #0026FF, #FF00A6, #00E5FF, #000000, #FFFFFF
- Fonts: VT323 (accents), Inter (body)
- Hero layout: Tiled background pattern, marquee-style headline, big pixel CTA.
- Hero copy:
  - Headline: “Based & Bankrupt Dot Com!”
  - Subhead: “Click to back a domain name. Or a pizza. Anything to ship.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Pixel badges
  - Blink-free UI (promise)
  - Public guestbook
  - Throwback vibes
- Visuals: Pixel icons, small gif sticker.
- Motion: CSS-only marquee alt (reduced motion safe).
- Build notes: Keep readable; nostalgia without chaos.
- Assets: Pixel icon set.

## 10) Terminal Hacker
- Vibe: CLI, green phosphor.
- Colors: #0A0F0A, #00FF85, #1B1B1B
- Fonts: IBM Plex Mono (all), bold for headings
- Hero layout: Left: “terminal” hero with prompt lines; right: monochrome checklist.
- Hero copy:
  - Headline: “> fund shopping-list –items domain logos hosting”
  - Subhead: “Run one command to keep a project alive: back a line item.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Zero fluff
  - Item receipts
  - Progress logs
- Visuals: Scanline overlay (very subtle).
- Motion: Typing caret blink.
- Build notes: Requires strong contrast; monospace grid.
- Assets: None beyond SVG icons.

## 11) Bauhaus Geometric
- Vibe: Bold shapes, primary colors.
- Colors: #F1F1F1, #E63946, #457B9D, #F4A261, #2A9D8F
- Fonts: Figtree (headings), Source Sans 3 (body)
- Hero layout: Left headline; right stacked geometric shapes forming a checklist motif.
- Hero copy:
  - Headline: “Back the building blocks.”
  - Subhead: “Founders list the pieces they need. You fund the ones you like.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Modular asks
  - Visual progress
  - Community picks
  - Simple rewards
- Visuals: Crisp vector shapes, grid-aligned.
- Motion: Shape swaps on hover.
- Build notes: Pure CSS shapes where possible.
- Assets: 5–6 SVG geometric shapes.

## 12) Swiss Grid Precision
- Vibe: Clean, typographic, asymmetric layout.
- Colors: #FFFFFF, #111111, Accent #E60023
- Fonts: Neue Haas Grotesk (alternative: DM Sans)
- Hero layout: Strong left grid column for type; right narrow column with checklist microcard.
- Hero copy:
  - Headline: “Fund exactly what matters.”
  - Subhead: “Transparent itemized needs. Fast outcomes.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Grid-aligned clarity
  - Direct impact
  - No cognitive load
- Visuals: Hairline rules, precise spacing.
- Motion: None.
- Build notes: CSS grid, vertical rhythm.
- Assets: Minimal icons.

## 13) Gradient Blobs + Photos
- Vibe: Friendly startup-modern.
- Colors: Multi gradient: #FF7A59 → #FFC371, #6EE7B7 → #3B82F6
- Fonts: Satoshi (headings), Inter (body)
- Hero layout: Left headline, right founder photo collage masked by gradient shapes.
- Hero copy:
  - Headline: “Fuel the last mile for founders you love.”
  - Subhead: “Back line items, see progress, get a badge.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Real people, real needs
  - Lightweight backing
  - Visible outcomes
  - Badges with stories
- Visuals: Rounded photo masks, gradient blobs.
- Motion: Slow blob morph.
- Build notes: Needs sample stock photos (founders vibe), consent notes later.
- Assets: 4–6 portrait placeholders.

## 14) Magazine Zine Cutout
- Vibe: Editorial collage, experimental.
- Colors: #FAFAFA, #111111, #E91E63, #00BCD4
- Fonts: Playfair Display (H1), Manrope (body)
- Hero layout: Cutout letters effect in headline; CTA as bold underlined link-button.
- Hero copy:
  - Headline: “Keep the weird web alive.”
  - Subhead: “Back the specific bits indie projects need to ship.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Mixed-media badges
  - Public thanks wall
  - Tiny-ticket funding
- Visuals: Paper textures, torn edges.
- Motion: Parallax cutouts.
- Build notes: Layered SVG masks; texture subtle for performance.
- Assets: Paper texture, 3 cutout shapes.

## 15) Billboard Big Type
- Vibe: Oversized, single message.
- Colors: #0B0B0B, #FFFFFF, Accent #33E1ED
- Fonts: Monument Grotesk (alt: Barlow Condensed)
- Hero layout: Full-screen headline, small subhead + CTA below fold line.
- Hero copy:
  - Headline: “Back a line item. Make it real.”
  - Subhead: “Shopping lists from scrappy founders. You pick one.”
  - CTA: “Join the Waitlist”
- Features (3):
  - One-minute understanding
  - Zero-scroll clarity
  - High-conversion CTA
- Visuals: None; type only.
- Motion: Letter-spacing micro-anim on hover.
- Build notes: Fluid type scaling.
- Assets: None.

## 16) Skeuomorphic Clipboard
- Vibe: Cozy, tangible checklist.
- Colors: Kraft #D6C4A0, Paper #FFFDF7, Ink #1F2937, Accent #3B82F6
- Fonts: IBM Plex Sans (body), DM Serif Display (H1)
- Hero layout: A clipboard with a paper checklist as the hero visual.
- Hero copy:
  - Headline: “Help check off the last boxes.”
  - Subhead: “Founders list what’s left. You pick a box and back it.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Realistic receipts
  - Gratitude notes
  - Progress stamps
  - Limitless kindness
- Visuals: Subtle shadows, paper texture.
- Motion: Checkboxes tick on hover.
- Build notes: CSS shadows, light textures; maintain performance.
- Assets: Paper texture, clipboard SVG.

## 17) Dark Mode, Neon Accents (Focus Mode)
- Vibe: Focused, minimal dark with electric accents.
- Colors: #0B1220, #E2E8F0, Accents #22D3EE, #A78BFA
- Fonts: General Sans (H), Inter (B)
- Hero layout: Left headline + subhead, right neon checklist cards.
- Hero copy:
  - Headline: “Tiny pledges. Real momentum.”
  - Subhead: “Back concrete items; see shipping updates.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Minimal UI
  - High contrast
  - Badge ladder
- Visuals: Glow lines, cards.
- Motion: Subtle glow on focus.
- Build notes: Prefers-color-scheme dark support.
- Assets: 3 neon icons.

## 18) Friendly Product Hunt-esque
- Vibe: Familiar startup clean.
- Colors: #FFFFFF, #111827, Accent #F59E0B
- Fonts: Inter (all)
- Hero layout: Avatar row of “founders” next to headline; CTA buttons with pill shape.
- Hero copy:
  - Headline: “Back small needs. Celebrate small wins.”
  - Subhead: “Pick an item from a project’s list and help it ship.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Social proof avatars
  - Simple lists
  - Progress bars
  - Feel-good badges
- Visuals: Avatars, stars.
- Motion: Count-up numbers on features.
- Build notes: Lazy-load avatar images.
- Assets: 8–12 avatar placeholders.

## 19) Claymorphic Cards
- Vibe: Soft, 3D, friendly.
- Colors: #F6F6FB, #1C1C28, Accents #6C5CE7, #55EFC4
- Fonts: Outfit (H), Nunito Sans (B)
- Hero layout: 3 clay cards representing items in a shopping list.
- Hero copy:
  - Headline: “Shape the launch.”
  - Subhead: “Back the exact items founders need.”
  - CTA: “Join the Waitlist”
- Features (3):
  - Tactile UI
  - Clear items
  - Earnable badges
- Visuals: Soft shadows, rounded blobs.
- Motion: Card press effect.
- Build notes: Layered shadows; keep accessible contrast.
- Assets: 3 clay-style SVG/PNGs.

## 20) Emoji-First Fun
- Vibe: Casual, approachable.
- Colors: #FFFFFF, #0F172A, Accents #10B981, #F43F5E
- Fonts: SF Pro / Inter
- Hero layout: Big emoji headline line mixing text + emoji.
- Hero copy:
  - Headline: “Fund a ☕ + 🖼️ + 🌐 = shipped.”
  - Subhead: “Back a specific item, help a founder finish.”
  - CTA: “Join the Waitlist”
- Features (4):
  - Emoji badges
  - Instant understanding
  - Feel-good feed
  - Simple lists
- Visuals: Emoji + minimal icons.
- Motion: Emoji hover bounce.
- Build notes: Use accessible emoji labels aria-hidden with sr-only text.
- Assets: None.

---

# Common Features Section Patterns (for any concept)
Pick one per build:
- Pattern A — Three-column icons: Icon + short title + one-line body.
- Pattern B — Numbered steps: 1) Founders add items 2) Back an item 3) They ship 4) You get a badge.
- Pattern C — Checklist grid: Mini-cards that look like line items with price tags.
- Pattern D — Testimonial bite + mini-features (if we add social proof later).

# Copy Variations (swap-in as needed)
- Headline alts:
  - “Back a line item. Ship the Internet.”
  - “Tiny pledges, big dopamine.”
  - “Keep cool projects alive.”
  - “Micro-funding for maker moments.”
- Subhead alts:
  - “Founders publish a shopping list. You fund an item. Everyone smiles.”
  - “No equity, no drama — just help.”
  - “Transparent, itemized, and fun.”
- CTA alts:
  - “Join the Waitlist”
  - “Reserve Your Handle”
  - “Get Early Access”

# Execution Prerequisites (what we’ll need when building)
- Brand
  - Logo: Simple wordmark “basedandbankrupt” (SVG). One dark, one light.
  - Favicon: 32/64px. Emoji variant for concept 20.
- Fonts
  - Confirm Google Fonts per concept; preload H1 font weights (600/700).
- Color System
  - Define CSS variables: --bg, --fg, --accent, --muted.
- Components
  - Hero: H1, subhead, primary CTA, optional secondary CTA.
  - FeatureCard: icon, title, body.
  - BadgePreview: small SVG grid.
  - ChecklistCard: 2–4 sample items (title, rough price, checkbox icon).
- Content
  - Finalized hero copy per chosen concept.
  - 3–5 feature bullets finalized.
- Assets
  - Icon set (at least 6 common icons: list, badge, lightning, heart, progress, star).
  - Optional textures (paper/halftone) depending on concept.
  - Placeholder founder avatars/photos if used.
- Accessibility
  - Contrast check (AA), focus styles, skip link.
  - Reduced-motion alternatives for animations.
- Analytics
  - Data attributes on CTAs for click tracking.

# Minimal Build Plan (for any chosen concept)
1) Scaffolding
- index.html with semantic structure: header > main(hero, features) > footer(minimal).
- Tailwind CDN for speed in prototype; move to build step later.

2) Hero Section
- Container with H1, supporting text, CTA button(s).
- Right or background visual per concept (SVG or simple image).

3) Features Section
- Section heading (“Why Back This Way?” or themed label).
- 3–5 feature cards with icons and short copy.

4) Interaction
- CTA opens a waitlist modal (email only) or links to Typeform as a placeholder.
- Keyboard-accessible focus flow.

5) Perf & A11y
- Inline critical CSS for hero.
- Lazy-load any images.
- Prefers-reduced-motion checks.

6) Analytics Hook (stub)
- data-track="cta-primary" on main CTA.

# Next Steps
- Pick 2–3 concepts to prototype first.
- I will then scaffold the landing and implement those hero + features variants behind simple query params (e.g., ?v=brutalist, ?v=pastel) to A/B test copy and vibe.
- Optional: add a small “See Examples” link pointing to a single static sample project page mock (not in scope yet).

