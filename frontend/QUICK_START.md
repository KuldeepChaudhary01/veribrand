# VeriBrand Frontend - Quick Start Guide

## 🎉 Conversion Complete!
Your frontend has been successfully converted from TypeScript to React (JavaScript).

## ✅ What Changed

### Before (TypeScript):
- `.tsx` and `.ts` files
- Type annotations everywhere
- `tsconfig.json`
- TypeScript dependencies

### After (React/JavaScript):
- `.jsx` and `.js` files  
- Pure JavaScript with JSX
- No TypeScript config
- Cleaner `package.json`

## 🚀 Getting Started

```bash
# 1. Install dependencies (TypeScript packages removed)
npm install

# 2. Run development server
npm run dev

# 3. Open in browser
# http://localhost:3000
```

## 📁 Project Structure

```
frontend/
├── app/
│   ├── layout.jsx              # Root layout
│   ├── page.jsx                # Dashboard (main page)
│   ├── submit/page.jsx         # Audit Studio
│   ├── review/page.jsx         # Review Queue
│   ├── upload/page.jsx         # Guideline Upload
│   └── guidelines/
│       ├── page.jsx            # Guidelines Directory
│       └── builder/page.jsx    # Policy Builder
├── components/
│   ├── Navbar.jsx              # Navigation bar
│   └── Footer.jsx              # Footer component
├── next.config.js
└── package.json
```

## 🔧 Available Scripts

```bash
npm run dev      # Start development server (port 3000)
npm run build    # Build for production
npm start        # Start production server
npm run lint     # Run ESLint
```

## 🌐 Pages & Routes

| Page | Route | Description |
|------|-------|-------------|
| Dashboard | `/` | Executive command center with KPIs |
| Audit Studio | `/submit` | Submit text/visual content for audit |
| Review Queue | `/review` | Review flagged submissions |
| Upload Guidelines | `/upload` | Upload brand guideline documents |
| Guidelines Directory | `/guidelines` | View all uploaded guidelines |
| Policy Builder | `/guidelines/builder` | Interactive policy builder |

## 🔗 Backend Integration

The frontend connects to the FastAPI backend:
- **Dev**: `http://localhost:8000`
- **Prod**: `https://veribrand-backend.onrender.com`

Set via environment variable:
```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## ✨ Features

✅ Brand compliance auditing (text & visual)
✅ AI-powered content rewrites (Gemini 2.5 Flash)
✅ Multi-modal visual analysis (WCAG contrast, color palette)
✅ Real-time dashboard with analytics
✅ Guideline management system
✅ Reviewer decision workflow
✅ Living feedback loop

## 🎨 Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: React 19.3 (JavaScript/JSX)
- **Styling**: Tailwind CSS 4.3
- **Icons**: Lucide React 1.78
- **Backend**: FastAPI (Python)

## 🐛 Troubleshooting

### Port already in use
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9
```

### Dependencies issues
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
```

### Build errors
```bash
# Clear Next.js cache
rm -rf .next
npm run dev
```

## 📝 Development Notes

- All features from TypeScript version are preserved
- No breaking changes to functionality
- PropTypes can be added for runtime validation if needed
- JSDoc comments can provide IDE autocomplete

## 🤝 Team KR8

**CodeZen India 2026 - Top 50 Finalist**

- Rishu Raj - Team Lead
- Kuldeep Chaudhary - Backend & Database
- Krishna Bhist - Frontend & UI/UX
- Daksh Mehrotra - AI/ML Pipeline

---

**Live Demo**: https://veribrand.xyz

**GitHub**: https://github.com/rajrishu1401/VeriBrand
