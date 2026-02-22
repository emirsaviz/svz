# Circle

## Overview
Circle is a global networking app for entrepreneurs and startup founders. It features a radar map view showing users worldwide, a feed, messaging, and user profiles. Built as a frontend-focused React application with real user data sourced from signups.

## Tech Stack
- **Frontend**: React 19, TypeScript, Vite 7, Tailwind CSS 4
- **UI Components**: Radix UI primitives, shadcn/ui style components
- **Mapping**: Leaflet / React-Leaflet
- **Routing**: Wouter
- **Animations**: Framer Motion
- **Server (production)**: Express serving static files
- **Package Manager**: pnpm

## Design System
- **Background**: #0D0D0D (OLED Black)
- **Cards/Inputs**: #1A1A1A
- **Primary Orange**: #FF6A00 (top) to #B93E00 (bottom gradient)
- **Headlines**: #FFFFFF
- **Subtitles/Body**: #BFBFBF
- **Dividers/Icons**: #666666
- **Accent**: Emerald for online status

## Project Structure
```
client/              # Frontend React app
  index.html         # Entry HTML
  public/            # Static assets (favicon, manifest)
  src/
    components/      # React components
      ui/            # Reusable UI primitives (shadcn-style)
    contexts/        # React contexts (ThemeContext)
    data/            # Real user data (mockUsers.ts — 35 users from signups)
    hooks/           # Custom hooks
    lib/             # Utility functions
    pages/           # Page components (RadarMap, Feed, Messages, Profile)
    App.tsx          # Main app with routing
    main.tsx         # Entry point
    index.css        # Global styles + design tokens
    const.ts         # Constants
server/              # Production Express server
  index.ts           # Static file serving + SPA routing
shared/              # Shared constants between client/server
  const.ts
patches/             # Patched dependencies
vite.config.ts       # Vite configuration (port 5000, all hosts allowed)
```

## Development
- Dev server: `pnpm dev` (runs Vite on port 5000)
- Build: `pnpm build` (Vite build + esbuild server bundle)
- Production: `node dist/index.js` (Express serves built files)

## Key Configuration
- Vite dev server runs on port 5000, host 0.0.0.0, with all hosts allowed for Replit proxy
- Production server defaults to port 5000

## Recent Changes
- Replaced 50 ghost/mock users with 35 real user profiles from SQL signup data
- Users are globally distributed (Mumbai, Shanghai, Istanbul, London, New York, Paris, Lagos, etc.)
- Radar map now opens at global zoom level (zoom 3) with city quick-jump buttons (Global, Istanbul, London, New York, India)
- User profiles include stage (Idea Phase, MVP, Pre-Revenue, Scaling) and lookingFor fields
- Updated entire color theme from slate/indigo to OLED Black (#0D0D0D) + 3D Orange (#FF6A00) palette
- Feed posts and conversations reference real user IDs
- UserDrawer shows stage badges and "Looking for" tags
