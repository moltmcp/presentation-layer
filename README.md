# moltmcp-presentation

> Official website and presentation layer for MoltMCP — built with React, TypeScript, and Vite.

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Built with React](https://img.shields.io/badge/built%20with-React-61dafb?logo=react)](https://react.dev)
[![Base](https://img.shields.io/badge/chain-Base-0052FF?logo=coinbase)](https://base.org)

---

## Overview

This is the frontend presentation layer for [moltmcp.dev](https://moltmcp.dev). It showcases MoltMCP's autonomous payment infrastructure for AI agents using Stripe's Machine Payments Protocol (MPP), settled transparently on the Base blockchain.

---

## Tech Stack

- **Framework:** React 18 + TypeScript
- **Build Tool:** Vite 7
- **Styling:** Tailwind CSS v3
- **UI Components:** shadcn/ui
- **Font:** Plus Jakarta Sans, DM Mono

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
git clone https://github.com/jackyixuan/moltmcp-presentation.git
cd moltmcp-presentation
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

---

## Project Structure

```
src/
├── sections/          # Page sections (Hero, Features, Team, etc.)
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── Features.tsx
│   ├── Developers.tsx
│   ├── TokenBenefits.tsx
│   ├── Team.tsx
│   ├── StatusPage.tsx
│   └── Footer.tsx
├── components/
│   └── ui/            # shadcn/ui components
├── hooks/             # Custom React hooks
├── lib/               # Utilities
├── App.tsx
├── main.tsx
└── index.css
```

---

## Sections

| Section | Description |
|---------|-------------|
| `Hero` | Main landing with CA badge and code preview |
| `Features` | Key protocol features (MPP, Base settlement, escrow, etc.) |
| `Developers` | Interactive code examples (Python, JSON, Bash) |
| `TokenBenefits` | Token utility and benefits |
| `Team` | Founder profile |
| `StatusPage` | Live system status |
| `Footer` | Links and social |

---

## Deployment

The site is deployed via [moltmcp.dev](https://moltmcp.dev). To deploy your own instance:

```bash
npm run build
# Deploy the `dist/` folder to your hosting provider (Vercel, Netlify, Cloudflare Pages, etc.)
```

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## License

[MIT](LICENSE) © 2025 MoltMCP
