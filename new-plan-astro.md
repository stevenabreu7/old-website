# Plan: Astro Implementation

## Why Astro

- **Content Collections** with typed schemas -- perfect for managing 10+ publications, projects, photos as structured data files
- **Zero JS shipped by default** -- the site is static content, no need for a React runtime
- `.astro` components are essentially HTML with a JS frontmatter block -- extremely AI-friendly and easy to read/write
- Built-in image optimization (`astro:assets`) for the 70+ photo gallery
- Tailwind CSS integration is first-class
- ~57k GitHub stars, ~1.25M weekly npm downloads -- heavily represented in LLM training data
- File-based routing, Markdown/MDX support, fast builds
- Deploys to GitHub Pages, Netlify, Vercel, or any static host

## Project Setup

```bash
npm create astro@latest steve-abreu-site
# Choose: empty project
# Add integrations: @astrojs/tailwind, @astrojs/mdx (optional)
```

### Directory Structure
```
src/
  layouts/
    Base.astro           # HTML shell, head, nav, footer
    Page.astro           # Standard page wrapper
  components/
    Nav.astro            # Navigation bar
    Footer.astro         # Minimal footer
    PublicationItem.astro # Single publication entry
    ProjectCard.astro    # Single project card
    PhotoGrid.astro      # Photo gallery grid
    NewsItem.astro       # News list item
  pages/
    index.astro          # Homepage
    research.astro       # Publications page
    projects.astro       # Projects page
    photos.astro         # Photography gallery
    blog/
      index.astro        # Blog listing (optional)
      [...slug].astro    # Individual blog posts
  content/
    publications/        # or a single publications.yaml
    projects/
    photos/
    blog/                # Markdown blog posts (optional)
  styles/
    global.css           # Tailwind + custom styles
  data/
    publications.yaml    # All publications in one file
    news.yaml            # News items
public/
  images/
    profile/             # Profile photo
    publications/        # Publication preview images
    photos/
      landscape/         # Photography portfolio
      portrait/
    projects/            # Project images
  pdf/                   # CV, papers, slides
  favicon.svg
```

## Content Collections Schema

### publications.yaml (single file, simplest approach)
```yaml
- title: "Q-S5: Towards Quantized State Space Models"
  authors: "Steven Abreu*, Jens E. Pedersen*, Kade M. Heckel*, Alessandro Pierro"
  venue: "ICML 2024 - NGSM Workshop"
  year: 2024
  arxiv: "2406.09477"
  pdf: "https://arxiv.org/pdf/2406.09477"
  code: "https://github.com/stevenabreu7/Q-S5"
  website: null
  preview: "qs5.png"
  selected: true
  tags: ["efficient-ml", "state-space-models", "quantization"]
```

### projects/ (individual markdown files)
```markdown
---
title: "PARSE-Ego4D"
description: "Personal Action Recommendation for Egocentric Videos"
org: "Google"
year: 2024
tags: ["llm", "augmented-reality", "egocentric-vision"]
links:
  paper: "https://arxiv.org/abs/2407.09503"
  code: "https://github.com/parse-ego4d"
  website: "https://parse-ego4d.github.io"
image: "parseego4d.png"
featured: true
---

Extended project description in markdown...
```

### news.yaml
```yaml
- date: 2024-12-15
  text: "Presented at NeurIPS MINT workshop"
  link: "https://openreview.net/forum?id=gyAnAq16HC"

- date: 2024-07-01
  text: "Started research internship at Intel Labs"
```

## Page Implementations

### Homepage (index.astro)
- Render bio text (hardcoded in the astro file or from a markdown file)
- Profile photo component (circular or rounded, ~200px)
- Social links row (SVG icons, pill-style or minimal)
- Optional: 3-4 selected publications pulled from publications.yaml where `selected: true`
- Optional: latest 3-5 news items from news.yaml

### Research Page (research.astro)
- Read publications.yaml
- Group by year, render in reverse chronological order
- Each item: PublicationItem.astro component
- Bold own name in author lists
- Small monospace venue/year badge
- Links as small bordered pills (arXiv, PDF, Code)

### Projects Page (projects.astro)
- Read project collection
- Render as cards or list items
- Featured projects first
- Tags displayed as small labels
- Links to paper, code, website

### Photos Page (photos.astro)
- Read images from public/images/photos/
- CSS grid or masonry layout
- Lazy loading for performance
- Optional: lightbox (would need a small JS island -- Astro supports this)
- Can use astro:assets for automatic optimization (WebP, responsive sizes)

### Blog (optional, blog/index.astro)
- List MDX/Markdown posts from content/blog/
- Simple: title, date, excerpt
- Individual post pages via [...slug].astro

## Styling Approach

### Tailwind Configuration
```js
// tailwind.config.mjs
export default {
  theme: {
    extend: {
      colors: {
        bg: '#f9f9f9',
        text: { primary: '#111', secondary: '#555', muted: '#999' },
        accent: '#1d58f0', // or chosen accent color
        border: '#e5e5e5',
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      maxWidth: {
        content: '880px',
      },
    },
  },
}
```

### Key Style Patterns
- Nav: frosted glass (`backdrop-blur`) or simple with border-bottom
- Sections: separated by 1px borders or generous whitespace
- Links: accent color, no underline by default, underline on hover
- Metadata (dates, venues): `font-mono text-sm text-muted`
- Accent bar: optional thin gradient bar at top via `body::before`

## Migration Steps

1. **Setup** -- Create Astro project, install Tailwind, configure
2. **Layout** -- Build Base.astro with nav and footer
3. **Homepage** -- Migrate bio, profile photo, social links
4. **Publications** -- Convert BibTeX to publications.yaml (script or manual), build research page
5. **Projects** -- Create markdown files for real projects (PARSE-Ego4D, Q-S5, NIR), build projects page
6. **News** -- Convert news markdown files to news.yaml, add to homepage
7. **Photos** -- Copy 70+ images, build gallery page with grid layout
8. **Polish** -- Typography, spacing, responsive, accent color, personality element
9. **Deploy** -- GitHub Pages or Netlify

## BibTeX to YAML Conversion

Write a small script (Python or Node) to parse papers.bib and output publications.yaml. Fields to extract:
- title, author, year, booktitle/journal (→ venue), arxiv, pdf, code, website, preview, selected, abstract

This is a one-time migration step. Going forward, publications are managed in YAML.

## Deployment

### GitHub Pages (simplest)
```yaml
# .github/workflows/deploy.yml
# Use astro's official GitHub Pages deployment action
# astro build → deploy to gh-pages branch
```

### Alternative: Netlify or Vercel
- Zero-config deployment, just connect the repo
- Automatic builds on push

## Estimated Complexity
- **Core site (no photos):** ~10 files, straightforward
- **Photo gallery:** Adds complexity with image optimization and layout
- **Blog:** Optional, adds ~3 files if needed
- **Total:** ~15-20 files for the complete site

## Risks & Mitigations
- **BibTeX parsing:** One-time conversion to YAML eliminates ongoing complexity
- **Photo gallery performance:** Astro's built-in image optimization handles this well
- **Lightbox JS:** Astro islands let you add a tiny interactive component without shipping JS everywhere
- **Tailwind learning curve:** Minimal -- utility classes are intuitive and extremely well-documented in LLM training data
