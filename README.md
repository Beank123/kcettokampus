# KCET College Predictor 2025
### Dear Junior — KCET to KAMPUS · @benak.groww

> **Zero cost. Zero API. No sign-up required.**
> Works entirely from `colleges.json` data. No backend server needed.

---

## Live Demo
After deploying: `https://YOUR-USERNAME.github.io/kcet-predictor`

---

## Project Files

```
kcet-predictor/
├── index.html       ← The complete web app
├── colleges.json    ← The data backend (all 20 colleges, cutoffs by category)
└── README.md        ← This file
```

---

## 🚀 Deploy to GitHub Pages (Free) — Step by Step

### Step 1 — Create GitHub account
Go to [github.com](https://github.com) → Sign up (free)

### Step 2 — Create a new repository
- Click the **+** button (top right) → "New repository"
- Name it: `kcet-predictor`
- Set to **Public**
- Click **Create repository**

### Step 3 — Upload files
- In your new repo, click **"uploading an existing file"**
- Drag and drop BOTH files:
  - `index.html`
  - `colleges.json`
- Click **Commit changes**

### Step 4 — Enable GitHub Pages
- Go to repo **Settings** tab
- Scroll to **Pages** section (left sidebar)
- Under "Source" → select **"Deploy from a branch"**
- Branch: **main** | Folder: **/ (root)**
- Click **Save**

### Step 5 — Your site is live!
Wait 2-3 minutes, then visit:
```
https://YOUR-USERNAME.github.io/kcet-predictor
```

That's it. **Free forever. No API costs. No monthly fees.**

---

## How the Backend Works (No API!)

The "backend" is just `colleges.json` loaded by JavaScript.

When a user clicks **Find My Colleges**:
1. JS reads `colleges.json` (already downloaded with the page)
2. Filters colleges by location, type, NAAC, branch
3. Calculates a **match score** based on rank vs official cutoffs
4. Sorts by score and displays cards with official links

**Zero server. Zero cost. Works offline after first page load.**

---

## Updating the Data

To update cutoffs for 2026:
1. Open `colleges.json` in any text editor
2. Find the college → update `"opening"` and `"closing"` values
3. Save and re-upload to GitHub
4. Site updates automatically

---

## Add a Custom Domain (Optional, ~₹500/yr)

1. Buy a domain from [GoDaddy](https://godaddy.com) or [Namecheap](https://namecheap.com)
   - Suggested: `kcetpredictor.in` or `benak.in`
2. In GitHub Pages Settings → add your custom domain
3. At your domain registrar → add a CNAME record pointing to `YOUR-USERNAME.github.io`
4. Done — live at your own branded URL!

---

## College Data Coverage

| Parameter | Coverage |
|-----------|----------|
| Colleges | 20 (all major Karnataka colleges) |
| Categories | GM, 2A, 2B, 3A, 3B, SC, ST, EWS, Rural, HK |
| Data Years | 2024-25 Final Round |
| Source | KEA Official Cutoff PDFs |
| Branches | CSE, ECE, EEE, Mechanical, Civil, ISE, AIML, DS, Aerospace, Biotech |

---

## Official KEA Links

- KEA Official: https://kea.kar.nic.in
- Counselling Portal: https://cetonline.karnataka.gov.in/kea/
- Cutoff PDFs: https://kea.kar.nic.in/index.php/en/cet/engineering

---

## Disclaimer

This tool is for guidance only. Cutoffs change every year based on exam difficulty,
number of applicants, and seat matrix changes. Always verify at the official KEA
website before making final college choices.

---

*Series: Dear Junior — KCET to KAMPUS · @benak.groww*
