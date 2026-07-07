# Asha Limbu — 3D Portfolio

An interactive personal portfolio website built with **React**, **Three.js** (via React Three Fiber), and **Framer Motion**. Content is sourced from Asha Limbu's CV.

## Features

- **3D background** — particle field, floating rings, distorted icosahedron hero shape, orbiting skill spheres
- **Glassmorphism UI** — frosted panels with scroll-triggered animations
- **Full CV sections** — About, Education, Projects, Experience, Skills, Contact
- **Download CV** — PDF resume available from the hero section
- **Responsive** — works on desktop and mobile

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Build for Production

```bash
npm run build
npm run preview
```

## Tech Stack

- Vite + React + TypeScript
- Three.js + @react-three/fiber + @react-three/drei
- Framer Motion

## Project Structure

```
src/
├── data/cv.ts          # CV content (edit here to update site)
├── components/
│   ├── Scene.tsx       # 3D scene composition
│   ├── ParticleField.tsx
│   ├── HeroShape.tsx
│   ├── SkillOrbs.tsx
│   ├── Overlay.tsx     # HTML content overlay
│   └── ...
└── App.tsx
```

## Customization

Edit `src/data/cv.ts` to update name, bio, skills, education, projects, and contact details.

Replace `public/Asha-Limbu-Resume.pdf` with an updated resume file.
