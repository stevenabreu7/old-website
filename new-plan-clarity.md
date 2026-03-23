# Plan: Clarity-Inspired Implementation

## What Clarity Actually Is

Important clarification: Clarity is **not a full website template**. It's a single-page article/project layout by Shikun Liu (shikun.io). It provides:
- Beautiful typography and page-level design for presenting individual research projects
- Rich media components (slideshows, image comparisons, video controls, LaTeX, code blocks)
- Light/dark theme support
- Responsive container width system

It does **not** provide:
- Multi-page site navigation or routing
- Publication listing pages
- Photo galleries
- Blog infrastructure
- Content management (everything is hardcoded HTML)

Shikun's own multi-page site (shikun.io) is custom-built on top of Clarity's design language, but that custom code is not open-sourced.

## The Approach: Borrow Design Language, Build Custom

The Clarity route means: take Clarity's CSS/design philosophy and build a custom site around it. Two sub-options:

### Option A: Pure HTML/CSS (like the reference sites)
### Option B: Astro + Clarity's design language

Option B is more practical given the content volume (10+ publications, 70+ photos), so this plan focuses on that hybrid approach. Option A would work but requires manually maintaining HTML for every publication entry.

## What to Take from Clarity

### Typography System
- Clarity uses a carefully tuned type scale
- Body text optimized for reading (similar to academic papers)
- Beautiful heading hierarchy
- Monospace for code and technical metadata

### Container Width System
- Five container widths: main, large, xl, xxl, max
- Content breathes at different widths depending on the element
- Images and figures can break out of the text column (wider than body text)
- This is Clarity's best feature -- most academic sites keep everything at one width

### Color & Tone
- Warm, paper-like backgrounds
- Restrained accent color usage
- High contrast for readability
- Subtle hover states

### Component Patterns
- Clean publication/project cards
- Tasteful image presentations
- LaTeX/math rendering

## Implementation Plan

### Framework: Astro + Custom CSS (inspired by Clarity's SCSS)

Same project structure as the Astro plan, but instead of Tailwind, use custom CSS based on Clarity's stylesheet.

```
src/
  layouts/
    Base.astro
    Page.astro
    Article.astro        # Clarity-style article layout for project pages
  components/
    Nav.astro
    Footer.astro
    PublicationItem.astro
    ProjectCard.astro
    PhotoGrid.astro
  pages/
    index.astro
    research.astro
    projects.astro
    projects/[slug].astro  # Individual project pages using Clarity article layout
    photos.astro
  content/
    projects/            # MDX files with rich content (Clarity-style)
    publications.yaml
    news.yaml
  styles/
    clarity.css          # Adapted from Clarity's SCSS
    variables.css        # CSS custom properties for theming
    typography.css       # Type scale and font definitions
    components.css       # Component-specific styles
public/
  images/
  fonts/                 # Self-hosted fonts (Inter, JetBrains Mono, or Clarity's choices)
```

### Key Difference from Pure Astro Plan

**Individual project pages get the full Clarity treatment.** Instead of just a card on the projects listing, each major project (PARSE-Ego4D, NIR, Q-S5) gets its own rich article page with:
- Full-width hero image or diagram
- Extended description with inline figures
- Wider image containers (breaking out of the text column)
- Video embeds, image comparisons, etc.
- Related publications linked at the bottom

This is where Clarity shines -- making individual research outputs look beautiful. The listing pages (homepage, research, projects index) are simpler and custom.

### Styling Approach

Instead of Tailwind utilities, use Clarity-inspired custom CSS:

```css
/* variables.css */
:root {
  --color-bg: #faf9f7;
  --color-text: #1a1a1a;
  --color-text-secondary: #555;
  --color-text-muted: #999;
  --color-accent: #1d58f0;
  --color-border: #e5e5e5;

  --font-body: 'Inter', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  --width-main: 720px;
  --width-large: 880px;
  --width-xl: 1040px;
  --width-max: 100%;

  --spacing-section: 5rem;
}

/* Container width system (Clarity's best idea) */
.container       { max-width: var(--width-main); margin: 0 auto; }
.container-large { max-width: var(--width-large); margin: 0 auto; }
.container-xl    { max-width: var(--width-xl); margin: 0 auto; }
.container-max   { max-width: var(--width-max); }
```

### What You Gain Over Pure Astro + Tailwind

1. **Richer project pages** -- individual research projects presented as beautiful articles, not just cards
2. **Multi-width content** -- images and figures can break out of the text column for visual impact
3. **More distinctive design** -- not "another Tailwind site," has its own CSS identity
4. **Photography page benefits** -- photos can use the wider containers for more dramatic presentation

### What You Lose vs Pure Astro + Tailwind

1. **More custom CSS to maintain** -- no utility classes, more opinionated stylesheets
2. **Harder for AI agents** -- custom CSS is less predictable than Tailwind utilities for LLMs
3. **More design decisions upfront** -- Tailwind's constraints help you move fast; custom CSS requires more intentional choices
4. **Slightly steeper learning curve** for future modifications

## Migration Steps

1. **Setup** -- Create Astro project, adapt Clarity's SCSS to plain CSS
2. **Typography & variables** -- Define the type scale, colors, and spacing system
3. **Layout** -- Build Base.astro with nav, footer, and the container width system
4. **Homepage** -- Bio, profile photo, social links (narrow container)
5. **Publications** -- Convert BibTeX to YAML, build research listing page
6. **Projects listing** -- Card layout linking to individual project pages
7. **Project article pages** -- Build the Clarity-style article layout, create rich pages for PARSE-Ego4D, NIR, Q-S5
8. **News** -- Simple timeline on homepage
9. **Photos** -- Gallery using the multi-width container system (photos can go full-width)
10. **Polish** -- Typography details, responsive, accent color

## Licensing

Clarity is CC-BY-SA 4.0. If we adapt its CSS, we need to:
- Credit Clarity in the footer or an attribution page
- Keep our adapted styles under the same license (which is fine for a personal site)

## Verdict: When to Choose This Route

Choose Clarity-inspired if:
- You want **individual project pages** that are beautiful articles (not just cards on a listing)
- You want the **multi-width container system** for dramatic image presentation
- You prefer **custom CSS with a distinctive identity** over Tailwind utilities
- You plan to write rich, long-form project descriptions with figures and media

Choose pure Astro + Tailwind (see new-plan-astro.md) if:
- You want to **move fast** and iterate quickly
- You prefer **AI agents to handle most styling** (Tailwind is more predictable for LLMs)
- You don't need rich individual project article pages right now
- You want the **simplest possible maintenance** going forward

## Hybrid Option

You can also start with the Astro + Tailwind plan and add Clarity-style article pages later for individual projects. The container width system can be implemented in Tailwind via custom utilities. This gives you the best of both worlds: fast initial build, rich project pages when you want them.
