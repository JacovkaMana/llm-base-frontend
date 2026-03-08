# Directory Context: src/components/ui

Purpose
Contains reusable UI components built with Radix UI primitives and styled with Tailwind CSS. This is a component library following shadcn/ui patterns.

Architecture & Patterns
- Naming Convention: PascalCase for component files (e.g., Button.tsx, Dialog.tsx)
- Export Strategy: Named exports, each component in its own file
- Styling: Tailwind CSS with CSS variables for theming
- Component Patterns: Uses Radix UI primitives for accessibility

Key Files
- button.tsx: Primary button component
- dialog.tsx: Modal dialog component
- input.tsx: Text input component
- card.tsx: Card container component
- [component].tsx: Additional UI components (50+ total)

Dependencies
- @radix-ui/react-* (primitives for accessibility)
- tailwindcss
- class-variance-authority (for variant management)
- clsx & tailwind-merge (for className merging)

Notes / Gotchas
- Components use the cn() utility from src/lib/utils.ts for merging Tailwind classes
- Most components accept a "asChild" prop for composition with Radix primitives
- Components are designed to be copied into projects rather than imported as a library