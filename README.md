# SachCheck 🛡️ — AI Fact Checker

India's free AI-powered fact-checking platform.

## Quick Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Create `.env.local` file
```
GEMINI_API_KEY=your_key_here
```

### 3. Run locally
```bash
npm run dev
```
Open: http://localhost:3000

---

## Deploy to Vercel (Free)

1. Push this folder to GitHub
2. Go to vercel.com → New Project → Import GitHub repo
3. Add Environment Variable: `GEMINI_API_KEY` = your key
4. Click Deploy ✅

---

## AdSense Setup (After Approval)

1. Uncomment the `<script>` tag in `app/layout.tsx`
2. Replace `ca-pub-XXXXXXXXXXXXXXXX` with your Publisher ID
3. In `app/page.tsx`, replace each `<AdSlot>` placeholder with real `<ins>` tags
4. Redeploy on Vercel

---

## Tech Stack
- Next.js 15 (App Router)
- Tailwind CSS
- Google Gemini 1.5 Flash
- Lucide React Icons
