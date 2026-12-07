# Guider — Home, Login and Sign up

React + Vite + Tailwind v4 front end for the Guider team project. This copy has only the first three pages built: Home, Login and Sign up.

The styling uses the team design system file as `src/index.css`, so the pages pick up the same colours, fonts and radius tokens as the team app.

## Run it locally

```bash
npm install
npm run dev          # http://localhost:5173
```

## Build

```bash
npm run build        # output goes to dist/
npm run preview      # check the built version
```

## Pages

| Page | Route |
| --- | --- |
| Login | `#/` (the app opens here) and `#/login` |
| Home | `#/home` |
| Sign up | `#/signup` |

## Structure

```
src/
  components/   Navbar, Footer, AuthHero, PlaceCard, SearchBar, SectionHeader
  data/         places.js (the demo data Home uses)
  lib/          api.js (login and sign up calls), version.js (build label)
  pages/        Home.jsx, Login.jsx, Signup.jsx
  index.css     the design system: @theme tokens from the team file, plus the
                shared classes btn-primary, btn-outline, btn-soft, card, input,
                eyebrow and the Material Symbols helper
  main.jsx      imports index.css and wraps the app in HashRouter
vite.config.js  React plugin + @tailwindcss/vite (there is no tailwind.config.js
                and no postcss.config.js in Tailwind v4)
public/img/          logo, hero photos and place photos
```

## Design system

The theme is the team's `index.css`: `:root` holds the raw values and `@theme inline` maps them to Tailwind names, so classes like `bg-primary`, `text-ink`, `text-ink-soft`, `bg-surface`, `bg-footer`, `text-gold`, `border-outline`, `bg-muted2` and `rounded-lg` all read from the same tokens. Keep new colours out of the pages and add tokens here instead.

The shared classes live in the same file, inside `@layer components` (and the three shadow utilities use `@utility`). `src/main.jsx` imports the file once, so every page can use the classes.

Brand colours: primary `#006B5A`, ink `#002425`, footer `#0B4044`, gold `#F4B446`. Fonts: Plus Jakarta Sans, Caveat for the handwritten accents. This copy loads both from Google Fonts in `index.html`; in the team app `next/font` sets `--font-jakarta` and `--font-caveat`, so the two lines at the top of the added block in `index.css` can be dropped there.

## Login without a backend

There is no backend in this copy. When the API is not reachable, the login and sign up pages start a demo session in the browser, so the flow can be clicked through with any email and password.

## Not built yet

Explore, Hidden gems, Place page, Saved, AI planner, Your plan, Trip, Checkout, Booking, Live GPS, QR pass, Contact, Chat, Profile, Activity, and the Node backend that was in `server/`. Links to those routes (in the navbar and on Home) point at addresses that do not exist yet, so they go back to Home for now.

The photos in `public/img/` are placeholders from free stock.
