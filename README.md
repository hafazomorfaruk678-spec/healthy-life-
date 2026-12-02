# HEALTHY LIFE (হেলদি লাইফ) – Deployment Guide

## Folder structure
```
healthy-life/
├── index.html   # storefront (Home, Products, About, Contact, Privacy, Terms)
├── admin.html   # admin dashboard (login protected)  -> yoursite.vercel.app/admin.html
├── config.js    # your Supabase URL + anon key
├── schema.sql   # database tables, security rules, image bucket, starter data
└── README.md
```
No build step needed. It is plain HTML/JS, so Vercel hosts it for free.

## 1. Supabase (database + login + images)
1. supabase.com > New project (free plan). Save the database password.
2. SQL Editor > New query > paste all of `schema.sql` > Run. This creates tables, security (RLS), the public `images` bucket, your 11 categories and starter text.
3. Authentication > Users > Add user > Create new user: enter YOUR email + a strong password, tick "Auto Confirm User". This is the admin account.
4. Authentication > Sign In / Providers > turn OFF "Allow new users to sign up". Now nobody else can ever become admin.
5. Project Settings > API: copy "Project URL" and the "anon public" key.

## 2. config.js
Replace the two values with your Project URL and anon key. The anon key is meant to be public; security comes from the RLS rules in schema.sql. NEVER use the service_role key.

## 3. Deploy on Vercel
1. Create a free GitHub account > New repository > upload all files from this folder.
2. vercel.com > sign in with GitHub > Add New Project > import the repo.
3. Framework Preset: Other. Leave build settings empty. Click Deploy.
4. Your live site: `https://your-project.vercel.app`. Admin: `/admin.html`.
5. Optional custom domain: Vercel > Settings > Domains.

## 4. First use
Log in at `/admin.html` > ওয়েবসাইট সেটিংস: set your WhatsApp number (e.g. 8801712345678), logo, texts > add banners > add products with photos. Changes appear on the live site immediately (just refresh).
