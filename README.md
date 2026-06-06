# Jupiter S Bot 🪆🌿

Instagram post generator for **Rumaal** and **Safra** brands.  
Canvas: **1080 × 1350 px** · Master templates stored permanently on **Supabase Storage**.

---

## 📁 Project Structure

```
jupiter-s-bot/
├── server/
│   └── index.js        ← Express backend (Supabase Storage API)
├── public/
│   └── index.html      ← Frontend bot UI
├── package.json
├── render.yaml         ← Render.com deploy config
└── README.md
```

---

## 🛠 One-Time Supabase Setup (do this first)

### 1. Create a Supabase project
- Go to https://supabase.com → New Project
- Choose a name (e.g. `jupiter-s-bot`) and a strong password
- Select a region close to you

### 2. Create the Storage bucket
- In your Supabase dashboard → **Storage** → **New bucket**
- Name it exactly: `jupiter-templates`
- Set it to **Public** (so template previews load in the browser)
- Click **Create bucket**

### 3. Get your API keys
- Go to **Settings → API**
- Copy:
  - **Project URL** → looks like `https://xxxx.supabase.co`
  - **service_role key** (the secret one, NOT the anon key)

---

## 🚀 Deploy to Render (free hosting)

### Step 1 — Push to GitHub
1. Create a repo at github.com called `jupiter-s-bot`
2. Upload all files from this folder (or use GitHub Desktop)

### Step 2 — Deploy on Render
1. Go to render.com → **New → Web Service**
2. Connect GitHub → select `jupiter-s-bot`
3. Render reads `render.yaml` automatically
4. Click **Create Web Service**

### Step 3 — Add environment variables on Render
In your Render service → **Environment** tab, add:

| Key | Value |
|-----|-------|
| `SUPABASE_URL` | `https://xxxx.supabase.co` |
| `SUPABASE_SERVICE_KEY` | your `service_role` key |

Click **Save** — Render restarts automatically.

### Step 4 — Connect the bot
1. Open your live Render URL (e.g. `https://jupiter-s-bot.onrender.com`)
2. Click **☰** → Template Manager
3. Paste your Render URL into **Backend Server URL**
4. Click **Check Connection** → ✓ Online
5. Upload Rumaal & Safra templates → saved forever on Supabase!

---

## 💻 Run Locally

Create a `.env` file in the project root:
```
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_SERVICE_KEY=your_service_role_key
```

Then:
```bash
npm install
npm run dev     # or: npm start
# Open http://localhost:3000
```

---

## 🔌 API Endpoints

| Method | Endpoint | What it does |
|--------|----------|-------------|
| GET | `/api/status` | Health check + template status |
| GET | `/api/template/:brand` | Get template info + public URL |
| POST | `/api/template/:brand` | Upload / replace master template |
| DELETE | `/api/template/:brand` | Delete master template |

`:brand` = `rumaal` or `safra`

---

## ✅ Why Supabase?

- Templates **never disappear** — stored in Supabase cloud, not on server disk
- Works across deploys, restarts, and free-tier spin-downs
- Free tier includes **1 GB storage** — plenty for templates
- Public URLs mean template previews load instantly in the bot UI
