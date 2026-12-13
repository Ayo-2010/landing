# Construction Landing Page

A multi-page marketing site for a construction company, built with **Vue 3**,
**Vite**, **Pinia** and **Vue Router**. This repository is the site itself — the
app lives in the [`construction/`](construction) folder, which is where you run
the build commands.

[![Construction homepage](docs/preview.jpg)](https://constructionwebsite-chi.vercel.app)

**Live:** https://constructionwebsite-chi.vercel.app

> Front-end only. Projects, testimonials, awards, articles and job listings are
> sample content in `src/data/*`. There is no CMS, form backend or authentication.

## Screenshots

### Homepage
![Homepage](./assets/screenshots/homepage.png)

### Mobile view
![Mobile view](./assets/screenshots/mobile.png)

## The problem

A construction firm wins work on the strength of past projects, but its site is
usually a single page of stock photos. A prospective client wants to see
completed work by sector, read about the process, meet the team and get in touch;
a job-seeker wants open roles; a journalist wants recent news.

This site gives each of those a real route: a portfolio filterable by sector,
service detail pages, a process walkthrough, testimonials, careers, news
articles and a contact page — all driven from data files instead of hardcoded
markup.

## Stack

Vue 3 (Composition API) with Vite; Vue Router for the page routes; Pinia for
shared state; `vue3-carousel` for the testimonial/portfolio carousels; Lucide for
icons. Content and copy live under `construction/src/data/*`. See
[`construction/README.md`](construction/README.md) for the default Vite notes.

## What I'd do next

1. **Add a form backend.** Contact and career applications currently stop at the
   browser; they need an endpoint, spam protection and a delivery receipt.
2. **Connect a CMS.** Projects, news and roles are typed data files — good for a
   demo, but a non-developer cannot add a new project without a deploy.
3. **Replace rating badges with real reviews.** The star ratings and testimonial
   quotes are illustrative; they should be sourced from actual clients before
   launch.
4. **Compress and lazy-load imagery.** Portfolio images are the heaviest asset on
   the page; responsive `srcset` and modern formats would cut first load.
5. **Add analytics and SEO checks.** Per-page metadata, Open Graph images and a
   sitemap, then verify Core Web Vitals on a mobile connection.

---

## Running the app

The application is in `construction/`:

```bash
cd construction
npm install
npm run dev        # development server
npm run build      # production build
npm run preview    # serve the production build
```
