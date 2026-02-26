# MSME ESG Ready - BRSR Lite for Indian MSMEs

A comprehensive, low-cost SaaS tool for Indian MSME (Micro, Small & Medium Enterprises) businesses to track basic ESG (Environmental, Social, Governance) metrics, generate simplified BRSR-aligned PDF reports for sharing with large listed buyers in their value chain, and prepare for future sustainability demands.

## 🎯 Key Features

- **Simple Onboarding**: Get started in under 10 minutes
- **Multi-tenant Architecture**: Each MSME = one organization with secure data isolation
- **Freemium Model**: Free basic tracking, paid plans for advanced features
- **BRSR-Aligned Reports**: Generate simplified reports mapped to BRSR Principles 3, 6, 8
- **14 ESG Indicators**: Track core environmental, social, and governance metrics
- **Auto-calculations**: GHG Scope 2 emissions, renewable energy %, and more
- **Role-based Access**: Owner, Manager, and Viewer roles
- **DPDP Act 2023 Compliant**: India data privacy compliant

## 🏗️ Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15+ (App Router, Server Actions) |
| Frontend | React 19, TypeScript, Tailwind CSS |
| UI Components | shadcn/ui |
| Forms | React Hook Form + Zod |
| Backend | Next.js API Routes + tRPC |
| Authentication | Auth.js (NextAuth v5) |
| Database | PostgreSQL (Supabase/Neon) |
| ORM | Prisma |
| Charts | Recharts |
| PDF Generation | pdf-lib / react-pdf |
| Testing | Vitest |

## 📋 Prerequisites

- Node.js 20+ 
- PostgreSQL database (Supabase free tier recommended)
- SMTP server for emails (or Resend account)
- (Optional) Google OAuth credentials
- (Optional) Supabase Storage or AWS S3 for file uploads

## 🚀 Quick Start

### 1. Clone and Install

```bash
git clone <repository-url>
cd msme-esg-ready
npm install
```

### 2. Environment Setup

Copy the example environment file:

```bash
cp .env.example .env.local
```

Fill in your environment variables:

```env
# Database (Supabase or Neon)
DATABASE_URL="postgresql://postgres:[password]@db.[project-ref].supabase.co:5432/postgres"
DIRECT_URL="postgresql://postgres:[password]@db.[project-ref].supabase.co:5432/postgres"

# Auth.js
AUTH_SECRET="your-random-secret-min-32-characters"
AUTH_URL="http://localhost:3000"

# Email (Resend recommended for production)
AUTH_RESEND_KEY="re_xxxxxxxx"

# Or SMTP
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USER="your-email@gmail.com"
SMTP_PASSWORD="your-app-password"

# Optional: Google OAuth
AUTH_GOOGLE_ID="your-google-client-id"
AUTH_GOOGLE_SECRET="your-google-client-secret"

# App
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 3. Database Setup

```bash
# Generate Prisma client
npm run db:generate

# Run migrations
npm run db:migrate

# Seed with demo data
npm run db:seed
```

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### 5. Demo Credentials

After seeding, you can log in with:

- **Owner**: `owner@srilakshmitextiles.com` / `Demo@123456`
- **Manager**: `manager@srilakshmitextiles.com` / `Demo@123456`
- **Viewer**: `viewer@srilakshmitextiles.com` / `Demo@123456`

## 📊 ESG Indicators

### Core 8 (Mandatory for Basic Report)

| Indicator | Unit | BRSR Mapping | Auto-calc |
|-----------|------|--------------|-----------|
| Energy Total Consumption | GJ | Principle 6 | No |
| GHG Scope 1 Emissions | tCO₂e | Principle 6 | No |
| GHG Scope 2 Emissions | tCO₂e | Principle 6 | Yes (from energy) |
| Water Withdrawal | KL | Principle 6 | No |
| Waste Generated | MT | Principle 6 | No |
| Waste Recycled % | % | Principle 6 | Yes |
| Procurement from MSMEs | % | Principle 8 | No |
| Avg Payment Days | days | Principle 8 | No |

### Extensions (Additional)

| Indicator | Unit | BRSR Mapping | Auto-calc |
|-----------|------|--------------|-----------|
| Total Employees | number | Principle 3 | No |
| Female Employees % | % | Principle 3 | Yes |
| Safety Incidents | number | Principle 3 | No |
| Training Hours/Employee | hours | Principle 3 | No |
| Renewable Energy % | % | Principle 6 | Yes |
| Hazardous Waste | MT | Principle 6 | No |

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run with UI
npm run test:ui

# Run with coverage
npm run test -- --coverage
```

## 📦 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Import project in Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

```bash
# Using Vercel CLI
vercel --prod
```

### Environment Variables for Production

Make sure to set these in your deployment platform:

```env
# Required
DATABASE_URL=
AUTH_SECRET=
AUTH_URL=

# Email (choose one)
AUTH_RESEND_KEY=
# OR
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASSWORD=

# Optional but recommended
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
```

## 🏛️ Project Structure

```
msme-esg-ready/
├── prisma/
│   ├── schema.prisma      # Database schema
│   └── seed.ts            # Demo data seeding
├── src/
│   ├── app/               # Next.js App Router
│   │   ├── api/           # API routes
│   │   ├── auth/          # Auth pages (login, register)
│   │   ├── dashboard/     # Dashboard
│   │   ├── data-entry/    # ESG data entry forms
│   │   ├── reports/       # Report generation
│   │   └── settings/      # User settings
│   ├── components/
│   │   ├── ui/            # shadcn/ui components
│   │   ├── dashboard/     # Dashboard components
│   │   └── forms/         # Form components
│   ├── hooks/             # Custom React hooks
│   ├── lib/
│   │   ├── trpc/          # tRPC client & utils
│   │   └── utils.ts       # Utility functions
│   ├── server/
│   │   ├── auth/          # Auth.js configuration
│   │   ├── db/            # Prisma client
│   │   └── trpc/          # tRPC routers
│   └── types/             # TypeScript types
├── tests/
│   └── unit/              # Unit tests
└── package.json
```

## 🔐 Security Features

- **Row Level Security**: Organization-scoped data access
- **Password Requirements**: Min 8 chars, uppercase, lowercase, number
- **Rate Limiting**: On authentication endpoints
- **HTTPS Only**: Secure cookie settings
- **DPDP Act 2023**: India data privacy compliant
- **Input Sanitization**: Zod validation on all inputs
- **Audit Logging**: Activity tracking for compliance

## 🎨 Customization

### Adding New Indicators

1. Add to `EsgIndicator` enum in `prisma/schema.prisma`
2. Add metadata in `prisma/seed.ts`
3. Update forms in `src/app/data-entry/page.tsx`
4. Run migration: `npm run db:migrate`

### Theming

Edit `tailwind.config.ts` and `src/app/globals.css` to customize:

- Colors
- Fonts
- Border radius
- Shadows

## 📄 License

MIT License - See LICENSE file for details

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 🆘 Support

- Documentation: [docs.msmeesgready.com](https://docs.msmeesgready.com)
- Email: support@msmeesgready.com
- Issues: [GitHub Issues](https://github.com/yourorg/msme-esg-ready/issues)

## 🙏 Acknowledgments

- Built for Indian MSMEs in manufacturing, textile, automotive, and food sectors
- Inspired by SEBI BRSR framework
- Special thanks to the Tamil Nadu MSME community for feedback

---

**Built with ❤️ for Indian MSMEs**
