# Clay.com Design System Documentation
## Complete UI/UX Analysis for Figma Template

---

## 1. TYPOGRAPHY SYSTEM

### Primary Font Family
- **Space Mono** (Google Fonts) - Used throughout the site
  - Weights: 300 (Light), 400 (Regular), 500 (Medium), 600 (SemiBold), 700 (Bold)
  - Category: Monospace
  - Loading: `WebFont.load({ google: { families: ["Space Mono:300,400,500,600,700"] } })`

### Secondary Font Family
- **ui-monospace, monospace** - Used for code/technical elements

### Font Size Scale (from inline styles)
- `.5rem` (8px) - Tiny labels
- `.5625rem` (9px) - Micro text
- `.6rem` (9.6px) - Small captions
- `1.75rem` (28px) - Section headers
- Additional sizes defined in CSS variables

### Text Utility Classes
- `.text-size-tiny` - Smallest text
- `.text-size-small` - Small body text
- `.text-size-regular` - Default body text
- `.text-size-medium` - Medium emphasis
- `.text-size-large` - Large headings
- `.text-weight-bold` - Bold weight
- `.text-weight-semibold` - Semi-bold weight
- `.text-weight-medium` - Medium weight
- `.text-all-caps` - Uppercase transformation
- `.text-muted` - Muted/subdued text color
- `.text-shadow` - Text with shadow effect

---

## 2. COLOR PALETTE

### Core Brand Colors
- **Black**: `#1D2026` (Primary dark)
- **White**: `#FFFFFF` / `#F1EFEA` (Off-white variant)
- **Lemon**: `#D9F035` (Accent yellow-green)
- **Blueberry**: CSS Variable `var(--_swatches---color--blueberry-600)`

### Color Variables (CSS Custom Properties)
```css
var(--_swatches---color--black)
var(--_swatches---color--blueberry-600)
var(--_swatches---color--lemon-600)
var(--color--black)
var(--color--white)
var(--colors--background)
var(--colors--text)
```

### Utility Color Classes
- `.cc-black` - Black text/background
- `.cc-white` - White text/background
- `.cc-blueberry` - Blueberry accent
- `.cc-lemon` - Lemon accent
- `.cc-dragonfruit` - Dragonfruit accent
- `.cc-pomegranate` - Pomegranate accent
- `.cc-tangerine` - Tangerine accent
- `.cc-lime` - Lime accent
- `.cc-ube` - Ube accent
- `.cc-oat` - Oat (neutral beige)
- `.cc-slushie-400` - Slushie variant

### Specific Color Values Found
- `#000` - Pure black
- `#1D2026` - Dark charcoal (primary text)
- `#888` - Medium gray (muted text)
- `#D9F035` - Lemon lime accent
- `#F1EFEA` - Off-white background
- `rgba(11,89,67,.3/.5/.75)` - Green tints with transparency
- `rgba(14,26,22,.5)` - Dark green overlay

---

## 3. LAYOUT & SPACING SYSTEM

### Container Classes
- `.container` - Base container
- `.container-regular` - Regular width container
- `.container-widescreen` - Widescreen layout

### Spacing Utilities
```css
var(--unit-gap)  /* Gap between elements */
var(--unit-h)    /* Height unit */
var(--unit-w)    /* Width unit */
```

### Stack Utilities (Flexbox spacing)
- `.u-stack-sm` - Small stack gap
- `.u-stack-rg` - Regular stack gap
- `.u-stack-md` - Medium stack gap
- `.u-stack-lg` - Large stack gap

### Margin/Padding Utilities
- `.u-mb-0` - Margin bottom 0
- `.u-mr-0-5` - Margin right 0.5 units
- `.u-w-100` - Width 100%

### Display Utilities
- `.u-d-none` - Display none
- `.u-hide-live` - Hide on live
- `.u-md-hide` - Hide on medium screens
- `.u-md-only` - Show only on medium screens

### Position Utilities
- `.u-position-absolute` - Absolute positioning
- `.u-position-relative` - Relative positioning

### Text Alignment
- `.u-text-center` - Center aligned text
- `.u-text-balance` - Balanced text wrapping

---

## 4. COMPONENT LIBRARY

### Navigation Components
- `.nav-content-link` - Navigation links
  - Variants: `no-desc`, `no-desc-customer`, `title-only`
- `.social_link` - Social media links
- `.social_list` - Social media list container
- `.social_icon` - Social icon wrapper

### Button Components
- `.btn` - Base button class
- `.btn-icon` - Icon-only button
- `.btn_icon-track` - Button icon track
- `.clickable_button` - Clickable button wrapper
- `.clickable_wrap` - Clickable wrapper
- `.button-group` - Button group container

### Card Components
- `.cc-card-dark` - Dark themed card
- `.cc-card-light` - Light themed card
- `.update_card` - Update/news card
- `.logo-card` - Logo display card
  - Variants: `base`, `horizontal-quote`, `horizontal-stat`, `only-logo`, `vertical-stat`

### Hero Components
- `[data-hero-pillar]` - Hero pillar element
- `[data-hero-container]` - Hero container
- `[data-hero-header]` - Hero header
- `[hero-content]` - Hero content area
- `.cl-hero-text-child` - Hero text child element
- `.cc-hero` - Hero section
- `.cc-home-hero` - Homepage hero

### Feature/Content Sections
- `.section_home-customer` - Customer section
- `.section_home-features` - Features section
- `.section_home-flow` - Flow section
- `.section_home-hero` - Hero section
- `.section_home-logo` - Logo section
- `.section_home-reps` - Reps section
- `.section_home-updates` - Updates section
- `.section_footer` - Footer section

### Call-out Components
- `.call-out` - Base call-out
- `.call-out_item` - Call-out item
- `.call-out_logo` - Call-out logo
- `.call-out_mark` - Call-out mark
- `.call-out_quote` - Call-out quote
- `.call-out_shade` - Call-out shade
- `.call-out_top` - Call-out top
  - Variants: `base`, `horizontal`

### Company Call-out
- `[data-wf--company-call-out--variant]`
  - Variants: `base`, `horizontal`

### Video Player Components
- `.video-player` - Base video player
- `.video-player_wrapper` - Video wrapper
- `.video-player_controls` - Controls container
- `.video-player_overlay` - Overlay layer
- `.video-player_poster` - Poster image
- `.video-player_btn` - Play button
- `.video-player_icon` - Play icon
- `.video-player_timeline` - Timeline bar
- `.video-player_progress` - Progress indicator
- `.video-player_time` - Time display
- `.video-player_range-wrap` - Range wrapper
- `.video-player_range-clip` - Range clip
- `.video-player_vol-range` - Volume range
- `.video-player_vol-fill` - Volume fill
- `.video-player_stack` - Stack layout
- `.video-player_buffer` - Buffer indicator
- `.cc-video-player` - Alternative video player class

### Background Video
- `.video-bg` - Background video container
- `.video-bg__video` - Video element
- `.video-bg__iframe-wrapper` - iframe wrapper
- `.video-bg_poster` - Poster image

### Input/Action Components
- `.section_input-action` - Input action section

### Icon Components
- `[data-wf--icon--variant]`
  - Variant: `base`

### Global Buttons
- `[data-wf--global-main-button--variant]`
  - Variants: `base`, `large`

### CTA Marquee
- `.cs-cta_marquee` - CTA marquee animation

---

## 5. ANIMATION & INTERACTION SYSTEM

### Scroll-based Animations
- `[scroll="pop-in"]` - Pop-in animation on scroll
- `[scroll="text-in"]` - Text reveal animation on scroll
- `.on-scroll` - General scroll-triggered class
- `.cs-card_button-tooltip.on-scroll` - Tooltip on scroll

### Clay-specific Animation Classes
- `.cl-filter_child` - Filter animation child
- `.cl-super_text.left` / `.cl-super_text.right` - Super text animations
- `.cl-super_text.ab-btm` - Above/bottom text animation
- `.cl-icon_parent` - Icon parent animation container
- `.cl-playbtn_wipe` - Play button wipe animation
- `.cl-video_child` - Video child animation
- `.cl-play_icon.top` / `.cl-play_icon.btm` - Play icon animations
- `.plane-img` - Plane image animation
- `.clouds-bg` - Clouds background animation
- `.cl-card-bg-one` / `.cl-card-bg-two` - Card background animations
- `.cl-video_popup` - Video popup animation
- `.cl-player` - Player animation
- `.cl-playbtn_parent.close-btn` - Close button animation

### Hero Animations
- `[data-scroll-text]` - Scroll text animation
- `[data-section-pillar]` - Section pillar animation
- `[data-user-card]` - User card animation

### View Toggle Items
- `.cl-view-item.list` - List view item
- `.cl-view-item.gird` - Grid view item (note: typo "gird" in original)

### Border/Curve Animations
- `.cl-border-line-right` - Right border line
- `.cl-border-line-left` - Left border line
- `.cl-border-line-btm` - Bottom border line
- `.cl-border-line-top` - Top border line
- `.cl-curved-corner` - Curved corner element

### Engagement Tracking
- `data-wf-ao-click-engagement-tracking="true"` - Click engagement tracking

### Visibility States (Initial Hidden State)
```css
html.w-mod-js:not(.w-mod-ix3) :is([
  data-hero-pillar], 
  [data-hero-container], 
  [data-hero-header], 
  [hero-content], 
  [data-scroll-text], 
  [data-section-pillar], 
  [data-user-card], 
  .cl-hero-text-child, 
  .cl-border-line-right, 
  .cl-curved-corner, 
  .cl-border-line-left, 
  .cl-border-line-btm, 
  .cl-border-line-top, 
  [scroll="pop-in"], 
  [scroll="text-in"], 
  .cl-filter_child, 
  .cl-super_text.left, 
  .cl-super_text.right, 
  .cs-card_button-tooltip.on-scroll, 
  .cl-icon_parent, 
  .cl-playbtn_wipe, 
  .cl-video_child, 
  .cl-play_icon.top, 
  .cl-play_icon.btm, 
  .cs-card_button-tooltip.play-btn, 
  .plane-img, 
  .cl-super_text.ab-btm, 
  .clouds-bg, 
  .cl-card-bg-one, 
  .cl-card-bg-two, 
  .cl-video_popup, 
  .cl-player, 
  .cl-playbtn_parent.close-btn, 
  .cl-view-item.list, 
  .cl-view-item.gird, 
  .cl-clay-stamp
]) {
  visibility: hidden !important;
}
```

---

## 6. SPECIAL EFFECTS & VISUAL ELEMENTS

### Texture Classes
- `.texture-fingers` - Finger texture pattern
- `.texture-noise` - Noise/grain texture
- `.textures` - General textures container

### Clay Stamp
- `.cl-clay-stamp` - Clay brand stamp element

### Card Backgrounds
- `.cl-card-bg-one` - Primary card background
- `.cl-card-bg-two` - Secondary card background

### Special Styling
- `style="clip-path:url(#myClip)"` - SVG clip-path masking
- `.clip` - Clip utility class

### Image Handling
- `.u-img-cover` - Image cover fit
- `[data-wf--loam---web-library--image-fit--image-fit="cover---center"]` - Cover center fit

---

## 7. ASSETS & RESOURCES

### Favicons
Multiple favicon formats provided:
- 32x32 PNG (light/dark mode)
- 48x48 PNG
- 180x180 Apple Touch Icon
- 192x192 PNG
- 512x512 PNG

### 3D Icons (AVIF format)
- `3d-icon-wire.avif`
- `3d-icon-wave.avif`
- `3d-icon-link.avif`
- `3d-icon-glass.avif`
- `3d-icon-heart.avif`
- `3d-icon-inbound.avif`
- `3d-icon-data.avif`
- `3d-icon-changelog.avif`
- `3d-icon-outbound.avif`
- `3d-icon-blog.avif`

### Feature Images (WebP/AVIF)
- `RevOps.avif`
- `SDR.avif`
- `piechart.avif`
- `Claymation.avif`
- `ent.avif` (Enterprise)
- `agencies.avif`
- `sales.avif`
- `startups.avif`
- `Loop.avif`
- `etl.avif`
- `marketing.webp`
- `plg assist.webp`
- `terrplanning.webp`
- `prospecting.webp`
- `tam.webp`
- `Audiences.webp`
- `image.webp`

### Brand Logos (SVG)
- `sculpt-Logo-Container.svg`
- `openai.svg`
- `Klaviyo.svg`
- `stripe.svg`
- `cursor.svg`
- `Canva.svg`
- `vanta.svg`
- `figma.svg`
- `workday.svg`
- `anthropic.svg`
- `hubspot.svg`
- `Clay primary logo.avif`
- `clay1x1.avif`

### Signal/Feature Icons (PNG)
- `Signals, satellite dish, monitor.png`
- `Chat B.png`
- `Heart Tricolor.png`
- `Signal, News.png`
- `Signal, Title Change.png`
- `Signal, Jobs.png`
- `Youtube.png`
- `Twitter X.png`
- `Linkedin.png`
- `ads-icon 1.png`

---

## 8. WEBFLOW-SPECIFIC CLASSES

### Dynamic Content
- `.w-dyn-list` - Dynamic list
- `.w-dyn-items` - Dynamic items container
- `.w-dyn-item` - Dynamic list item

### Embeds
- `.w-embed` - Embed container

### Inline Blocks
- `.w-inline-block` - Inline block elements

### Lists
- `.w-list-unstyled` - Unstyled list

### Variants (Auto-generated)
- `.w-variant-[uuid]` - Webflow component variants

### Current State
- `.w--current` - Current/active state

---

## 9. RESPONSIVE BREAKPOINTS

Based on utility classes found:
- **Mobile**: Default (no prefix)
- **Medium (Tablet)**: `.u-md-hide`, `.u-md-only`
- **Desktop**: Default visible

---

## 10. ACCESSIBILITY

### Screen Reader Utilities
- `.u-sr-only` - Screen reader only (visually hidden)
- `.u-sr-only-2` - Alternative screen reader only class

### Semantic HTML
- Proper use of `<article>`, `<aside>`, `<details>`, `<figcaption>`, `<figure>`, `<footer>`, `<header>`, `<hgroup>`, `<main>`, `<menu>`, `<nav>`, `<section>`

---

## 11. META & SEO

### Meta Tags
- **Title**: "Clay | Build systems to grow revenue"
- **Description**: "Infrastructure to get any data, run agentic workflows, and launch GTM plays."
- **OG Image**: Clay_Homepage_og-image 1000.png
- **Twitter Card**: summary_large_image

### Structured Data (Schema.org)
- SoftwareApplication type
- AggregateRating: 4.9/5 (1000 reviews)
- Offers: Free 14-day Pro trial
- Reviews from Vanta, Intercom, OpenAI executives

---

## 12. FIGMA TEMPLATE RECOMMENDATIONS

### Frame Setup
1. **Desktop**: 1440px or 1920px width
2. **Tablet**: 834px or 1024px width  
3. **Mobile**: 375px or 390px width

### Grid System
- Use auto-layout with consistent gap values
- Implement the `--unit-gap`, `--unit-h`, `--unit-w` system
- Create responsive constraints for all components

### Component Structure
1. **Typography Styles**: Create text styles for all size/weight combinations
2. **Color Styles**: Set up all brand colors as Figma color styles
3. **Effects**: Create blur, shadow, and texture effects
4. **Components**: Build atomic components for:
   - Buttons (all variants)
   - Cards (dark/light/theme variants)
   - Navigation items
   - Form inputs
   - Video players
   - Icons (with states)
   - Call-outs
   - Logo cards

### Auto-animation Notes
- Document scroll trigger points
- Note initial hidden states for animated elements
- Create prototype interactions for hover/click states

### Library Organization
```
📁 Foundations
  ├── 🎨 Colors
  ├── 🔤 Typography
  ├── 📐 Grid & Layout
  └── ✨ Effects

📁 Components
  ├── 🔘 Buttons
  ├── 📇 Cards
  ├── 🧭 Navigation
  ├── 📹 Video Players
  ├── 🏷️ Call-outs
  ├── 🖼️ Logo Cards
  └── 🎯 CTAs

📁 Sections
  ├── 🦸 Hero
  ├── 📊 Features
  ├── 👥 Customers
  ├── 📰 Updates
  └── 📍 Footer

📁 Templates
  ├── 🏠 Homepage
  └── 📄 Internal Pages
```

---

## 13. KEY DESIGN PATTERNS

### Visual Hierarchy
1. Large mono-spaced headings
2. High contrast (black/white with neon accents)
3. Generous whitespace
4. Card-based content organization

### Interaction Patterns
1. Scroll-triggered reveals
2. Hover states on interactive elements
3. Video backgrounds with custom controls
4. Tabbed interfaces for feature switching

### Brand Expression
1. Monospace typography throughout
2. 3D rendered icons
3. Subtle textures (noise, fingers)
4. Neon accent colors (lemon, blueberry)
5. Clean, technical aesthetic

---

*Documentation generated from clay.com homepage source code analysis*
*Last Updated: Based on site version published August 8, 2026*
