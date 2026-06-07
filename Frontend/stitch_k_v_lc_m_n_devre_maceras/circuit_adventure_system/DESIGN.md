---
name: Circuit Adventure System
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#d0c6ab'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#999077'
  outline-variant: '#4d4732'
  surface-tint: '#e9c400'
  primary: '#fff6df'
  on-primary: '#3a3000'
  primary-container: '#ffd700'
  on-primary-container: '#705e00'
  inverse-primary: '#705d00'
  secondary: '#ffb77b'
  on-secondary: '#4d2700'
  secondary-container: '#7a4100'
  on-secondary-container: '#ffb270'
  tertiary: '#f2f6ff'
  on-tertiary: '#213243'
  tertiary-container: '#cadbf2'
  on-tertiary-container: '#4f6073'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe16d'
  primary-fixed-dim: '#e9c400'
  on-primary-fixed: '#221b00'
  on-primary-fixed-variant: '#544600'
  secondary-fixed: '#ffdcc2'
  secondary-fixed-dim: '#ffb77b'
  on-secondary-fixed: '#2e1500'
  on-secondary-fixed-variant: '#6d3a00'
  tertiary-fixed: '#d2e4fb'
  tertiary-fixed-dim: '#b7c8de'
  on-tertiary-fixed: '#0b1d2d'
  on-tertiary-fixed-variant: '#38485a'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
  body-lg:
    fontFamily: Lexend
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Lexend
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Lexend
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  edge-margin: 16px
  gutter: 12px
---

## Brand & Style

The brand personality is high-energy, inquisitive, and "electrically" encouraging. It targets primary and middle school students, transforming complex engineering concepts into a playful, heroic journey. 

The design style is a hybrid of **Comic Book** and **Tactile Engineering**. It utilizes thick, bold outlines, "inked" shadows, and a saturated color palette to create a world that feels both scientific and whimsical. The UI should feel like a physical laboratory kit found within the pages of a comic book—approachable, interactive, and indestructible. 

The emotional response should be one of "Sparking Curiosity"—where every interaction feels like completing a circuit or powering up a machine.

## Colors

The palette is driven by the materials of an electrical engineer’s workbench:
- **Electric Yellow (Primary):** Used for interactive elements, highlights, and "powered-on" states. It represents energy and success.
- **Copper Orange (Secondary):** Used for "wiring" pathways, connectors, and secondary actions. It provides a warm, grounded contrast to the yellow.
- **Deep Blueprint Blue (Background/Base):** The primary canvas color. It mimics technical drawings and provides a high-contrast backdrop for the vibrant primary colors.
- **Chalk White (Neutral):** Used for instructional text and icons to ensure maximum legibility against dark backgrounds.

The default mode is **Dark**, utilizing the Blueprint Blue to reduce eye strain during long educational sessions.

## Typography

This design system uses two sans-serif families to balance playfulness with extreme readability:
- **Plus Jakarta Sans** is used for headlines. Its modern, slightly rounded geometric forms feel friendly and optimistic.
- **Lexend** is used for all body text and labels. Specifically designed to improve reading proficiency, it is ideal for an educational context involving young learners.

Text should rarely be pure white; use **Chalk White** to maintain the "blueprint" aesthetic. Headlines should utilize "Heavy" or "Extra Bold" weights to stand out against busy backgrounds.

## Layout & Spacing

The layout follows a **Fluid Grid** model optimized for mobile devices. 
- **Grid:** A 4-column grid for portrait mobile, expanding to 6 columns for landscape.
- **Margins:** 16px side margins ensure content doesn't hit the screen edges.
- **Rhythm:** Spacing follows a 4px baseline. Use 16px (sm) for internal component padding and 24px (md) for vertical rhythm between sections.

The background should feature a subtle 24px fixed-size blueprint grid overlay, giving the user a sense of scale and alignment as they place "components" in the game.

## Elevation & Depth

Visual hierarchy is achieved through **Comic-Style Skeuomorphism** rather than realistic shadows.
- **Hard Offsets:** Instead of soft blurs, use solid color offsets (usually 4px or 8px) in a darker shade of the element's color to create a "pressable" depth.
- **Thick Outlines:** Every container and interactive element must have a 2px or 3px solid border (Blueprint Blue #0D161E) to separate it from the background.
- **Tonal Tiers:** Surfaces "closer" to the user should be lighter. Background is #1A2B3C, while floating cards or toolboxes should be a slightly lighter navy to imply stacking.

## Shapes

The shape language is **Rounded and Robust**. 
- A base radius of **0.5rem (8px)** is used for standard components (buttons, chips).
- Larger containers like "Experiment Cards" use **1rem (16px)** to feel safe and friendly.
- Avoid sharp 0px corners entirely to maintain the "cartoon" feel. 
- Icons for components (Battery, Bulb) should be encased in circular frames to mimic physical tokens.

## Components

### 1. Comic-Style Buttons
Buttons must look "squishy" and tactile. They feature a 4px bottom-offset "shadow" in a darker shade. When pressed, the button should translate 2px downward on the Y-axis to simulate a physical click.
- **Primary:** Electric Yellow with a Dark Gold offset.
- **Secondary:** Copper Orange with a Terracotta offset.

### 2. Battery Progress Indicators
Progress bars are styled as horizontal AA batteries. The "charge" level uses Electric Yellow for the fill, while the "empty" portion is a translucent Blueprint Blue. The fill should animate with a slight "flicker" or glow.

### 3. Circuit Chips (Selection)
Used for selecting tools or parts. These are small, rounded squares with a thick border. When selected, the border changes from Copper Orange to Electric Yellow with a "pulsing" outer glow.

### 4. Lab Cards
Instructional cards use a "Whiteboard" aesthetic—Chalk White background with Blueprint Blue text and a 3px border. These are used for narrative dialogue or step-by-step experiment instructions.

### 5. Interaction Icons
Circuit components (Bulb, Switch, Wire, Battery) must be illustrated in a clean, vector-cartoon style. Use Copper Orange for "inactive" states and Electric Yellow with a glow effect for "active/powered" states.