---
name: Heritage Gold & Maroon
colors:
  surface: '#fef8f2'
  surface-dim: '#dfd9d3'
  surface-bright: '#fef8f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f3ed'
  surface-container: '#f3ede7'
  surface-container-high: '#ede7e1'
  surface-container-highest: '#e7e2dc'
  on-surface: '#1d1b18'
  on-surface-variant: '#564240'
  inverse-surface: '#32302c'
  inverse-on-surface: '#f6f0ea'
  outline: '#8a716f'
  outline-variant: '#ddc0bd'
  surface-tint: '#a33c39'
  primary: '#5b050b'
  on-primary: '#ffffff'
  primary-container: '#7a1e1e'
  on-primary-container: '#ff8b84'
  inverse-primary: '#ffb3ae'
  secondary: '#795900'
  on-secondary: '#ffffff'
  secondary-container: '#fdcb58'
  on-secondary-container: '#735500'
  tertiary: '#002f37'
  on-tertiary: '#ffffff'
  tertiary-container: '#004752'
  on-tertiary-container: '#7eb4c1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad7'
  primary-fixed-dim: '#ffb3ae'
  on-primary-fixed: '#410004'
  on-primary-fixed-variant: '#832524'
  secondary-fixed: '#ffdf9e'
  secondary-fixed-dim: '#f1c04e'
  on-secondary-fixed: '#261a00'
  on-secondary-fixed-variant: '#5b4300'
  tertiary-fixed: '#b4ecf9'
  tertiary-fixed-dim: '#98cfdc'
  on-tertiary-fixed: '#001f25'
  on-tertiary-fixed-variant: '#0d4e59'
  background: '#fef8f2'
  on-background: '#1d1b18'
  surface-variant: '#e7e2dc'
  surface-white: '#FFFFFF'
  text-rich-black: '#1D1D1F'
  text-muted: '#6E6E73'
  gold-shimmer: 'linear-gradient(135deg, #C79A2B 0%, #E7C27D 50%, #C79A2B 100%)'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
  headline-xl-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Inter
    fontSize: 19px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  margin-desktop: 80px
  margin-mobile: 20px
  gutter: 24px
  section-gap: 160px
  stack-gap: 32px
---

## Brand & Style

The design system is centered on "Premium Bengali Hospitality," blending the opulence of traditional Purulia weddings with the clinical precision of modern luxury tech. The brand personality is rooted in cultural pride, warmth, and meticulous attention to detail, evoking the emotional response of a high-end invitation.

The design style is **Modern Minimalist with Tactile Accents**. It leverages the generous whitespace and typographic hierarchy seen in high-end consumer electronics (Apple) while introducing "Warm Lighting" through the use of ivory surfaces and glassmorphic overlays. This creates a "Cinematic" digital environment where the photography of the cuisine takes center stage, supported by a sophisticated, structured framework.

## Colors

The palette is a sophisticated trio of Deep Maroon, Royal Gold, and Warm Ivory. 

- **Deep Maroon (#7A1E1E):** Used sparingly for primary actions, structural accents, and high-level headings to maintain its "richness."
- **Royal Gold (#C79A2B):** Reserved for highlights, iconography, and decorative strokes to signify luxury and celebration.
- **Warm Ivory (#FFF9F3):** Replaces standard gray backgrounds to provide a softer, more inviting "Gallery" feel that complements food photography.
- **Pure White (#FFFFFF):** Used for elevated cards and surfaces to create a distinct layer of clarity against the ivory background.

## Typography

The typographic strategy balances editorial elegance with functional clarity. 

- **Headlines:** Playfair Display is used with tight tracking in its larger formats to emphasize the "Luxury Wedding" aesthetic. Large Display sizes should be used for hero statements and section intros.
- **Body:** Inter provides a neutral, utilitarian counterpoint to the serif headings, ensuring that menu details and logistical information remain highly readable.
- **Hierarchy:** Use a significant scale jump between Display headings and Body text to create a sense of prestige. Use Maroon for headlines and a rich black/dark gray for body text to maintain high accessibility.

## Layout & Spacing

This design system utilizes a **12-column fixed grid** for desktop (max-width: 1440px) and a fluid single-column grid for mobile. 

- **Whitespace:** Emulate a luxury brochure by using "aggressive" vertical spacing (160px+) between major sections to allow the eye to rest and focus on one service at a time.
- **Alignment:** Central alignment is preferred for Hero and "Storytelling" sections to evoke a sense of ceremony. Grids for menus and gallery items should follow a strict 3-column or 4-column structure.
- **Reflow:** On mobile, margins reduce to 20px, and large display type scales down aggressively to maintain visual balance without horizontal scrolling.

## Elevation & Depth

Hierarchy is established through **Tonal Layering and Glassmorphism**:

- **Basal Layer:** The Warm Ivory background acts as the canvas.
- **Content Layer:** Cards and containers use Pure White surfaces with "soft" ambient shadows (0px 10px 30px rgba(0,0,0, 0.04)).
- **Glassmorphism:** Navigation bars and overlays (like image captions) utilize a semi-transparent white (rgba(255, 255, 255, 0.7)) with a 20px backdrop blur. This maintains a sense of depth and modern "tech" precision.
- **Interactive Depth:** On hover, interactive cards should slightly lift with a more pronounced shadow and a subtle scale increase (1.02x).

## Shapes

The design system uses a consistent **24px corner radius** (rounded-xl) for all primary containers, cards, and large buttons. This high level of roundedness softens the brand, making it feel more approachable and "warm," akin to high-end hospitality interiors. 

Smaller elements like input fields or chips should scale down to 8px or 12px respectively to maintain a cohesive visual language without looking overly "bubbly."

## Components

- **Buttons:** Primary buttons are pill-shaped or 24px rounded rectangles in Deep Maroon with White text. Secondary buttons use a Gold border (2px) with Gold text.
- **Cards:** Food and menu cards should feature edge-to-edge photography at the top with a 24px radius, transitioning into a White surface below for text descriptions.
- **Input Fields:** Use a subtle Ivory stroke on a White background. Focus states should switch the stroke to Gold.
- **Chips/Badges:** Small, pill-shaped tags in Ivory with Gold text, used for "Signature Dish" or "Chef's Special" labels.
- **Navigation:** A floating glassmorphic bar at the top of the screen, housing the logo in Maroon and links in Inter Medium.
- **Hero Slider:** Full-width cinematic imagery with a Maroon gradient overlay at the bottom to ensure white Playfair Display text remains legible.