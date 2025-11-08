# JCB TechHub — Coming Soon

Modern gradient landing page built with **Next.js + TailwindCSS**. Deployed on **Vercel**.

## Quick Start

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm start
```

## Deploy (Vercel)

1. Create a GitHub repository and push this project.
2. In Vercel, **Import Project** → select the repo → Framework preset: **Next.js**.
3. After first deploy, add your domain:
   - `jcbtechhub.com` (apex) → A record to `76.76.21.21` at IONOS
   - `www.jcbtechhub.com` → CNAME to `cname.vercel-dns.com`
4. Wait for DNS to propagate and issue SSL automatically.

## Edit Text

Open `app/page.tsx` and change the copy as needed.