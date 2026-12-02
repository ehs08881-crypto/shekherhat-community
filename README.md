# Shekherhat Expat Community — Prototype v1

A responsive bilingual (Bangla/English) website prototype with an installable-PWA foundation.

## Files
- `index.html` — homepage, service directory, language toggle, demo membership form
- `manifest.webmanifest` — PWA metadata
- `sw.js` — basic static asset cache
- `icon.svg` — simple placeholder brand icon

## Run locally
Open `index.html` in a browser. For PWA/service-worker testing, serve the folder over HTTPS or localhost (for example with VS Code Live Server).

## Important: prototype only
The membership form is intentionally a front-end demonstration. It does **not** transmit or save personal data. Do not collect real member details, phone numbers, blood-group data, donations, or job applications until a secure backend and privacy controls are implemented.

## Recommended next production steps
1. Create a Supabase project and configure authentication (email verification, password reset, admin role).
2. Create database tables for profiles, posts, jobs, events, aid cases, donation ledger, businesses, scholarships, and opt-in blood donor records.
3. Enable Row Level Security on every table; members may edit only their own permitted profile fields. Only admins may approve members and publish content.
4. Keep phone numbers, exact addresses, health-related data, and donor contact details private by default. Obtain explicit consent and provide deletion/export procedures.
5. Add an audit log and public, read-only donation reports. Never publish bank credentials or sensitive donor information.
6. Connect the frontend to the backend, test access rules, backups, abuse reporting, and moderation.
7. Deploy to a free hosting tier and test the PWA on Android. A custom domain and app-store distribution may cost money.

## Branding
Name: Shekherhat Expat Community / শেখেরহাট প্রবাসী কমিউনিটি  
Tagline: এক গ্রাম, এক পরিবার, বিশ্বজুড়ে এক বন্ধন।  
Audience: people connected to Shekherhat, including expatriates and village residents.  
Languages: Bangla and English.
