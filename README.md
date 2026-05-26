# ProfileAudit AI

> **Production-ready, modern AI-powered LinkedIn Profile Audit SaaS** built with Next.js 16, TypeScript, Tailwind, and OpenAI.

A beautiful, fully functional web application that helps professionals optimize their LinkedIn profiles with instant AI audits, personalized rewrites, recruiter optimization tips, and downloadable PDF reports.

![ProfileAudit AI](https://via.placeholder.com/1200x630/0A0F1C/6366F1?text=ProfileAudit+AI+-+Premium+SaaS)

## ✨ Features

### Core
- **AI Profile Analysis** — Deep analysis of headline, About, experience, skills, ATS compatibility
- **Smart Rewrites** — GPT-powered headline & About section rewrites
- **6-Category Scoring** — Branding, ATS, Keywords, Experience, Networking, Content Strategy
- **Beautiful PDF Reports** — Client-ready exports with jsPDF
- **Audit History** — Persistent local history with one-click view & re-download

### UX & Design
- Premium dark SaaS glassmorphism design system
- Fully responsive + mobile optimized
- Smooth Framer Motion animations
- Instant toast notifications
- Loading states & empty states
- Demo authentication (one-click)

### Developer Experience
- Full TypeScript
- Clean App Router architecture
- Reusable UI components
- Mock + real OpenAI integration (graceful fallback)
- Ready for Supabase, Stripe, Clerk

## 🚀 Quick Start

```bash
# 1. Clone or download the repository
git clone https://github.com/akhilsgdrive-debug/linkedin-profile-audit-ai.git
cd linkedin-profile-audit-ai

# 2. Install dependencies
npm install

# 3. (Optional) Add your OpenAI key for real AI
cp .env.example .env.local
# Edit .env.local and add OPENAI_API_KEY

# 4. Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 🏗️ Tech Stack

- **Framework**: Next.js 16 (App Router) + TypeScript
- **Styling**: Tailwind CSS 4 + Custom glassmorphism design system
- **Animations**: Framer Motion
- **AI**: OpenAI (gpt-4o-mini) with smart mock fallback
- **PDF**: jsPDF + jspdf-autotable
- **State**: React + localStorage (demo)
- **Icons**: Lucide React
- **Toasts**: Sonner
- **Forms**: React Hook Form + Zod (ready to extend)

## 📁 Project Structure

```
app/
├── dashboard/
│   ├── audit/page.tsx          ← Core audit tool
│   ├── history/page.tsx        ← Reports + PDF
│   ├── layout.tsx
│   ├── page.tsx                ← Dashboard overview
├── api/
│   └── audit/route.ts
├── layout.tsx
├── page.tsx                ← Beautiful marketing landing
└── globals.css             ← Premium design tokens

lib/
├── ai.ts                   ← OpenAI + mock audit generator
├── mock-data.ts
├── types.ts
└── utils.ts

components/
├── navbar.tsx
├── auth-provider.tsx
└── ui/                     ← Reusable Button, Card
```

## 🔑 Environment Variables

See `.env.example`. For immediate use, **no keys are required** — the app runs beautifully with high-quality mock audits.

For production AI:
- Add `OPENAI_API_KEY`

## 😢 Deployment (Vercel)

1. Push to GitHub
2. Import project on [Vercel](https://vercel.com)
3. Add environment variables (especially `OPENAI_API_KEY`)
4. Deploy — done!

The project is 100% Vercel-ready.

## 🗄️ Optional: Supabase Setup

1. Create a Supabase project
2. Run the SQL in `supabase/schema.sql`
3. Add credentials to `.env.local`
4. Extend `lib/supabase.ts` (scaffold included in comments)

## 💳 Stripe / Payments (Future)

Pricing page and upgrade flows are UI-ready. Add Stripe:
- Use `@stripe/stripe-js`
- Create checkout sessions in API routes
- Webhook handling for subscription updates

## 🔧 Extending the App

- **Real Auth**: Replace demo `AuthProvider` with Clerk or Supabase Auth
- **Persistent DB**: Use the Supabase schema + RLS policies
- **Resume Parsing**: Add `pdf.js` or `mammoth` on the client or server actions
- **More AI Features**: Add "Generate LinkedIn Post Ideas", "Interview Prep", etc.

## 📸 Screenshots

_Add your own screenshots here after running the app._

- Landing page (hero + pricing)
- Audit input form
- Detailed AI report view
- PDF export example

## 📄 License

MIT — feel free to use as a foundation for your own SaaS products.

---

**Built with ❤️ for ambitious professionals and indie hackers.**

Ready to launch? Add your OpenAI key, customize branding, connect Stripe, and ship.