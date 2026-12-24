# Layers Landing Page

A dark-theme SaaS landing page for a modern design tool, built with **Next.js**, **Framer Motion**, **Tailwind CSS**, and **TypeScript**.

![Layers landing page preview](src/assets/project-capture.png)

---

## Features

- **Dark theme UI** with lime accents
- **Fully responsive** design across mobile and desktop
- **Next.js 14** with React 18
- **Tailwind CSS** for utility-first styling
- **Framer Motion** for page and component animations
- **Lucide React** icons
- **Reusable components** for buttons, cards, keys, avatars, and tags
- **SEO-ready** Next.js metadata

---

## Project Structure

```text
src/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── assets/
│   └── images/
│
├── components/
│   ├── Avatar.tsx
│   ├── Button.tsx
│   ├── FeatureCard.tsx
│   ├── IntegrationColumn.tsx
│   ├── Key.tsx
│   ├── Pointer.tsx
│   └── Tag.tsx
│
└── sections/
    ├── CallToAction.tsx
    ├── FAQ.tsx
    ├── Features.tsx
    ├── Footer.tsx
    ├── Hero.tsx
    ├── Integrations.tsx
    ├── Introduction.tsx
    ├── LogoTicker.tsx
    └── Navbar.tsx

├── LICENSE
├── SECURITY.md
├── next-env.d.ts
├── postcss.config.mjs
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/aymanemehdi/Layers-Landing-Page.git
   cd Layers-Landing-Page
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

---

## Running the Project

```bash
npm run dev
```

Runs the development server at **http://localhost:3000**.

Open `src/app/page.tsx` to edit the main page. The page updates automatically while the development server is running.

---

## Building for Production

```bash
npm run build
npm start
```

Creates an optimized production build and starts the production server.

---

## Tech Stack

| Tool / Library | Description |
|---|---|
| **Next.js 14** | React framework for production apps |
| **React 18** | UI library for building components |
| **TypeScript** | Type-safe JavaScript |
| **Tailwind CSS 3** | Utility-first CSS framework |
| **Framer Motion** | Animation library |
| **Lucide React** | Icon library |

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Run the development server |
| `npm run build` | Build for production |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint checks |

---

## Deployment

The easiest way to deploy this app is with [Vercel](https://vercel.com), the platform from the creators of Next.js.

See the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

---

## Security

Please review the [Security Policy](SECURITY.md) for information about reporting vulnerabilities.

## License

This project is licensed under the [MIT License](LICENSE).

---

**Copyright © Aymane Mehdi**
