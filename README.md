# Ashutosh Kumar — Personal Portfolio

A responsive, single-page developer and engineering portfolio built with **React**, **Vite**, and **Lenis**, showcasing work across **Software Development**, **Generative AI**, and **Electronics & Communication Engineering (ECE)**.

Designed with an **Obsidian & Champagne** visual theme featuring weighted masked hero reveals, cursor-tracking specular card spotlights, momentum scrolling, and role-based filtering so recruiters can switch between **Software & GenAI** and **ECE & Hardware** views.

---

## ✨ Features

- **Role-Based Filtering**: Filter skills and projects dynamically by `All Projects`, `Software & GenAI`, or `ECE & Hardware`.
- **Single-File Configuration**: All personal info, skills, projects, education, certifications, and optional experience live in [`src/config.js`](src/config.js).
- **Obsidian & Champagne Design**: Dark charcoal (`#070709`) and anodized surfaces (`#111115`) with champagne gold (`#D4AF37`) and platinum (`#E5E5EA`) accents.
- **Refined Motion & Accessibility**:
  - Weighted masked text reveals in the hero section
  - Cursor-tracking specular spotlight on project cards
  - Smooth momentum scrolling via `lenis`
  - Respects `prefers-reduced-motion` and keyboard focus states
- **Responsive Layout**: Adapts cleanly across mobile phones, tablets, and desktops.

---

## 🛠️ Tech Stack

- **Frontend**: React 18, Vite 6
- **Smooth Scrolling**: Lenis (`^1.3.27`)
- **Styling**: Vanilla CSS with custom properties (`src/index.css`)
- **Build & Packaging**: `vite-plugin-singlefile` (produces a self-contained `dist/index.html`)
- **CI/CD**: GitHub Actions (`.github/workflows/deploy.yml`) & Vercel-ready

---

## 📁 Project Structure

```text
portfolio/
├── .github/workflows/
│   └── deploy.yml              # GitHub Pages deployment workflow
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Navbar.jsx          # Navigation bar + global role filter
│   │   ├── Hero.jsx            # Masked hero reveal + quick actions
│   │   ├── About.jsx           # Overview & academic/domain specs
│   │   ├── Skills.jsx          # Categorized skills with role dimming
│   │   ├── Projects.jsx        # Filterable project cards with spotlight
│   │   ├── Experience.jsx      # Optional timeline (toggled in config)
│   │   ├── Education.jsx       # Degree details & certifications
│   │   ├── Contact.jsx         # Email, phone, GitHub & LinkedIn cards
│   │   └── Footer.jsx
│   ├── hooks/
│   │   └── useScrollReveal.js  # IntersectionObserver reveal hook
│   ├── config.js               # Single source of truth for all content
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
└── vite.config.js
```

---

## 💻 Local Development

```bash
# 1. Clone the repository
git clone https://github.com/Ashutoshumar17/portfolio.git
cd portfolio

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev

# 4. Build for production
npm run build

# 5. Preview the production build locally
npm run preview
```

---

## ✏️ Updating Content

Edit [`src/config.js`](src/config.js) to update:
- **Personal Details & Links** (`personal`)
- **About Summary** (`about.paragraphs`)
- **Skills** (`skills`)
- **Projects** (`projects`)
- **Education & Certifications** (`education`, `certifications`)
- **Experience** (set `experience.enabled = true` and populate `experience.items`)

---

## 🚀 Deployment

- **Vercel**: Connect the GitHub repository to Vercel (auto-detects Vite with output directory `dist`). Every push to `main` redeploys automatically.
- **GitHub Pages**: Enable **GitHub Actions** under **Settings → Pages → Source** to deploy via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

---

## 📬 Connect

- **GitHub**: [@Ashutoshumar17](https://github.com/Ashutoshumar17)
- **LinkedIn**: [Ashutosh Kumar](https://www.linkedin.com/in/ashutosh-kumar-473208370)
- **Email**: `ashukr0410@gmail.com` / `ashutosh.kumar2024a@vitstudent.ac.in`
