# Website Redesign: Design Philosophy & Goals

## Why Redesign

The current site uses Jekyll with the al-folio academic template. It's functional but feels like a generic academic template -- heavy, opinionated, and not reflective of personal taste. The goal is a site that feels intentional, personal, and well-crafted.

## Design Taste Profile

Based on the reference sites (mrk-gld, jovoswald, willccbb) and confirmed preferences:

- **Typography-driven** -- the font does the work, not graphics or animations
- **Warm tones** -- off-white/stone backgrounds, not stark white or dark mode
- **One accent color** used sparingly (gradient bar, heading underlines, link hovers)
- **Narrow single-column** layout (768-960px max width)
- **Minimal navigation** -- 3-5 links, nothing more
- **Content-first** -- no hero images, no flashy animations, no decorative UI
- **One distinctive design choice** that gives personality (e.g., a gradient top bar, monospace metadata, sharp corners, a warm accent color)
- **Zero or near-zero JavaScript** for UI -- interactions come from HTML/CSS

## Content Inventory (Real Content to Migrate)

### Publications (10 real papers)

- Conceptor Steering for LLMs (NeurIPS MINT 2024)
- Q-S5: Quantized State Space Models (ICML NGSM 2024)
- Mamba-PTQ (ICML ES-FOMO-II 2024)
- NIR: Neuromorphic Intermediate Representation (Nature Communications 2024)
- PARSE-Ego4D (under review, 2024)
- Photonics perspective (Reviews in Physics 2024)
- Neuromorphic Programming (ICONS 2024)
- Flow Cytometry with Event-Based Vision (CVPR Workshop 2023)
- Hands-on Reservoir Computing tutorial (NCE 2022)
- Automated Architecture Design for DNNs (ArXiv 2019)

Each has: title, authors, venue, year, arxiv link, PDF, code link (some), preview image (some), abstract.

### Projects

- NIR (open-source neuromorphic standard -- Nature Comms)
- More industry projects to be added as Steve transitions to industry focus

### News/Timeline (17 items, 2022-2025)

Conference presentations, internships (Google, Intel), workshops, research stays.

### Photography (70+ images)

- ~46 landscape photos
- ~24 portrait photos
- Locations: Colombia, Mexico, Denmark, Dolomites, Portugal, Switzerland, etc.

### Bio/About

Current: PhD student at U of Groningen, MINDS group. Visiting researcher at ETH Zurich, U of Gent. Research intern at Google and Intel Labs. Interests span ML, neuromorphic computing, LLM interpretability, physical computing.

Needs updating: transitioning to industry, less "PhD student" framing, more emphasis on industry research. Now working on self-improving AI agents - automated AI research, coding agents, etc. at MakerMaker.AI

### Other Assets

- Profile photo (prof_pic.jpg)
- CV PDF (cv2024.pdf)
- Paper PDFs and talk slides
- Social links: GitHub, Twitter, LinkedIn, Google Scholar, ORCID, ResearchGate

## Site Structure

### Navigation (4-5 items)

```
Steve Abreu          About  Research  Projects  Photos  Blog(?)
```

### Page Breakdown

**Homepage (/)**

- Short bio paragraph (2-3 sentences max)
- Portrait photo (small, not hero-sized)
- Social/academic links (Scholar, GitHub, LinkedIn, Twitter)
- Optional: 3-4 selected recent highlights (latest paper, current role, etc.)
- Optional: compact news ticker or "latest" section
- Should feel like karpathy.ai or willcb.com -- text-first, breathable

**Research (/research)**

- Full publication list grouped by year
- Each entry: title, authors (own name bolded), venue, year
- Links: arXiv, PDF, code, project page
- Optional: preview thumbnails (small, tasteful)
- Filterable by topic or searchable (stretch goal)

**Projects (/projects)**

- Card or list layout for key projects
- Industry projects prominent (Google, Intel work)
- Research projects (NIR, Q-S5, etc.)
- Each: title, short description, tags, links

**Photos (/photos)**

- Grid/masonry gallery
- This page can break the minimal rules -- more visual, less text
- Lightbox for full-size viewing
- Optional: categories (landscape, portrait, travel)
- This is the "artistic" expression page

**Blog (/blog)** -- Optional

- Simple list of posts with dates
- Markdown-driven
- Only include if there's content to put here; can add later

## Design Specifications

### Typography

- **Body font:** Inter, DM Sans, or similar clean sans-serif
- **Monospace accent:** JetBrains Mono or similar for dates, venue names, metadata, tags
- **Base size:** 15-16px
- **Line height:** 1.6-1.7 for body text
- **Heading weight:** 600-700, tight letter-spacing (-0.02em)

### Colors

- **Background:** Warm off-white (#f9f9f9 to #faf9f7 range)
- **Text:** Near-black (#111 primary, #555 secondary, #999 tertiary)
- **Accent:** One color, used sparingly. Options:
  - Blue-to-purple gradient (like mrk-gld)
  - Warm maroon/burgundy (like jovoswald)
  - Deep teal or forest green
  - To be decided based on chosen direction
- **Borders:** Light gray (#e5e5e5) for section separation

### Layout

- **Max content width:** 800-960px centered
- **Section spacing:** 4-5rem vertical padding
- **Section separators:** Subtle 1px borders or whitespace only
- **Responsive:** Simple reflow, hamburger menu below 640px

### Personality Element (pick one)

- A thin gradient bar at the top of the viewport
- Monospace font for all metadata/dates
- A subtle background texture or grain
- An accent color that's unusual (not the standard blue)
- Sharp corners everywhere (zero border-radius)
- A small animated element on the homepage (like mrk-gld's research loop diagram)

## Non-Goals

- No dark mode (keep it simple for v1, can add later)
- No comments system
- No complex search (simple ctrl+F is fine)
- No analytics (or minimal, privacy-respecting)
- No RSS (can add later)
- No teaching page (industry transition)
- No "people" or "lab members" page

## Success Criteria

1. The site loads fast (< 1s on decent connection)
2. Adding a new publication = editing one data file
3. Adding a photo = dropping an image in a folder
4. The design feels personal, not template-y
5. An AI agent can understand and modify the codebase easily
6. Looks good on mobile without extra effort

