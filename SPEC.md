# Birthday Website Specification

## Project Overview
- **Project Name**: Juliet's Birthday Website
- **Type**: Single-page responsive birthday website
- **Core Functionality**: Elegant birthday greeting with hidden surprise section
- **Target Users**: Birthday person (Juliet)

## UI/UX Specification

### Layout Structure
- **Hero Section**: Full viewport height, centered title with elegant typography
- **About Section**: Personal message with decorative elements
- **Appreciation Section**: 4 appreciation points in a visually appealing card/grid layout
- **Surprise Section**: Initially hidden, revealed via glowing button click

### Responsive Breakpoints
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

### Visual Design

#### Color Palette
- **Background (Dark)**: `#0d0d0d` (near black)
- **Background Secondary**: `#1a1a1a` (dark gray)
- **Primary (Soft Pink)**: `#e8b4b8` (dusty rose)
- **Accent (Gold)**: `#d4af37` (metallic gold)
- **Accent Light**: `#f4d03f` (bright gold for glows)
- **Text Primary**: `#f5f5f5` (off-white)
- **Text Secondary**: `#c9c9c9` (light gray)

#### Typography
- **Headings**: "Playfair Display", serif - elegant, romantic
- **Body**: "Poppins", sans-serif - clean, modern
- **Hero Title**: 4rem (desktop), 2.5rem (mobile)
- **Section Headings**: 2.5rem (desktop), 1.8rem (mobile)
- **Body Text**: 1.1rem

#### Spacing System
- Section padding: 100px vertical (desktop), 60px (mobile)
- Content max-width: 1000px
- Card gap: 30px

#### Visual Effects
- **Gold glow on buttons**: `0 0 20px rgba(212, 175, 55, 0.6)`
- **Pink glow**: `0 0 30px rgba(232, 180, 184, 0.4)`
- **Subtle gradient overlays**: Linear gradients with dark backgrounds
- **Card backgrounds**: Semi-transparent with blur effect

### Components

#### Hero Section
- Large centered title "Happy Birthday Juliet 🎉"
- Subtitle "A little something just for you..."
- Decorative gold divider below
- Scroll indicator (subtle animation)

#### About Section
- Heading: "A Note for You"
- Personal message paragraph
- Decorative quote styling

#### Appreciation Section
- Heading: "Things I Appreciate About You"
- 4 appreciation cards/points:
  1. "Your beautiful smile that lights up every room"
  2. "Your kind heart and caring nature"
  3. "The way you make even ordinary moments special"
  4. "Your strength, resilience, and grace"

#### Surprise Button
- Text: "Tap for a surprise 🎁"
- Gold glow effect
- Pulse animation
- Cursor pointer

#### Surprise Section (Hidden initially)
- Revealed with smooth fade-in animation
- Additional content/message
- Decorative elements (hearts, stars)

### Animations
- **Fade-in on scroll**: Elements fade in and slide up when entering viewport
- **Hero text**: Subtle floating animation
- **Button glow**: Pulsing glow animation (2s infinite)
- **Scroll indicator**: Bouncing animation
- **Surprise reveal**: Fade in with scale transform
- **Smooth scroll**: CSS scroll-behavior: smooth

## Functionality Specification

### Core Features
1. Smooth scrolling to sections via navigation (if nav exists)
2. Scroll-triggered fade-in animations using Intersection Observer
3. Surprise button reveals hidden section
4. Responsive layout adapts to all screen sizes

### User Interactions
- Click surprise button → reveals hidden section with animation
- Scroll → triggers fade-in animations for sections
- Smooth scroll to anchor links

### JavaScript Functionality
1. Intersection Observer for scroll animations
2. Click event listener for surprise button
3. Toggle hidden class with animation
4. Smooth scroll behavior

## Acceptance Criteria

### Visual Checkpoints
- [ ] Dark background with soft pink and gold accents visible
- [ ] Hero section fills viewport with centered content
- [ ] All text uses Playfair Display or Poppins fonts
- [ ] Cards/points have proper spacing and visual hierarchy
- [ ] Button has visible gold glow effect
- [ ] Animations are smooth (no jank)

### Functional Checkpoints
- [ ] Page loads without errors
- [ ] Scroll animations trigger correctly
- [ ] Surprise button reveals hidden section
- [ ] All sections accessible on mobile devices
- [ ] Smooth scroll works between sections

### Content Checkpoints
- [ ] Title reads "Happy Birthday Juliet 🎉"
- [ ] Subtitle reads "A little something just for you..."
- [ ] All 4 appreciation points displayed
- [ ] Button text is "Tap for a surprise 🎁"