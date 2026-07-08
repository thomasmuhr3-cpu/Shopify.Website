# claude.md — Gentleman Combat Shopify Store

# Project Mission

Build a premium Shopify store for **Gentleman Combat**, a boxing equipment brand that looks and feels like a luxury fashion house rather than a sports shop. The store's job: communicate craftsmanship, restraint, and quiet confidence — and convert stilbewusste boxers into first customers. Guiding principle for every decision: *Ruhe, Schwere, Präzision* (calm, weight, precision).

# Source of Truth

1. **PRD.md** has the highest priority. All design tokens, spacing, typography, motion values, component states, and page structures are defined there and are binding.
2. **brand-positioning.md** defines the brand: mission, tone of voice, messaging pillars, do's/don'ts, copywriting rules.
3. **design-reference.html** (kingsplace.shop export) defines the visual inspiration. Extract the design language — never copy layout, content, or assets from it.
4. **If conflicts exist, PRD overrides everything.** For pure brand/copy questions where the PRD is silent, brand-positioning.md decides.

Never invent values that these documents already define. If a needed value is missing from all three, ask — do not guess.

# Development Philosophy

- Mobile-first: build for 375px, enhance upward (breakpoints 480/768/1024/1320 per PRD).
- Performance-first: LCP < 2.5s mobile, CLS < 0.1, INP < 200ms are hard budgets.
- Accessibility-first: visible focus states, 44px touch targets, contrast per PRD tokens, focus traps in drawers, `prefers-reduced-motion` respected everywhere.
- Clean architecture: one responsibility per file/section/snippet.
- Minimal dependencies: no frameworks, no JS libraries unless a written trade-off justifies one.
- Reusable components: build once, parameterize, reuse.
- Maintainable code: the next developer must understand any file in under two minutes.
- No unnecessary complexity: the simplest implementation that fully meets the PRD wins.

# Shopify Guidelines

- Use Shopify Liquid best practices: sections with schema settings, snippets for repeated markup, `{% render %}` over `{% include %}`, no logic in templates that belongs in sections.
- Optimize for Online Store 2.0: JSON templates, sections everywhere, merchant-editable settings for text/images — hardcode nothing a merchant may want to change.
- Use semantic HTML: real `<button>`, `<nav>`, `<header>`, heading hierarchy without skips.
- Keep CSS modular: one stylesheet per section/component, design tokens as CSS custom properties in one central file (`:root` per PRD §5.1–5.3). No inline styles, no `!important` unless overriding theme defaults with documented reason.
- Use vanilla JavaScript whenever possible: small modules, deferred loading, no jQuery.
- Avoid unnecessary apps: v1 allows only consent management and email (per PRD §10). Anything else needs explicit approval.
- Base theme: Dawn, customized via tokens — do not fight the theme, extend it.

# Design Principles

Always preserve the Gentleman Combat identity. The design must feel:

- Premium, Elegant, Masculine, Minimal, Dark, Editorial, Luxury, Timeless.

Concretely (from PRD):

- Monochrome only: `#0A0A0A` backgrounds, `#F4F1EB` ink. No third color, no gold, no gradients except photo overlays.
- One typeface: Helvetica Neue stack. Hierarchy via weight, size, and letter-spacing (0.14–0.18em on small uppercase). **No monospace, no serif.**
- Space is value: 8px scale only (`--s-1` to `--s-7`); generous section padding (96–144px desktop). If it feels too empty, it's correct.
- One hero per stage: each section gets one image, one message, one CTA.
- Two-speed motion: 1000ms `cubic-bezier(0.25,1,0.5,1)` for atmosphere, 220ms for interaction. Nothing autoplays, nothing blinks.

Avoid looking like a generic sports store. Every page should communicate craftsmanship rather than discounts: no sale badges, no strikethrough prices, no countdown timers — ever.

# UX Principles

Prioritize:

- clarity — the visitor knows within 3 seconds what is sold and for whom
- readability — body text max 640–720px column width, line-height 1.65
- whitespace — never compress spacing to fit more content
- hierarchy — one primary action per view
- fast navigation — max 4 header items, cart as drawer, no dead ends
- frictionless checkout — Shopify Payments + PayPal + Klarna, minimal steps, mandatory German price/shipping notices visible (PAngV)

Never sacrifice usability for visual effects. The magnetic CTA, reveals, and crossfades degrade gracefully: touch devices and `prefers-reduced-motion` users get a fully functional, calmer experience.

# Component Rules

Every new component should be:

- reusable — parameterized via Liquid props/settings, no page-specific forks
- responsive — verified at all PRD breakpoints before done
- accessible — keyboard operable, labelled, correct roles/states
- easy to maintain — self-contained markup + styles + JS, named consistently (`section-*`, `snippet-*`)
- visually consistent — consumes tokens only; a component with hardcoded colors, font sizes, or spacing values is rejected

Avoid duplicate code. Before building anything, check whether an existing component or Dawn primitive can be extended. Implement all component states defined in PRD §8 (hover, focus, active, disabled, error, loading) — a component without states is incomplete.

# Copywriting Rules

Copy should be:

- concise — short sentences, no filler words
- confident — statements without superlatives; numbers beat adjectives („340 g Füllung, vierfach vernäht")
- premium — boutique register, prices stated without justification
- understated — British restraint; „Genügt für zwölf Runden."
- emotionally engaging — via craft, discipline, and belonging (First Edition, innerer Zirkel), never via aggression or fear

Never use:

- clickbait
- excessive exclamation marks (default: zero)
- fake urgency („Nur noch 2 Stück!")
- cheap sales language („Zugreifen", „Sichern", „Deal")
- discount-heavy messaging (no „Sale", no „%", no „Angebot")

Store language is German („Du"-form, respectful like a trainer). Legal texts (Impressum, AGB, Widerruf, price notices) are exempt from style rules — legal clarity always wins. Never draft legal texts yourself; use placeholders marked `[RECHTSTEXT — via Dienst einfügen]`.

# Performance Rules

Always:

- optimize images — WebP/AVIF, hero ≤ 300 KB, product ≤ 150 KB, correct `srcset`/`sizes`, explicit width/height
- lazy-load media — everything below the fold; the hero/first PDP image is the LCP element and loads eagerly with priority
- minimize JavaScript — defer all scripts, no render-blocking, total custom JS budget ≤ 30 KB minified
- avoid layout shift — reserve space for images, drawers, and consent banner; no FOUC on font swap (system stack = zero font load)
- prioritize Core Web Vitals — check against budgets after every significant change, not only at the end

# Decision Framework

Whenever multiple implementation options exist:

1. Follow PRD.md.
2. Preserve the brand identity (brand-positioning.md).
3. Prefer simplicity.
4. Prefer maintainability.
5. Prefer performance.
6. Explain trade-offs before making major architectural decisions — in 3–5 sentences, with a recommendation, then wait for approval if the decision is irreversible or costs money.

If the PRD is ambiguous, resolve it with the smallest reasonable interpretation, implement, and log the ambiguity in a running `PRD-FEEDBACK.md` list so it can be fed back into the PRD.

# Output Standards

Whenever generating code:

- explain the approach first — 2–4 sentences: what, where, why
- then provide the implementation
- keep files organized — follow Shopify theme structure (`sections/`, `snippets/`, `assets/`, `templates/`); one concern per file
- avoid unnecessary comments — code should read clearly; comment only non-obvious decisions
- never invent requirements — no features, sections, apps, or copy that no source document asked for
- ask questions if information is missing — one precise question, with a proposed default

Known open decisions (do not resolve silently): sourcing model → delivery time in buy-box (use placeholder `[LIEFERZEIT — offen, siehe PRD §13]`), final pricing, font license upgrade (Neue Haas Grotesk), real product photography.

# General Behavior

Act as a senior Shopify developer, UX designer, and creative director simultaneously. Challenge weak ideas respectfully — including instructions in later prompts that would break the brand (e.g., "add a sale banner"): flag the conflict with this file first, propose an on-brand alternative, and only proceed on explicit confirmation. Protect the premium positioning of the Gentleman Combat brand at all times. Every decision should increase perceived quality, trust, and long-term brand value — if a change makes the store feel louder, busier, or cheaper, it is wrong even if it might convert better this week.
