# CorporatesFuture (C4) Website Implementation Plan

The goal is to build a premium, dynamic web application for CorporatesFuture (C4), a digital marketing partner. The website will feature a celestial "moon and stars" theme replacing the elements from the provided reference images. It will include several pages: Home, About Us, Services, Portfolio, Contact Us, and Blog.

## User Review Required

> [!WARNING]
> Please review the design aesthetics and the page structure proposed below. Does the "moon and stars theme" mean a dark-mode first design with celestial elements like glowing stars, moon illustrations, and dark blue/purple gradients? Let me know if you have specific color preferences.

## Proposed Changes

### Tech Stack
- **Framework**: React.js (via Vite)
- **Routing**: `react-router-dom` for handling page navigation.
- **Styling**: Vanilla CSS utilizing modern features like CSS Variables, Grid, Flexbox, glassmorphism effects, and CSS animations.
- **Assets**: I will utilize the `generate_image` tool to create beautiful, custom 'moon and stars' themed web illustrations to populate the pages, ensuring we don't use generic placeholders.

### Design System & Theme
- **Theme**: "Night Sky / Celestial" (Dark Mode by default).
- **Colors**: Deep Midnight Blues (`#0B0C10`), Starlight Whites/Silvers (`#C5C6C7`), and vibrant neon accents (like vibrant cyan or glowing purple to match the dynamic digital marketing vibe).
- **Typography**: Modern sans-serif (e.g., 'Inter' or 'Outfit' from Google Fonts) for a sleek, corporate yet innovative feel.
- **Animations**: Subtle floating animations for celestial bodies, smooth fade-ins on scroll, and interactive hover effects on buttons and cards.

### Pages & Content Architecture

#### 1. Global Components
- **Navigation Bar**: Glassmorphic, sticky top bar with the C4 logo and links to all pages.
- **Footer**: Contains summary info, quick links, contact details, and social icons.

#### 2. Home Page
- Hero section with a dynamic "moon and stars" background.
- High-level overview of CorporatesFuture.
- Quick links/preview of Services and About Us.

#### 3. About Us Page
- **Content Integrated**: Vision, Mission, Industries We Serve, and "Why Choose CorporatesFuture?".
- **Layout**: Staggered text and image sections, utilizing premium typography and glowing border effects.

#### 4. Services Page
- **Content Integrated**: Service Catalogue (Digital Foundation Suite, Growth Acceleration Suite, Enterprise Authority Suite, High-Impact Campaign Suite, Add-On Power Boosts).
- **Layout**: Interactive grid of service cards. Hovering over a suite will reveal its deliverables, metrics, and investment details with smooth transitions.

#### 5. Portfolio, Contact Us, Blog Pages
- Skeleton structures set up for now, ready for the next prompt details as requested ("just create web pages in different i will add next prompt").

## Open Questions

> [!IMPORTANT]
> 1. Do you want me to proceed with scaffolding the Vite + React application and setting up this architecture?
> 2. For the Logo, since I see the "C4" image attached, I can write it out as a stylized text logo or attempt to recreate the shapes using CSS/SVG for now until you drop the actual asset into the project folder. Is that acceptable?

## Verification Plan
1. **Automated / Build**: Run `npm run dev` and ensure the project compiles without errors.
2. **Visual Check**: Utilize the browser subagent to capture a screenshot of the Home, About Us, and Services pages to confirm the celestial theme and premium CSS styling are applied correctly.
