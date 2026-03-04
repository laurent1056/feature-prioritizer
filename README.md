# Feature Prioritization Assistant
### PM Toolkit — App 5 of 5

Scores and ranks a product feature backlog using RICE, ICE, or MoSCoW frameworks. Accepts free-text paste or structured item input. Outputs a scored ranked table, Now/Next/Later recommendation grid, and an exec-ready stakeholder summary.

Built to reflect live service PM decision-making from Topps Digital (MLB BUNT, NFL BUNT) — $0 to $30M revenue, managing competing feature requests across retention, monetization, and content teams.

**Powered by:** Claude (Anthropic) · Deployed on Vercel

---

## Deploy in 5 Steps

### 1. Create a Vercel account
[vercel.com](https://vercel.com) — free, no credit card needed.

### 2. Push to GitHub
```bash
cd feature-prioritizer
git init && git add . && git commit -m "Initial commit"
gh repo create feature-prioritizer --public --push
```

### 3. Import to Vercel
[vercel.com/new](https://vercel.com/new) → Import repo → Deploy

### 4. Add your API key
Settings → Environment Variables → `ANTHROPIC_API_KEY` → your key → Save

### 5. Redeploy
Deployments → latest → Redeploy → live at `https://feature-prioritizer.vercel.app`

---

## Project Structure
```
feature-prioritizer/
├── api/generate.js
├── public/index.html
├── vercel.json
└── README.md
```

## Local Dev
```bash
npm i -g vercel && vercel dev
```
