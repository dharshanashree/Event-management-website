# Pop and Plan — Event Management Website

A full-stack event management website: visitors can explore event types (wedding, birthday, baby shower, puberty function, corporate), browse services and a gallery, read testimonials, and submit an enquiry. Enquiries are stored in a database and managed from an admin dashboard.

## Features
- Cinematic landing experience with event-type selection and booking panel
- Services, gallery, testimonials, about and contact pages
- Enquiry form saved to PostgreSQL (PGlite locally, Neon in production)
- Admin dashboard to view enquiries and update their status

## Tech stack
React 19, TanStack Start/Router, TypeScript, Tailwind CSS, Zod, Better Auth, PostgreSQL (PGlite / Neon), Vite

## Run locally
```bash
npm install
npm run dev
```

> Demo content (reviews, contact details, social links) is placeholder data. The admin dashboard uses hardcoded demo credentials and should be replaced with real authentication before any production use.
