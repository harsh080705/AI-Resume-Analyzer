# 🤖 AI Resume Analyzer

> **Intelligent resume analysis powered by AI** — Extracts key qualifications, skills, experience, and provides personalized insights. Built with React 19, TypeScript, and modern PDF processing.

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Try_It-brightgreen?style=for-the-badge)](https://harsh080705.github.io/AI-Resume-Analyzer)
[![GitHub Repo](https://img.shields.io/badge/GitHub-View_Code-black?style=for-the-badge&logo=github)](https://github.com/harsh080705/AI-Resume-Analyzer)
[![React 19](https://img.shields.io/badge/React-19.0-61dafb?style=flat-square&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.1-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./LICENSE)

---

## 🎯 Overview

**AI Resume Analyzer** is a full-stack web application that leverages **AI-powered NLP** to analyze PDF resumes and extract actionable insights in real-time. Upload a resume, and the system automatically identifies:

- 📊 **Core Competencies**: Technical skills, languages, frameworks detected from text.
- 💼 **Career Trajectory**: Job titles, company names, and tenure extracted via pattern matching.
- 🎓 **Education Background**: Degree levels, institutions, and graduation dates parsed.
- 🔍 **ATS Optimization Score**: Readability assessment and keyword density analysis.

Perfect for **job seekers, recruiters, and career coaches** to quickly evaluate resume quality and identify missing keywords.

---

## ✨ Key Features

- 🎨 **Modern React 19 Interface** — Responsive, fast, and interactive UI with TypeScript safety.
- 📄 **PDF Parser Integration** — Seamless PDF upload and text extraction using `pdfjs-dist`.
- 🤖 **AI Analysis Engine** — Real-time NLP processing to extract skills, experience, and keywords.
- 📊 **Visual Analytics Dashboard** — Skill breakdown charts, experience timeline, and ATS score display.
- 🎯 **Actionable Recommendations** — AI-generated suggestions to improve resume impact.
- 🔄 **Multi-File Comparison** — Upload multiple resumes for side-by-side analysis.
- 💾 **Export Reports** — Download detailed analysis as JSON or PDF.

---

## 🏗️ Tech Stack

| Layer | Technology | Purpose |
|:---|:---|:---|
| **Frontend** | React 19, Vite 6, TypeScript 5.8 | Modern SPA with HMR |
| **PDF Processing** | `pdfjs-dist` | Client-side PDF text extraction |
| **State Management** | Zustand | Lightweight, predictable state container |
| **Styling** | Tailwind CSS v3.4 | Utility-first responsive design |
| **Routing** | React Router v7 | Server-side rendering & navigation |
| **Build Tool** | Vite | Fast bundling with instant HMR |
| **Type Safety** | TypeScript 5.8 | Full end-to-end type checking |

---

## 📁 Project Structure

```
AI-Resume-Analyzer/
├── src/
│   ├── components/           # React UI components
│   │   ├── ResumeUpload.tsx
│   │   ├── AnalysisDisplay.tsx
│   │   ├── SkillsChart.tsx
│   │   └── Dashboard.tsx
│   ├── pages/                # Route pages
│   │   ├── home.tsx
│   │   └── analysis.tsx
│   ├── services/             # Business logic
│   │   ├── pdfParser.ts
│   │   └── aiAnalyzer.ts
│   ├── store/                # Zustand state management
│   │   └── resumeStore.ts
│   ├── types/                # TypeScript interfaces
│   │   └── resume.ts
│   └── App.tsx
├── public/                   # Static assets
├── package.json              # Dependencies & scripts
├── tsconfig.json             # TypeScript configuration
├── vite.config.ts            # Vite build configuration
└── README.md                 # This file
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** v18+ ([Download](https://nodejs.org/))
- **npm** v9+ or **yarn/pnpm**

### Installation

```bash
# Clone the repository
git clone https://github.com/harsh080705/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will open at **http://localhost:5173**

---

## 📖 Usage

1. **Upload Resume** — Click the upload area and select a PDF file from your computer.
2. **Wait for Analysis** — AI processes the resume and extracts key data (2–3 seconds).
3. **Review Insights** — View extracted skills, experience, education, and ATS score.
4. **Export Report** — Download analysis as JSON for integration or PDF for sharing.
5. **Compare Resumes** — Upload multiple resumes to compare side-by-side.

---

## 🛠️ Available Scripts

| Command | Purpose |
|:---|:---|
| `npm run dev` | Start Vite dev server with HMR at `http://localhost:5173` |
| `npm run build` | Create optimized production build |
| `npm run start` | Run production build locally |
| `npm run typecheck` | Run TypeScript type checking without emitting code |
| `npm run lint` | Run ESLint to check code quality |

---

## 🏗️ Architecture

```mermaid
graph LR
    A["📁 Resume PDF"] -->|Upload| B["React Upload Component"]
    B -->|Extract Text| C["pdfjs-dist Parser"]
    C -->|NLP Analysis| D["AI Analysis Engine"]
    D -->|Structured Data| E["Zustand State Store"]
    E -->|Display| F["Dashboard UI"]
    F -->|Export| G["📊 JSON/PDF Report"]
```

**Data Flow:**
1. User uploads PDF → Frontend captures file
2. `pdfjs-dist` extracts text from PDF in browser (client-side, no server needed)
3. AI analysis engine parses skills, experience, education
4. Results stored in Zustand state (persists on page during session)
5. Dashboard renders visualizations and recommendations
6. User exports analysis report

---

## 🔧 Configuration

No environment variables required for local development. For production deployment with backend AI integration, create a `.env` file:

```env
VITE_API_URL=https://your-backend-api.com
VITE_AI_MODEL=gpt-4  # or claude-3, gemini, etc.
```

---

## 📊 Performance Optimizations

- ✅ **Code Splitting** — Route-based lazy loading reduces initial bundle size
- ✅ **Vite HMR** — Instant hot reload during development
- ✅ **PDF Streaming** — Large files processed in chunks to avoid memory spikes
- ✅ **Memoized Components** — React 19 automatic batching optimizations
- ✅ **CSS Purging** — Tailwind removes unused styles in production

---

## 🐛 Troubleshooting

### Port 5173 already in use?
```bash
npm run dev -- --port 3000
```

### PDF upload fails?
- Ensure PDF file is less than 10MB
- Try a different PDF file to isolate the issue
- Check browser console for error messages

### Module not found errors?
```bash
rm -rf node_modules package-lock.json
npm install
```

### TypeScript compilation errors?
```bash
npm run typecheck
# Review errors and fix type annotations
```

---

## 🚀 Deployment

Deploy to **Vercel** (recommended for React apps):

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
# Follow prompts to link repo and deploy
```

Or deploy to **GitHub Pages**:

```bash
npm run build
# Push build/ folder to gh-pages branch
```

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 🎯 ATS & Technical Portfolio Summary

For recruiters and ATS screeners evaluating this project:

- **Key Architectural Highlights**: Client-side PDF stream parsing (`pdfjs-dist`), state management via Zustand, containerized execution with Docker, and sub-second UI updates via React 19 concurrent features.
- **ATS Compatibility Features**: Native evaluation of keyword density, section headers, formatting structure, and quantified achievements.
- **Resume-Ready Impact Statement**:
  > *Architected an AI-powered resume parsing & ATS scoring web application using React 19, TypeScript, and Docker, implementing client-side PDF extraction to evaluate candidate ATS compatibility with zero server data retention.*

---

## 📝 License

This project is open source and available under the **MIT License** — see [LICENSE](./LICENSE) for details.

---

## 🙋 Support

Have questions or found a bug? Please open an [Issue](https://github.com/harsh080705/AI-Resume-Analyzer/issues) on GitHub.

---

<p align="center">
  Built with ❤️ using React 19, TypeScript, and modern web technologies.<br>
  <strong>Status:</strong> Active Development ✅
</p>
