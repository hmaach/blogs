# Portfolio

A **modern, responsive personal portfolio** built with **Next.js, TypeScript, and Tailwind CSS**.
It showcases projects, skills, experience, certifications, and articles with bilingual support.

## Live Demo

Visit the live website:
**[https://hamzamaach.com](https://hamzamaach.com)**

## Tech Stack

| Category      | Technology                    |
| ------------- | ----------------------------- |
| Framework     | Next.js 14 (App Router)       |
| Language      | TypeScript                    |
| Styling       | Tailwind CSS                  |
| UI Components | Radix UI + shadcn/ui          |
| Animations    | Framer Motion, CSS animations |
| Forms         | React Hook Form + Zod         |
| Email Service | EmailJS                       |
| Deployment    | Vercel                        |

## Features

### Core Features

* **Bilingual Support** — Full English and French translations
* **Responsive Design** — Optimized for desktop, tablet, and mobile
* **Dark / Light Theme** — Automatic system preference detection

### UI & Interaction

* **Interactive 3D Profile Cube** — Rotating cube displaying multiple profile images
* **Smooth Animations** — Powered by Framer Motion
* **Modern UI Components** — Built with Radix UI and shadcn/ui

### Portfolio Content

* **Projects Gallery** — Showcases 18+ projects with detailed descriptions
* **Skills Section** — Categorized technical skills overview
* **Experience Timeline** — Work and educational background
* **Certifications Section** — Professional certifications

### Additional Capabilities

* **Articles Section** — Technical articles and insights
* **Contact Form** — EmailJS integration for direct messaging
* **SEO Optimized**

  * Meta tags
  * sitemap.xml
  * robots.txt
  * structured data (schema.org)

## Project Structure

```
.
├── app/                  # Next.js App Router pages
│   ├── page.tsx          # Homepage
│   ├── projects/         # Projects pages
│   └── articles/         # Articles section
│
├── components/           # Reusable React components
├── contexts/             # React contexts (i18n, theme, etc.)
├── data/                 # JSON configuration and content
├── lib/                  # Utility functions and helpers
├── public/               # Static assets (images, icons)
└── styles/               # Global styles (if applicable)
```

## Getting Started

### Prerequisites

* Node.js 18+
* npm, pnpm, or yarn
