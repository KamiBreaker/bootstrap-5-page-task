# ApexDigital - 5-Page HTML5 Bootstrap 5 Web Platform

A modern, responsive, and performance-optimized 5-page digital agency website built with **Semantic HTML5**, **Bootstrap 5.3.3**, and **Bootstrap Icons 1.11.3**.

---

## 🚀 Live Pages Overview

| # | Page File | Title | Key Features & Components |
|---|---|---|---|
| 1 | `index.html` | **Home** | Hero section with gradient accents, live metrics card, key statistics counter, capabilities overview, testimonials carousel, and CTA. |
| 2 | `about.html` | **About Us** | Company origin story, architectural principles, core values cards, and engineering team showcase with social links. |
| 3 | `services.html` | **Services & Pricing** | 6 detailed service offerings, 3-tier transparent pricing cards (with popular badge), and interactive FAQ accordion. |
| 4 | `portfolio.html` | **Portfolio** | Interactive category filter (Web, UI/UX, Cloud, Mobile), case study cards, and detailed modal popups. |
| 5 | `contact.html` | **Contact Us** | Studio contact information cards, interactive form with **HTML5 & Bootstrap 5 validation**, success alert feedback, and next steps workflow. |

---

## 🛠️ Technology Stack & Standards

- **Structure**: Semantic HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- **Framework**: Bootstrap 5.3.3 (via Official CDN)
- **Icons**: Bootstrap Icons 1.11.3 (via Official CDN)
- **Typography**: Google Fonts (*Plus Jakarta Sans*)
- **Styling**: Custom CSS (`css/style.css`) with CSS custom variables, gradients, and micro-interactions
- **Interactivity**: Vanilla JavaScript (`js/main.js`) for dynamic portfolio filtering and form validation

---

## 📦 Project Structure

```
bootstraptask/
├── index.html        # Home page
├── about.html        # About Us page
├── services.html     # Services & Pricing page
├── portfolio.html    # Portfolio & Case studies page
├── contact.html      # Contact page with validated form
├── css/
│   └── style.css     # Custom theme styles & tokens
├── js/
│   └── main.js       # Interactive scripts (filter, validation)
└── README.md         # Project documentation & Git guide
```

---

## 🌐 How to Upload to GitHub (Step-by-Step)

### Step 1: Initialize Git and Commit
Open your terminal in this directory and run:

```bash
cd /Users/omar/bootstraptask
git init
git add .
git commit -m "feat: complete 5-page HTML5 Bootstrap 5 web platform"
```

### Step 2: Create a New Repository on GitHub
1. Go to [https://github.com/new](https://github.com/new).
2. Enter repository name: `bootstrap-5-page-task` (or your preferred name).
3. Set visibility to **Public**.
4. Leave "Add README" unchecked (since we already have one).
5. Click **Create repository**.

### Step 3: Link and Push to GitHub
Run the following commands (replace `YOUR_USERNAME` and `YOUR_REPO_NAME`):

```bash
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

---

## 🌟 (Bonus) Enable Free GitHub Pages Deployment

To host your 5-page website live on the web:
1. In your GitHub repository, go to **Settings** > **Pages**.
2. Under **Build and deployment** > **Branch**, select `main` branch and `/ (root)` folder.
3. Click **Save**.
4. Your website will be live in 1-2 minutes at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`.
