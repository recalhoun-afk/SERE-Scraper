# Southeast RE News – Scrape (No Filter, Styled)

A headlines site that scrapes your specified section pages (when RSS is unavailable) and aggregates them by state/city with a polished UI.

## ✅ What this does
- Scrapes list pages you configured (polite user agent, respects robots.txt) and also supports RSS sources.
- Shows **headlines + short snippets** and links to the original article.
- Clean, modern UI with cards, sticky header, mobile menu.
- Groups sources by **state/city**.
- Fast with Next.js app router + ISR (10 min default).

## 🚀 Quick start
```bash
npm i
npm run dev
```
Visit http://localhost:3000

## 🏗️ Deploy
- Create a Vercel project and import this repo, or upload directly.
- Defaults are fine. Connect your domain in Vercel.

## ⚙️ Configure sources
Edit `lib/sources.ts`. For each `scrape` type source, you can adjust CSS selectors.

## ⚠️ Notes
- This code checks `robots.txt` and **skips disallowed paths**.
- Some sites rotate HTML/CSS; if a selector stops working, update the `selectors` block in `lib/sources.ts`.
