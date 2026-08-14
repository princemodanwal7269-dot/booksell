# 📚 Campus Market — AI-Powered Student Textbook Exchange

An intelligent, peer-to-peer textbook marketplace designed for university campuses. Built with **React 19**, **TypeScript**, **Tailwind CSS**, and powered by **Google Gemini AI** for semantic textbook matching and automated listing generation.

---

## ✨ Key Features

- **🔍 AI Natural Language Match**: Search using plain English (e.g., *"I need a 4th edition algorithms book for my CS course"*). The Gemini AI engine parses course requirements, target editions, and academic topics, computing an exact match percentage and detailed match breakdown.
- **✨ AI Smart Listing Assistant**: Enter basic book details (title, author, syllabus/notes), and AI automatically generates a comprehensive, high-converting listing description and relevant topic tags.
- **📖 Full Marketplace & Catalog**: Filter by academic subjects (*Computer Science, Mathematics, Physics, Economics, Engineering, Business*), condition (*Like New, Good, Fair*), price, and keywords.
- **🛡️ Student-Verified Profiles & Safe Meetups**: View seller verification badges, campus year, and safe public meetup locations (e.g., *Campus Library*, *Student Activity Center*).
- **💬 Direct Seller Contact**: Instant in-app messaging modal with pre-formatted inquiry templates and location pickers.

---

## 🛠️ Tech Stack

- **Frontend**: [React 19](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) with Vibrant Indigo & Violet design system
- **Animations & Icons**: [Motion](https://motion.dev/), [Lucide React](https://lucide.dev/)
- **Backend / API**: [Express.js](https://expressjs.com/) (proxied with Vite middleware)
- **AI Integration**: [Google Gen AI SDK (`@google/genai`)](https://www.npmjs.com/package/@google/genai) with `gemini-2.5-flash`

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (version 18+ or 20+ recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- A [Google Gemini API Key](https://aistudio.google.com/app/apikey)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/campus-market.git
   cd campus-market
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
   Add your Gemini API key inside `.env`:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key_here
   ```

4. **Start the Development Server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📦 Available Scripts

- `npm run dev` — Starts the development server with live Vite middleware on port 3000.
- `npm run build` — Builds the client SPA and bundles the backend server into `dist/server.cjs`.
- `npm run start` — Runs the compiled production server.
- `npm run lint` — Validates TypeScript types across the codebase.

---

## 📁 Project Structure

```
├── .env.example            # Environment variables template
├── index.html              # Single-page application root HTML
├── metadata.json           # Application metadata & permissions
├── package.json            # Project dependencies and scripts
├── server.ts               # Express server with Gemini AI API routes
├── tsconfig.json           # TypeScript configuration
├── vite.config.ts          # Vite build configuration
└── src/
    ├── main.tsx            # React application entry point
    ├── App.tsx             # Main App layout & tab routing
    ├── index.css           # Tailwind CSS styles
    ├── types.ts            # Data models (Book, Seller, MatchResult, etc.)
    ├── data/
    │   └── mockBooks.ts    # Initial catalog with verified campus listings
    ├── services/
    │   └── geminiService.ts# Client API proxy for Gemini AI endpoints
    ├── pages/
    │   ├── Marketplace.tsx # Main catalog & recommended listings
    │   ├── FindBook.tsx    # Natural language AI search & ranked match cards
    │   └── SellBook.tsx    # Interactive listing form with AI generation
    └── components/
        ├── Navbar.tsx          # Navigation header & mobile menu
        ├── BookCard.tsx        # Textbook card with gradients & match tags
        ├── BookDetailsModal.tsx# Comprehensive book detail & contact sheet
        ├── MatchScore.tsx      # Radial match percentage indicator
        ├── StatsSection.tsx    # Campus marketplace live metrics
        └── Toast.tsx           # Feedback toast notifications
```

---

## 🔒 Security & Privacy

- All Gemini API calls are securely proxied through backend server endpoints (`/api/match-books`, `/api/generate-listing`), ensuring the `GEMINI_API_KEY` is never exposed to the client browser.

---

## 📄 License

MIT License — Feel free to use and adapt this project for your campus or organization.
