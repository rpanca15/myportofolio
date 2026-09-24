# ridwanpanca-portfolio

Personal portfolio website built with Vue 3 and Vite — showcasing projects, skills, and experience as a Full-Stack Web Developer.

**Live:** [ridwanpanca.dev](https://ridwanpanca.dev) <!-- ganti dengan URL deploy kamu -->

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Vue 3 (Composition API, `<script setup>`) |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Icons | Lucide Vue Next |
| Language | JavaScript |

---

## Features

- **Hero** — animated introduction with CTA
- **About** — background, education, and meta info with tilt micro-interaction
- **Skills** — infinite marquee per technology category (Web, Languages, DevOps)
- **Projects** — project showcase with descriptions and links
- **Experience** — work and internship history
- **Contact** — copyable email, LinkedIn and GitHub links

Other details:
- Scroll-based entrance animations via `IntersectionObserver`
- Navbar with scroll progress bar and avatar reveal on scroll
- Fully responsive — mobile and desktop
- Respects `prefers-reduced-motion`

---

## Project Structure

```
src/
├── assets/
├── components/
│   ├── TheNavbar.vue
│   ├── HeroSection.vue
│   ├── AboutSection.vue
│   ├── SkillsSection.vue
│   ├── ProjectsSection.vue
│   ├── ExperienceSection.vue
│   └── ContactSection.vue
├── App.vue
└── main.js
public/
└── profil.jpeg
```

---

## Getting Started

**Prerequisites:** Node.js 18+

```bash
# Clone repo
git clone https://github.com/rpanca15/ridwanpanca-portfolio.git
cd ridwanpanca-portfolio

# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## License

This project is open for reference. Please do not copy and deploy as your own portfolio without modification.

---

<p align="center">
  Built by <a href="https://github.com/rpanca15">Ridwan Panca Putra Pamungkas</a>
</p>