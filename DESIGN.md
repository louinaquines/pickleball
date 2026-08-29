# Pickleball Court Renting — Landing Page Design Doc

## Project Overview
A single-page website for renting pickleball courts. Built as **one self-contained file** (HTML + CSS + JS together, not split into separate files). Images will be pulled from a local `assets/` folder. Animations will be layered in after the page structure is complete.

## Tech Constraints
- Single file: `index.html` with `<style>` and `<script>` embedded inline (no separate .css/.js files)
- No frameworks/build tools — plain HTML, CSS, JS
- Images referenced from `assets/` folder (paths only, actual images added later)
- Animations added in a later pass — structure/content first

## Page Sections

### 1. Navbar
- Bottom nav (fixed to bottom of viewport)
- Blurred/frosted glass background
- Includes image previews (e.g. small court thumbnails/icons per nav item)

### 2. Hero Section
- Centered layout
- Framed showcase panel as the visual centerpiece (placeholder for a shader/visual effect panel — static image for now, animation later)
- A "live" status chip/badge (e.g. "Courts available now")
- Short caption/subtext under the main heading

### 3. How It Works
- Step-by-step carousel format
- Each step paired with an image
- Carousel navigation (prev/next or dots)
- Steps should explain the court-renting flow (e.g. Browse → Select Time → Book → Play)

### 4. Pricing
- Same page area as "How It Works" section (two blocks stacked together)
- Three pricing tiers
- Monthly/yearly toggle
- A highlighted "free trial" card
- Feature list per tier
- **2 buttons each** for both the How It Works and Pricing blocks (e.g. primary + secondary CTA per block — exact labels/actions TBD)

### 5. Features
- Trio of features (3 feature cards)
- Neutral/tonal color styling
- One card visually inverted/highlighted as a focal point
- Each feature anchored to a clear benefit statement (not just a feature name)

### 6. Social Proof
- "Wall of love" style testimonials
- 3-column scrolling marquee (continuous horizontal scroll)
- Glass-bordered testimonial cards (frosted/translucent card style)

### 7. Contact + Footer
- **Contact block:** large image with a glass card overlay containing structured contact info (address, phone, email, hours)
- **Footer block:** centered layout, curved SVG overlay/divider at the top, social icons, image background

## Visual Direction
*(To be refined once screenshots/inspo are shared)*
- Style leans toward: minimal, glassmorphism/frosted-glass accents, image-forward panels
- Color palette: TBD
- Typography: TBD

## Animation & Interaction (Phase 2)
*(To be added after structure is built)*
- Bottom navbar blur/scroll behavior
- Hero showcase panel effect
- Carousel transitions (How It Works)
- Marquee scroll speed/direction (Social Proof)
- Button/hover micro-interactions
- Footer SVG curve reveal

## Open Questions
- Exact CTA button labels for How It Works / Pricing sections
- Pricing tier names, prices, and feature lists
- Number of testimonials for the marquee
- Contact info content (address/phone/email/hours)