# FairFare 🚗🍔
### Gig Worker Transparency Platform

A community platform where rideshare drivers, delivery workers, and passengers can post what they paid or were paid, expose unfair company cuts, and share their stories.

---

## 🚀 Deploy in 15 Minutes (Free)

### Step 1 — Set up the database (Supabase)

1. Go to [supabase.com](https://supabase.com) and create a free account
2. Click **New project** → give it a name like "fairfare" → set a password → click Create
3. Wait ~2 minutes for your project to spin up
4. Go to **SQL Editor** (left sidebar) → click **New query**
5. Copy the entire contents of `supabase_schema.sql` and paste it in → click **Run**
6. This creates all tables and seeds 10 starter posts ✓

Get your credentials:
- Go to **Settings → API** (left sidebar)
- Copy **Project URL** and **anon public** key — you'll need these next

---

### Step 2 — Deploy the app (Vercel)

1. Go to [github.com](https://github.com) → create a new repository called "fairfare"
2. Upload all these files to the repository (or use `git push`)
3. Go to [vercel.com](https://vercel.com) → sign in with GitHub → click **Add New Project**
4. Select your "fairfare" repository → click **Import**
5. Before deploying, click **Environment Variables** and add:
   ```
   NEXT_PUBLIC_SUPABASE_URL     = (your Project URL from step 1)
   NEXT_PUBLIC_SUPABASE_ANON_KEY = (your anon key from step 1)
   ```
6. Click **Deploy** → wait ~2 minutes
7. Your site is live at `https://fairfare-xxxx.vercel.app` 🎉

**To use a custom domain** (like fairfare.app or whatever you choose):
- In Vercel → your project → **Settings → Domains** → add your domain

---

### Step 3 — Add the vote increment function in Supabase (optional but recommended)

In Supabase SQL Editor, run this additional query:

```sql
CREATE OR REPLACE FUNCTION increment_votes(post_id BIGINT)
RETURNS void AS $$
  UPDATE posts SET votes = votes + 1 WHERE id = post_id;
$$ LANGUAGE sql;
```

---

## 🏃 Run locally for testing

```bash
# Install dependencies
npm install

# Copy env file and fill in your credentials
cp .env.example .env.local
# Edit .env.local with your Supabase URL and key

# Start dev server
npm run dev
# Open http://localhost:3000
```

---

## 📁 Project structure

```
fairfare/
├── pages/
│   ├── index.js          # Main app page
│   ├── _app.js           # App wrapper
│   └── api/
│       ├── posts.js      # GET/POST posts
│       ├── stats.js      # Company breakdown stats
│       └── posts/
│           └── [id]/
│               └── vote.js  # Vote on a post
├── components/
│   ├── PostCard.js       # Individual post card
│   ├── PostCard.module.css
│   ├── SubmitModal.js    # Submit new post form
│   └── SubmitModal.module.css
├── lib/
│   └── supabase.js       # Database client
├── styles/
│   ├── globals.css
│   └── Home.module.css
├── supabase_schema.sql   # Run this in Supabase first!
├── .env.example          # Copy to .env.local
├── next.config.js
└── package.json
```

---

## ✨ Features

- **Ride reports** — drivers post customer fare vs. what they received
- **Delivery reports** — delivery workers expose platform cuts
- **Stories** — share positive or negative experiences
- **Visual cut bar** — shows driver % vs. platform % at a glance
- **Company breakdown** — average cuts per platform based on real data
- **State browser** — filter reports by US state
- **Voting** — upvote posts you relate to (IP-based dedup)
- **Search & filter** — by platform, state, type, keyword
- **Dark mode** — automatic

---

## 🛡️ Moderation notes

All posts are anonymous and community-submitted. Consider adding:
- Supabase Row Level Security policies (already enabled)
- A report/flag button (easy to add)
- Admin dashboard via Supabase Table Editor (built-in)

You can view, edit, or delete any post directly in **Supabase → Table Editor → posts**.

---

Built with Next.js + Supabase + Vercel. 100% free tier for the first ~50,000 monthly visitors.
