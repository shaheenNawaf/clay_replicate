# Clay Homepage - Astro Components

This is a complete Astro project that replicates the Clay homepage, broken down into reusable components.

## Project Structure

```
clay-astro/
├── public/
│   └── styles.css          # Global styles
├── src/
│   ├── components/
│   │   ├── Navbar.astro    # Navigation bar component
│   │   ├── Hero.astro      # Hero section with video
│   │   ├── TrustedBy.astro # Logo grid of trusted companies
│   │   └── Footer.astro    # Footer with links and CTAs
│   ├── layouts/
│   │   └── BaseLayout.astro # Base HTML layout
│   └── pages/
│       └── index.astro     # Homepage
├── astro.config.mjs        # Astro configuration
└── package.json            # Dependencies and scripts
```

## Components Breakdown

### 1. **Navbar.astro**
- Sticky navigation bar with logo
- Main navigation links (Product, Solutions, Resources, Company, Pricing)
- CTA buttons (Log in, Get a demo, Start free trial)
- Responsive design ready

### 2. **Hero.astro**
- Eyebrow text
- H1 heading with balanced text wrapping
- Description paragraph
- Primary and secondary CTA buttons
- Video/media placeholder for hero visual

### 3. **TrustedBy.astro**
- Section title
- Grid of company logos
- Hover effects on logos
- Configurable logo array

### 4. **Footer.astro**
- Call-to-action section with buttons
- Link columns (Product, Solutions, Resources, Company)
- Social media links
- Legal information and copyright

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
cd clay-astro
npm install
```

### Development

```bash
npm run dev
```

The site will be available at `http://localhost:4321`

### Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Customization

### Adding More Sections

Create new components in `src/components/`:

```astro
---
// src/components/Features.astro
interface Feature {
  title: string;
  description: string;
  icon: string;
}

const features: Feature[] = [
  { title: "Feature 1", description: "Description 1", icon: "🚀" },
  // ...
];
---

<section class="section_features">
  <div class="container-regular">
    {features.map((feature) => (
      <div class="feature-card">
        <div class="feature-icon">{feature.icon}</div>
        <h3>{feature.title}</h3>
        <p>{feature.description}</p>
      </div>
    ))}
  </div>
</section>

<style>
  /* Component-specific styles */
</style>
```

Then import and use in your page:

```astro
import Features from '../components/Features.astro';

<BaseLayout title="Page Title">
  <Navbar />
  <main>
    <Hero />
    <Features />
  </main>
  <Footer />
</BaseLayout>
```

### Styling

Global styles are in `public/styles.css`. Each component can also have its own scoped styles using Astro's `<style>` tag.

## License

MIT
