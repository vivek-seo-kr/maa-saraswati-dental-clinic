# Maa Saraswati Dental Clinic — Portfolio Website

A modern, responsive single-page portfolio website for **Maa Saraswati Dental Clinic**, located in Jogiwara, Mcleodganj, Himachal Pradesh. Built with clean HTML, Tailwind CSS, and vanilla JavaScript.

---

## Overview

This website serves as a digital presence for the clinic, showcasing its services, doctor profile, patient reviews, and contact information — all in a single, elegantly designed page.

---

## Features

- **Responsive Design** — Fully mobile-friendly with a hamburger menu for smaller screens
- **Sticky Glassmorphism Navbar** — Blurred, translucent navigation bar that stays fixed on scroll
- **Hero Section** — Full-screen landing with key stats (9+ years experience, 171+ reviews, modern equipment)
- **About Section** — Clinic background and highlights about Dr. Sandeep Verma
- **Services Section** — Six dental services displayed in interactive hover cards
- **Reviews Section** — Verified patient testimonials with a 4.9/5 star rating
- **Contact & Footer** — Address, phone, email, working hours, and social media links
- **Smooth Scrolling** — Native CSS smooth scroll between sections

---

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| [Tailwind CSS](https://tailwindcss.com/) (CDN) | Utility-first styling |
| [Lucide Icons](https://lucide.dev/) (CDN) | Icon library |
| [Google Fonts](https://fonts.google.com/) | Cormorant Garamond & Inter typefaces |
| Vanilla JavaScript | Mobile menu toggle & icon initialization |

> No build tools or package manager required — runs entirely from CDN dependencies.

---

## Sections

1. **Navbar** — Logo, navigation links, and a "Call Now" CTA button
2. **Hero** — Tagline, headline, stats, clinic photo, and appointment booking buttons
3. **About** — Clinic story, doctor profile, and four key highlights
4. **Services** — Root Canal, Dental Crowns, Orthodontics, Tooth Extraction, Traditional Treatment, Modern Equipment
5. **Reviews** — Three patient testimonials with 5-star ratings
6. **Footer / Contact** — Full contact details, working hours, and social links

---

## Getting Started

No installation needed. Simply open the file in a browser:

```bash
open index.html
```

Or serve it locally with any static file server:

```bash
# Python
python -m http.server 8000

# Node.js (npx)
npx serve .
```

Then visit `http://localhost:8000` in your browser.

---

## Clinic Information

| Detail | Info |
|---|---|
| **Clinic Name** | Maa Saraswati Dental Clinic |
| **Doctor** | Dr. Sandeep Verma |
| **Experience** | 9+ Years |
| **Location** | Near Illiterati Cafe, Jogiwara, Mcleodganj, HP 176215 |
| **Phone** | 098164 58110 |
| **Hours** | 9:30 AM – 7:00 PM, Sunday to Sunday |
| **Rating** | 4.9 / 5 (171+ reviews) |

---

## Customization

To update clinic details, edit the relevant sections directly in `index.html`:

- **Phone number** — Search for `tel:09816458110` and replace with the new number
- **Colors** — Modify the Tailwind config block in `<head>` under the `clinic` color palette
- **Images** — Replace the `src` attributes in `<img>` tags with your own image URLs
- **Services / Reviews** — Add or remove card blocks within the Services and Reviews sections

---

## License

© 2026 Maa Saraswati Dental Clinic. All rights reserved.
