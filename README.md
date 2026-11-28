# Buzzer Restaurant

A full-stack restaurant ordering and management platform. Customers browse restaurants and products, order, and track; restaurant admins manage menus, categories, and orders from a dashboard.

**Live demo:** https://buzzer-restaurant.vercel.app/

## Repository structure

| Path | What it is |
| --- | --- |
| `client/buzzerrestaurant` | Next.js 16 + React 19 web app (PWA-ready, mobile-first), customer storefront and admin dashboard |
| `server/buzzer-backend` | Node.js + Express 5 REST API: Firebase Authentication, Prisma ORM, MySQL, Cloudinary image uploads |
| `API_DOCUMENTATION.md` | Full REST API reference (auth, restaurants, products, categories, orders, reviews, search, admin) |

## Features

- Phone/OTP authentication (Firebase Auth)
- Restaurant discovery with geolocation, categories, and search
- Product catalog with images, offers, and featured products
- Cart, checkout, and live order tracking
- Product reviews and ratings
- Admin dashboard: manage restaurants, products, categories, orders, and users
- Multi-language support (next-intl)

## Tech stack

- **Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS, TanStack Query, Firebase Auth, Framer Motion, next-intl, Zod
- **Backend:** Node.js, Express 5, Prisma 6, MySQL 8, Firebase Admin, Cloudinary, Joi

## Getting started

1. **Backend:** see `server/buzzer-backend/README.md` for environment variables, Prisma setup, and scripts.
2. **Frontend:** see `client/buzzerrestaurant/README.md` for environment variables and scripts.

## Demo credentials

👤 User Account: 01234567890

🛡️ Admin Account: 01090378387 (Has full dashboard access)

🔑 OTP for both: 123456
