# Wizard Portfolio

[![GitHub Stars](https://img.shields.io/github/stars/NipunKushwaha-web/Wizard-Portfolio?style=social)](https://github.com/NipunKushwaha-web/Wizard-Portfolio)
[![GitHub Forks](https://img.shields.io/github/forks/NipunKushwaha-web/Wizard-Portfolio?style=social)](https://github.com/NipunKushwaha-web/Wizard-Portfolio)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A whimsical, immersive 3D portfolio website that brings the magic of storytelling to personal branding. Built with Next.js 14, Three.js, and Tailwind CSS, this portfolio transforms the traditional resume into an enchanting experience where visitors are greeted by a floating wizard character and navigate through pages using a celestial circular menu.

**GitHub Repository:** [https://github.com/NipunKushwaha-web/Wizard-Portfolio](https://github.com/NipunKushwaha-web/Wizard-Portfolio)

<img width="1920" height="970" alt="screencapture-localhost-3000-2026-03-29-16_34_14" src="https://github.com/user-attachments/assets/26c0dd44-4137-4d3a-a8ab-8ceb028bc14e" />
<img width="1920" height="1480" alt="screencapture-localhost-3000-projects-2026-03-29-16_34_52" src="https://github.com/user-attachments/assets/5b305bd9-14e4-4576-b74e-bbff4f46785e" />
<img width="1920" height="970" alt="screencapture-localhost-3000-contact-2026-03-29-16_35_18" src="https://github.com/user-attachments/assets/9c3f3eef-eec3-458a-b412-75a473f206c4" />
<img width="1920" height="2490" alt="screencapture-localhost-3000-about-2026-03-29-16_44_37" src="https://github.com/user-attachments/assets/067dfe9e-898d-4d00-92cc-6a76913fd761" />

## Features

- **3D Wizard Character** — A floating, animated wizard model rendered with React Three Fiber that greets visitors on the homepage
- **Circular Navigation Menu** — An innovative radial navigation system where menu items orbit around the center point, creating a celestial feel
- **Immersive Page Transitions** — Smooth animations and transitions powered by Framer Motion
- **Responsive Design** — Fully responsive across mobile, tablet, and desktop with adaptive layouts
- **3D Model Showcase** — Unique 3D models on each page (Wizard on Home, Hat on About, Staff on Projects)
- **Contact Form** — Functional contact form with EmailJS integration for sending emails directly from the browser
- **Themed Aesthetic** — Dark, mystical color palette with vibrant yellow accents

## Table of Contents

- [Wizard Portfolio](#wizard-portfolio)
  - [Features](#features)
  - [Table of Contents](#table-of-contents)
  - [System Design \& Architecture](#system-design--architecture)
    - [Overview](#overview)
    - [Data Flow](#data-flow)
    - [Component Architecture](#component-architecture)
  - [Tech Stack](#tech-stack)
    - [Frontend Framework](#frontend-framework)
    - [3D Graphics](#3d-graphics)
    - [Animation](#animation)
    - [Styling](#styling)
    - [Contact Form](#contact-form)
    - [Build Tools](#build-tools)
  - [How It Works (Under the Hood)](#how-it-works-under-the-hood)
    - [3D Model Rendering](#3d-model-rendering)
    - [Circular Navigation Logic](#circular-navigation-logic)
    - [Dynamic Imports](#dynamic-imports)
    - [Responsive Behavior](#responsive-behavior)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Environment Variables](#environment-variables)
    - [Running the Development Server](#running-the-development-server)
    - [Building for Production](#building-for-production)
  - [Project Structure](#project-structure)
  - [Customization](#customization)
    - [Updating Personal Information](#updating-personal-information)
    - [Adding New Projects](#adding-new-projects)
    - [Replacing 3D Models](#replacing-3d-models)
    - [Configuring Contact Form](#configuring-contact-form)
  - [Future Scope / To-Do](#future-scope--to-do)
  - [License](#license)

## System Design & Architecture

### Overview

The Wizard Portfolio follows a Next.js 14 App Router architecture with client-side 3D rendering handled by React Three Fiber. The application is structured into pages under `src/app/` with shared components in `src/components/`.

```
┌─────────────────────────────────────────────────────────┐
│                      Browser                             │
│  ┌─────────────────────────────────────────────────┐    │
│  │                  Next.js App                    │    │
│  │  ┌─────────────┐  ┌─────────────┐              │    │
│  │  │   Pages     │  │  Components │              │    │
│  │  │  / (home)   │  │  Navigation │              │    │
│  │  │  /about     │  │  RenderModel│              │    │
│  │  │  /projects  │  │  Projects   │              │    │
│  │  │  /contact   │  │  FireFlies  │              │    │
│  │  └─────────────┘  └─────────────┘              │    │
│  │         │                │                      │    │
│  │         ▼                ▼                      │    │
│  │  ┌─────────────────────────────────────────┐   │    │
│  │  │          React Three Fiber Canvas        │   │    │
│  │  │    (3D Models: Wizard, Hat, Staff)      │   │    │
│  │  └─────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

### Data Flow

1. **Page Request** → Next.js router handles the incoming request
2. **Static Background** → Background images loaded via Next.js Image component
3. **Client Components** → Navigation and interactive elements hydrate on client
4. **3D Scene Initialization** → RenderModel component initializes Three.js Canvas
5. **Model Loading** → GLTF models loaded via useGLTF hook from @react-three/drei
6. **Animation Loop** → useFrame hook provides continuous rendering at 60fps
7. **User Interaction** → Framer Motion handles animations and page transitions

### Component Architecture

```
src/
├── app/
│   ├── page.js                 # Home page (Wizard model)
│   ├── layout.js               # Root layout with providers
│   ├── data.js                 # Centralized data (projects, nav items)
│   └── (sub pages)/
│       ├── about/page.js       # About page (Hat model)
│       ├── projects/page.js    # Projects page (Staff model)
│       └── contact/page.js    # Contact page with form
│
├── components/
│   ├── navigation/
│   │   ├── index.jsx           # Circular navigation system
│   │   └── NavButton.jsx       # Individual nav button
│   ├── projects/
│   │   ├── index.jsx           # Project list container
│   │   └── ProjectLayout.jsx   # Individual project card
│   ├── models/
│   │   ├── Wizard.jsx          # 3D wizard character
│   │   ├── HatModel.jsx        # 3D wizard hat
│   │   └── Staff.jsx           # 3D wizard staff
│   ├── RenderModel.jsx         # Three.js Canvas wrapper
│   ├── FireFliesBackground.jsx # Particle effect background
│   ├── ResponsiveComponent.jsx # Responsive rendering wrapper
│   ├── Sound.jsx               # Audio playback component
│   └── hooks/
│       └── useScreenSize.jsx   # Window size tracking hook
```

## Tech Stack

### Frontend Framework

| Technology | Version | Purpose |
|------------|---------|---------|
| [Next.js](https://nextjs.org/) | 14.2.10 | React framework with App Router |
| [React](https://reactjs.org/) | 18 | UI library |
| [Tailwind CSS](https://tailwindcss.com/) | 3.3.0 | Utility-first styling |
| [PostCSS](https://postcss.org/) | 8 | CSS processing |

### 3D Graphics

| Technology | Version | Purpose |
|------------|---------|---------|
| [Three.js](https://threejs.org/) | 0.162.0 | 3D graphics library |
| [React Three Fiber](https://docs.pmnd.rs/react-three-fiber) | 8.15.16 | React renderer for Three.js |
| [React Three Drei](https://github.com/pmndrs/drei) | 9.99.5 | Useful helpers for R3F |

### Animation

| Technology | Version | Purpose |
|------------|---------|---------|
| [Framer Motion](https://www.framer.com/motion/) | 11.0.8 | Declarative animations |

### Contact Form

| Technology | Version | Purpose |
|------------|---------|---------|
| [EmailJS](https://www.emailjs.com/) | 4.2.0 | Client-side email sending |
| [React Hook Form](https://react-hook-form.com/) | 7.51.0 | Form state management |

### UI Components

| Technology | Version | Purpose |
|------------|---------|---------|
| [Lucide React](https://lucide.dev/) | 0.344.0 | Icon library |
| [Sonner](https://sonner.emilkowal.ski/) | 1.4.3 | Toast notifications |
| [clsx](https://github.com/lukeed/clsx) | 2.1.0 | Class name utility |

### Build Tools

| Technology | Version | Purpose |
|------------|---------|---------|
| [Sharp](https://sharp.pixelplumbing.com/) | 0.33.2 | Image optimization |
| [ESLint](https://eslint.org/) | 8 | Code linting |

## How It Works (Under the Hood)

### 3D Model Rendering

The 3D rendering pipeline uses React Three Fiber's declarative approach:

1. **Canvas Setup** — `RenderModel.jsx` creates a Three.js Canvas with configured settings:
   - `dpr={[1, 2]}` for retina display support
   - `Environment preset="dawn"` for lighting
   - `shadows={false}` for performance

2. **Model Loading** — Models are loaded using `useGLTF` from @react-three/drei:
   ```jsx
   const { nodes, materials } = useGLTF("/models/wizard-transformed.glb");
   ```

3. **Animation Loop** — `useFrame` hook provides the render loop:
   ```jsx
   useFrame((state) => {
     modelRef.current.position.y = -1.5 + Math.sin(state.clock.elapsedTime) * 0.15;
   });
   ```

4. **Floating Effect** — The wizard model uses a sine wave to bob up and down:
   - Base position: `y = -1.5`
   - Oscillation amplitude: `0.15`
   - Frequency: Controlled by `state.clock.elapsedTime`

### Circular Navigation Logic

The navigation uses polar coordinate mathematics to position buttons in a circle:

```javascript
const angleIncrement = 360 / BtnList.length;
const angleRad = (index * angleIncrement * Math.PI) / 180;
const radius = isLarge ? "calc(20vw - 1rem)" : isMedium ? "calc(30vw - 1rem)" : "calc(40vw - 1rem)";
const x = `calc(${radius} * ${Math.cos(angleRad)})`;
const y = `calc(${radius} * ${Math.sin(angleRad)})`;
```

**Responsive Behavior:**
- **Large screens (≥1024px)**: Radius of `20vw`, all items in single circle
- **Medium screens (≥768px)**: Radius of `30vw`, all items in single circle
- **Small screens (<480px)**: Vertical split layout, items distributed across two columns

### Dynamic Imports

3D models use dynamic imports with `next/dynamic` to prevent SSR:

```javascript
const Wizard = dynamic(() => import("@/components/models/Wizard"), {
  ssr: false,
});
```

This prevents the server from attempting to render WebGL/Three.js content during SSR, which would fail.

### Responsive Behavior

The `ResponsiveComponent` wrapper enables conditional rendering based on screen size:

```javascript
<ResponsiveComponent>
  {({ size }) => {
    return size && size >= 480 ? (
      // Circular navigation for larger screens
    ) : (
      // Split column layout for mobile
    );
  }}
</ResponsiveComponent>
```

## Getting Started

### Prerequisites

- **Node.js** 18.x or later
- **npm** 9.x or later (or yarn/pnpm/bun)

Check your versions:

```bash
node --version
npm --version
```

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/NipunKushwaha-web/Wizard-Portfolio.git
cd Wizard-Portfolio
```

2. **Install dependencies**

```bash
npm install
```

### Environment Variables

Create a `.env.local` file in the root directory by copying from the example:

```bash
cp .env.example .env.local
```

Then update the values in `.env.local`:

```env
# EmailJS Configuration (required for contact form)
NEXT_PUBLIC_SERVICE_ID="your_emailjs_service-id"
NEXT_PUBLIC_TEMPLATE_ID="your_emailjs-template-id"
NEXT_PUBLIC_PUBLIC_KEY="your_emailjs-public-key"

# GitHub Stats URLs (optional - used for about page)
NEXT_PUBLIC_GITHUB_STATS_URL="https://your-github-stats-api-url"
NEXT_PUBLIC_GITHUB_STREAK_STATS_URL="https://github-readme-streak-stats.herokuapp.com"
```

**Getting EmailJS credentials:**
1. Sign up at [EmailJS](https://www.emailjs.com/)
2. Create an email service (Gmail, Outlook, etc.)
3. Create an email template with variables: `{{from_name}}`, `{{from_email}}`, `{{message}}`
4. Copy your Service ID, Template ID, and Public Key

### Running the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Building for Production

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## Project Structure

```
Wizard-Portfolio/
├── public/
│   ├── audio/                  # Background music files
│   ├── background/             # Page background images
│   │   ├── home-background.png
│   │   ├── about-background.png
│   │   ├── projects-background.png
│   │   └── contact-background.png
│   ├── models/                 # 3D GLTF/GLB model files
│   │   ├── wizard-transformed.glb
│   │   ├── hat-transformed.glb
│   │   └── staff-transformed.glb
│   └── resume.pdf             # Resume file for download
├── src/
│   ├── app/
│   │   ├── page.js             # Home page
│   │   ├── layout.js           # Root layout
│   │   ├── data.js             # Shared data (projects, nav items)
│   │   └── (sub pages)/
│   │       ├── layout.js       # Sub-pages layout
│   │       ├── about/page.js   # About page
│   │       ├── projects/page.js # Projects page
│   │       └── contact/page.js # Contact page
│   └── components/
│       ├── navigation/         # Circular navigation
│       ├── projects/           # Project display components
│       ├── models/             # 3D model components
│       ├── hooks/              # Custom React hooks
│       ├── RenderModel.jsx     # Three.js Canvas provider
│       └── ...
├── .env.example                # Environment variables template
├── .gitignore                  # Git ignore rules
├── next.config.mjs             # Next.js configuration
├── package.json                # Dependencies
├── tailwind.config.js          # Tailwind CSS configuration
└── README.md                   # This file
```

## Customization

### Updating Personal Information

Edit `src/app/data.js` to update:

- **Projects**: Modify the `projectsData` array with your projects
- **Navigation links**: Update `BtnList` with your social links
- **Resume path**: Change the resume link in `BtnList`

### Adding New Projects

Add entries to the `projectsData` array in `src/app/data.js`:

```javascript
{
  id: 11,
  name: "Your Project",
  description: "Brief description",
  date: "2024-01-15",
  demoLink: "https://your-project.com"
}
```

### Replacing 3D Models

1. Obtain a GLTF/GLB model file
2. Convert to JSX using [gltfjsx](https://github.com/pmndrs/gltfjsx):

```bash
npx gltfjsx public/models/your-model.glb
```

3. Move the generated file to `src/components/models/`
4. Update the import in the respective page file

### Configuring Contact Form

1. Edit `src/components/contact/Form.jsx`
2. Update the EmailJS template ID and service parameters to match your EmailJS configuration

## Future Scope / To-Do

- [ ] **Blog Section** — Add a CMS-backed blog with MDX support for technical articles
- [ ] **Dark/Light Mode Toggle** — Theme switching with preserved user preference
- [ ] **Enhanced 3D Interactions** — Add click interactions with 3D models (e.g., click wizard to trigger animation)
- [ ] **Sound Toggle** — Mute/unmute functionality for background audio with remembered preference
- [ ] **Project Detail Modal** — Expand projects in a modal instead of external links
- [ ] **Analytics Integration** — Visitor tracking with privacy-friendly analytics
- [ ] **Performance Optimization** — Implement LOD (Level of Detail) for 3D models on mobile
- [ ] **SEO Enhancements** — Add Open Graph images and structured data
- [ ] **Accessibility Improvements** — Keyboard navigation for circular menu, ARIA labels
- [ ] **CMS Integration** — Connect to a headless CMS for dynamic project management

## License

This project is open source and available under the [MIT License](LICENSE.md).

---

Built with magic and Next.js
