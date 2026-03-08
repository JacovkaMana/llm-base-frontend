# AGENTS.MD - Personal Website Project

## 1. Project Overview
Build a modern, responsive, single-page application (SPA) personal portfolio website. The site serves as a digital business card and hub for personal information, hobbies, and media consumption history.

Core Philosophy: A fusion of high-tech minimalism and gritty aesthetics. The architecture must allow for seamless addition of new tabs in the future.

## 2. Architecture & Patterns
Framework: React 18+ with TypeScript
Build Tool: Vite
Styling: Tailwind CSS
UI Components: Radix UI primitives with custom styling (shadcn/ui pattern)
Naming Convention:
PascalCase for components (e.g., ProfileCard.tsx)
camelCase for utilities (e.g., formatDate.ts)

## 3. Key Files & Structure
/src
/components
/ui -> Reusable UI component library (Radix based).
/tabs -> Specific components for each main tab content.
/media -> Components specific to the Media/Lists tab.
/config
theme.config.ts -> Central file for all color codes and visual settings.
/lib
utils.ts -> Utility functions (specifically cn() for className merging).
/data
profile.json -> Local data for Resume, Experience, Links.
hobbies.json -> Local data for Hobbies and photo URLs.
media.json -> Local placeholder data for games/anime/movies.
/hooks -> Custom React hooks.
/types -> TypeScript interfaces.
App.tsx -> Main application component.
main.tsx -> Application entry point.

## 4. Dependencies
- **Core:** `react`, `react-dom`
- **Styling:** `tailwindcss`, `postcss`, `autoprefixer`
- **UI Primitives:** `@radix-ui/react-*` (Dialog, Tabs, Dropdown, etc.)
- **Utilities:** `class-variance-authority`, `clsx`, `tailwind-merge`
- **Icons:** `lucide-react`
- **Animation (Optional but recommended):** `framer-motion`

## 5. Design System & Aesthetic

The visual identity is a hybrid of **NieR: Automata's UI** and **VA-11 Hall-A's Cyberpunk Bartender aesthetic**.

### A. General Vibe
- **Atmosphere:** "Tech-Noir." The interface should feel like a high-tech terminal found in a dystopian future.
- **Background:** Deep, matte blacks and dark greys.
- **Texture:** Apply a subtle, full-screen "scanline" overlay or a "CRT noise" shader to mimic an analog monitor.

### B. NieR: Automata Influence (The Structure)
- **Minimalism:** Heavy use of negative space.
- **Typography:** Thin, monospaced fonts (e.g., 'Roboto Mono', 'Share Tech Mono'). Uppercase headers.
- **Brackets:** Use bordered frames `[ ]` or `{| |}` decorations around text blocks.
- **Glitch Effects:** Text should occasionally flicker or distort on hover/transition.

### C. VA-11 Hall-A Influence (The Color & Character)
- **Neon Accents:** Vibrant cyberpunk colors (Magenta, Cyan, Neon Pink) for active elements.
- **Pixel Art:** Use pixel-art styled borders or icons.
- **Liquid/Wobble:** Slight "wobble" animations on elements to create a relaxed digital atmosphere.

### D. Color Configuration Strategy
**Requirement:** Hardcoding colors in CSS/Components is strictly forbidden. All colors must be defined in `/src/config/theme.config.ts`.

**Example `theme.config.ts`:**
```typescript
export const theme = {
  colors: {
    background: '#0d0d0d',
    primaryText: '#e0e0e0',
    accentNeonPink: '#ff2a6d',
    accentCyan: '#05d9e8',
    glitchRed: '#ff3333',
    border: '#333333',
  },
  fonts: {
    main: "'Roboto Mono', monospace",
  },
};
```
These values must be mapped to Tailwind CSS variables so classes like bg-background work globally.

## 6. Feature Specifications

### A. Navigation System
Type: Tab-based navigation.

Style: Minimalist, game-menu style.

Active State: Glows with a Neon Accent (from config) and displays a glitch animation.

Behavior: Clicking a tab swaps content using a "Glitch Slice" transition.

### B. Tab 1: Main (Profile & Resume)
Content:

Header: Profile picture with a pixelated/glitchy border.

Resume: Vertical timeline. The line uses a neon color from config.

Contact Links: Displayed as text commands (e.g., > LINK: STEAM).

Hover: Text shakes/glitches and turns neon.

Behavior: Mail opens mailto:. Discord copies to clipboard. Steam/Telegram open new tabs.

Data Source: src/data/profile.json.

### C. Tab 2: Hobbies & Life
Content:
Hobbies list with headers like > SYSTEM_DATA: HOBBIES.

Photo Gallery: Grid of images.

Styling: Images have a "CRT monitor" frame. Hover brightens scanlines.

Data Source: src/data/hobbies.json.

### D. Tab 3: Media Library
Layout: Grid of cards looking like "database entries."

Filters: Toggle switches (ON/OFF) for Games, Anime, Movies, Books.

Data Strategy: Current: Static JSON import (src/data/media.json).

Future: API fetch.

Implementation: Create src/hooks/useMediaData.ts to handle data fetching logic abstractly.

## 7. Development Guidelines & Gotchas
Class Merging: Always use the cn() utility from src/lib/utils.ts when merging Tailwind classes.

```typescript
// Example
import { cn } from "@/lib/utils";
const buttonClass = cn("base-class", condition && "conditional-class");
```
Accessibility: Components follow Radix UI patterns. Ensure all interactive elements are keyboard accessible and use proper ARIA attributes provided by Radix primitives.

Component Customization: Components in src/components/ui/ are meant to be customized. Style them to match the Glitch/Cyberpunk aesthetic (add scanline overlays, specific borders, neon focus rings).

Theme Adherence: Never hardcode hex codes (e.g., text-[#ff2a6d]) directly in components. Use semantic names mapped in the config (e.g., text-accent).

Scalability: The tab system must be dynamic. To add a new tab, the developer should only need to add an object to the tabsConfig array in App.tsx and create the corresponding component.