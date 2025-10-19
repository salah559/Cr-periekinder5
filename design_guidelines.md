# Design Guidelines: Crêperie Kinder 5 Website

## Design Approach
**Reference-Based Approach** inspired by premium dessert brands (Kinder, Ferrero Rocher aesthetic) combined with modern café websites like Joe & The Juice and Paris Baguette. The design celebrates indulgence, warmth, and French-inspired elegance.

## Core Design Principles
1. **Appetite Appeal**: Every visual element should evoke desire and comfort
2. **Cultural Fusion**: Blend European café sophistication with Middle Eastern warmth
3. **Multi-lingual Harmony**: Seamless language switching without layout breaks
4. **Premium Accessibility**: Upscale feel while remaining approachable

## Color Palette

**Primary Colors (Dark Mode):**
- Kinder Red: 355 85% 45% (brand hero accent)
- Rich Chocolate: 25 45% 20% (primary backgrounds)
- Warm Caramel: 30 60% 50% (interactive elements)
- Creamy White: 40 30% 95% (text and cards)

**Primary Colors (Light Mode):**
- Kinder Red: 355 85% 50% (brand accent)
- Soft Beige: 35 25% 92% (main background)
- Dark Chocolate: 25 60% 25% (primary text)
- Golden Accent: 40 75% 60% (highlights, CTAs)

**Semantic Colors:**
- Success (orders): 140 60% 45%
- Warning (promo): 45 95% 55%
- Error: 0 70% 50%

## Typography

**Font Stack:**
- Primary: 'Tajawal' (Arabic), 'Poppins' (Latin) - elegant, modern, café-style
- Secondary: 'Playfair Display' for hero headings (French elegance)
- Monospace: 'Courier Prime' for order numbers

**Type Scale:**
- Hero: text-5xl to text-7xl (bold, Playfair Display)
- Section Headers: text-3xl to text-4xl (semibold)
- Product Names: text-xl to text-2xl (medium)
- Body: text-base to text-lg (regular)
- Captions: text-sm (light)

**RTL Support:** Full bidirectional text support with proper Arabic typography rendering

## Layout System

**Spacing Primitives:** Use Tailwind units: 2, 4, 6, 8, 12, 16, 20, 24, 32
- Component padding: p-4 to p-8
- Section spacing: py-16 to py-24 (desktop), py-8 to py-12 (mobile)
- Grid gaps: gap-4 to gap-8

**Container Widths:**
- Full sections: max-w-7xl mx-auto
- Content sections: max-w-6xl
- Forms: max-w-2xl

**Grid Systems:**
- Product cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Menu categories: grid-cols-1 lg:grid-cols-2
- Footer columns: grid-cols-1 md:grid-cols-4

## Component Library

### Navigation
- **Header**: Sticky with blur backdrop, centered logo, language switcher (AR/FR/EN flags), cart icon with badge
- **Mobile Menu**: Full-screen overlay with smooth slide-in animation

### Hero Section
- **Layout**: Full-viewport hero (90vh) with diagonal chocolate gradient overlay
- **Content**: Large Kinder 5 logo, appetizing crêpe with dripping chocolate image (right side), bold headline in three languages, prominent "Order Now" CTA (Kinder red with golden glow)
- **Background**: Warm gradient from chocolate brown to caramel with subtle texture

### Product Cards
- **Structure**: Image (300x250), product name (3 languages stacked), short description, price tag (golden accent), "Add to Cart" button
- **Hover State**: Subtle lift (translateY(-4px)), shadow increase, image slight zoom
- **Badge System**: "New", "Promo", "Best Seller" corner ribbons in Kinder red

### Shopping Cart
- **Style**: Slide-out panel from right (left for RTL), semi-transparent dark overlay
- **Content**: Product thumbnails, quantity controls, subtotal, checkout button with golden gradient

### Forms
- **Input Fields**: Rounded borders (rounded-lg), soft shadows, warm focus rings (caramel color)
- **Labels**: Above inputs, text-sm, medium weight
- **Submit Buttons**: Full-width, Kinder red background, white text, hover lift effect

### Admin Dashboard
- **Layout**: Sidebar navigation (dark chocolate), main content area (soft beige)
- **Order Cards**: White cards with status badges (color-coded), expandable details
- **Data Tables**: Striped rows, sortable headers, action buttons

### Footer
- **Structure**: 4-column grid (mobile stacks)
  - Column 1: Logo + tagline
  - Column 2: Quick links (Menu, Order, About)
  - Column 3: Contact (phone, social icons)
  - Column 4: Newsletter signup
- **Social Icons**: Instagram, WhatsApp, Facebook (hover: Kinder red fill)
- **Copyright**: Center-aligned, small text

## Animations
**Use Sparingly:**
- Hero entrance: Fade-in with slide-up (0.6s ease-out)
- Product cards: Stagger reveal on scroll (0.3s each)
- Cart: Slide-in (0.4s cubic-bezier)
- Button hovers: Scale(1.02) and shadow (0.2s)
- Page transitions: Cross-fade (0.3s)

**Forbidden**: Excessive parallax, spinning elements, bouncing effects

## Images

### Hero Section
**Primary Hero Image**: Professional photo of signature Kinder crêpe with melted chocolate dripping, Kinder bar pieces, strawberries. Positioned on right 60% of hero, diagonal crop blending into chocolate gradient background.

### Product Images
**Menu Items**: High-quality, consistent white/light background, 1:1 ratio, showing product from slight top angle with garnishes visible. Each category needs 4-6 product photos.

### Background Elements
**Section Dividers**: Subtle chocolate swirl patterns, cream textures (opacity 5-10%)

### About Section
**Team/Shop Photo**: Warm-lit interior of shop, or chef preparing crêpe, creates trust and authenticity

### Contact Page
**Embedded Map**: Google Maps showing shop location, custom Kinder red marker

## Responsive Breakpoints
- Mobile: < 768px (single column, larger touch targets)
- Tablet: 768px - 1024px (2 columns, adjusted spacing)
- Desktop: > 1024px (3 columns, full layout)

## Multi-Language Implementation
- **Switcher**: Flag icons in header (🇸🇦 🇫🇷 🇬🇧), dropdown on mobile
- **Text Direction**: Automatic RTL/LTR based on language selection
- **Font Loading**: Conditional font family based on active language
- **No Layout Shift**: Fixed container heights for language-specific content

## Accessibility
- **Contrast**: Minimum 4.5:1 for all text
- **Focus Indicators**: Visible golden ring (2px) on all interactive elements
- **Alt Text**: Descriptive for all product images in all three languages
- **Keyboard Navigation**: Full tab order, escape to close modals
- **Screen Reader**: Proper ARIA labels for cart count, language switcher, order status

## Performance Optimization
- Lazy load product images below fold
- Optimize hero image (WebP format, max 500KB)
- Use CSS transforms for animations (GPU-accelerated)
- Minimize custom fonts (only 2-3 weights)

This design creates a sensory, luxurious experience that makes visitors crave Kinder crêpes while maintaining professional functionality for ordering and administration.