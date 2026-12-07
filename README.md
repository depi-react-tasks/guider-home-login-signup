# Guider — Home, Login and Sign up

React + Vite + Tailwind front end for the Guider team project. This copy has only the first three pages built: Home, Login and Sign up.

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
  index.css     shared classes: btn-primary, btn-outline, btn-soft, card, input, eyebrow
  main.jsx      imports index.css and wraps the app in HashRouter
tailwind.config.js   the design system: colours, fonts, radius, shadows
public/img/          logo, hero photos and place photos
```

## Design system

Colours, fonts, radius and shadows are in `tailwind.config.js`. The shared classes are in `src/index.css`, inside `@layer components`. `src/main.jsx` imports that file once, so every page can use the classes.

Brand colours: primary `#006B5A`, ink `#002425`, deep `#0B4044`, gold `#F4B446`. Fonts: Plus Jakarta Sans, Caveat for the handwritten accents.

## Login without a backend

There is no backend in this copy. When the API is not reachable, the login and sign up pages start a demo session in the browser, so the flow can be clicked through with any email and password.

## Not built yet

Explore, Hidden gems, Place page, Saved, AI planner, Your plan, Trip, Checkout, Booking, Live GPS, QR pass, Contact, Chat, Profile, Activity, and the Node backend that was in `server/`. Links to those routes (in the navbar and on Home) point at addresses that do not exist yet, so they go back to Home for now.

The photos in `public/img/` are placeholders from free stock.
