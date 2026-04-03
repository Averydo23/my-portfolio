# Avery Do — Portfolio Website
*Last updated: April 2026 · v5.0*

---

## File Structure

```
portfolio/
│
├── index.html                         ← Home dashboard (Main entry)
├── projects-gallery.html              ← All Projects gallery (8 projects)
│
├── project1.html                      ← Project 01: Colokit — Brand Strategy
├── project2.html                      ← Project 02: Ferrero Rocher — Tết Campaign
├── project3.html                      ← Project 03: Sports Retail Analytics
├── project4.html                      ← Project 04: FlashDeal Architecture
├── project5.html                      ← Project 05: Fashion Sentiment Intelligence
├── project6.html                      ← Project 06: Telecom Churn Prediction
├── project7.html                      ← Project 07: Spendly — AI Expense Tracker
├── project8.html                      ← Project 08: DataSensei — AI Learning Coach
│
└── assets/
    ├── Main Page/                     ← Home page assets
    ├── project-gallery/               ← Gallery card images
    ├── project-1/ to project-8/       ← Individual project screenshots/assets
```

---

## Navigation Flow

1. **Home (`index.html`)**: The "Project Showcase" section links directly to the Gallery.
2. **Gallery (`projects-gallery.html`)**: Displays all 8 projects. Each card links to its specific `project[N].html` file.
3. **Project Pages (`project[1-8].html`)**: Every project page has two ways back:
   - **Top Nav**: "← All Projects" link back to the gallery.
   - **Footer**: A centered "All Projects →" button at the bottom of the page.

---

## Deployment (GitHub Pages)

This portfolio is built as a **static site** for maximum performance and easy deployment.

### 1. Upload to GitHub
- Create a new repository on GitHub (e.g., `brand-strategy-portfolio`).
- Upload all files from the root directory, ensuring the `assets/` folder is included.

### 2. Enable GitHub Pages
- Go to **Settings** → **Pages**.
- Under **Build and deployment**, set the Source to "Deploy from a branch".
- Select the `main` branch and the folder `/ (root)`.
- Click **Save**.

### 3. Your Live URL
- GitHub will provide a link like: `https://[username].github.io/[repo-name]/`.
- The `index.html` file will automatically serve as your homepage.

---

*Phuong Thuy Do (Avery) · University of Exeter MSc Business Analytics · 2026*
