# Email Client

A lightweight, self-hosted email client that connects to Gmail and Microsoft Outlook.

## Overview

This is a stripped-down, open-source email client built for simplicity and privacy. It connects to your existing Gmail or Microsoft 365 account via OAuth - your emails stay in Gmail/Outlook, not stored on this server.

### Features

- **Gmail & Outlook Integration** - Connect your existing email accounts
- **Modern UI** - Clean, responsive interface with dark mode support
- **Templates** - Save and reuse email templates
- **Keyboard Shortcuts** - Fast navigation with hotkeys
- **Labels/Folders** - Full support for Gmail labels and Outlook folders
- **PWA Support** - Install as a progressive web app
- **Notes** - Add private notes to email threads
- **Self-Hostable** - Run on your own infrastructure

### What's NOT Included

This version has been stripped of:
- AI features (auto-compose, summaries, etc.)
- Analytics/tracking (PostHog, Datadog)
- Billing/subscriptions (Autumn)
- Voice/phone features (Twilio, ElevenLabs)
- Marketing pages and email campaigns

## Tech Stack

- **Frontend**: React Router 7, React, TypeScript, TailwindCSS, Radix UI
- **Backend**: Hono, Cloudflare Workers
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Better Auth (Google & Microsoft OAuth)
- **Cache**: Redis (Upstash)

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [pnpm](https://pnpm.io/) v10+
- [Docker](https://docs.docker.com/engine/install/) v20+

### Quick Start

1. **Clone and Install**

   ```bash
   git clone <repository-url>
   cd Zero
   pnpm install
   ```

2. **Start Database**

   ```bash
   pnpm docker:db:up
   ```

3. **Configure Environment**

   Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

   Edit `.env` with your values (see [Environment Setup](#environment-setup) below).

4. **Initialize Database**

   ```bash
   pnpm db:push
   ```

5. **Start Development Server**

   ```bash
   pnpm dev
   ```

6. **Open in Browser**

   Visit [http://localhost:3000](http://localhost:3000)

## Environment Setup

### Required Variables

```env
# App URLs
VITE_PUBLIC_APP_URL=http://localhost:3000
VITE_PUBLIC_BACKEND_URL=http://localhost:8787

# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/zerodotemail"

# Auth Secret (generate with: openssl rand -hex 32)
BETTER_AUTH_SECRET=your-random-secret-here
BETTER_AUTH_URL=http://localhost:3000

# Cookie Domain
COOKIE_DOMAIN="localhost"

# Redis (for rate limiting and caching)
REDIS_URL="http://localhost:8079"
REDIS_TOKEN="upstash-local-token"

NODE_ENV="development"
```

### Google OAuth Setup (for Gmail)

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project
3. Enable these APIs:
   - [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com)
   - [People API](https://console.cloud.google.com/apis/library/people.googleapis.com)
4. Create OAuth 2.0 credentials (Web application type)
5. Add authorized redirect URI: `http://localhost:8787/api/auth/callback/google`
6. Add to `.env`:
   ```env
   GOOGLE_CLIENT_ID=your-client-id
   GOOGLE_CLIENT_SECRET=your-client-secret
   ```
7. Add yourself as a test user in [OAuth consent screen](https://console.cloud.google.com/auth/audience)

### Microsoft OAuth Setup (for Outlook)

1. Go to [Azure Portal](https://portal.azure.com)
2. Register a new application in Azure Active Directory
3. Add redirect URI: `http://localhost:8787/api/auth/callback/microsoft`
4. Create a client secret
5. Add API permissions: `Mail.Read`, `Mail.Send`, `User.Read`
6. Add to `.env`:
   ```env
   MICROSOFT_CLIENT_ID=your-client-id
   MICROSOFT_CLIENT_SECRET=your-client-secret
   ```

## Database Commands

```bash
# Start PostgreSQL with Docker
pnpm docker:db:up

# Stop database
pnpm docker:db:stop

# Remove database (deletes data)
pnpm docker:db:down

# Set up database tables
pnpm db:push

# Generate migration files
pnpm db:generate

# Apply migrations
pnpm db:migrate

# Open database UI
pnpm db:studio
```

## Development

```bash
# Start all services
pnpm dev

# Build for production
pnpm build

# Run linter
pnpm lint

# Format code
pnpm format
```

## Project Structure

```
Zero/
├── apps/
│   ├── mail/           # Frontend (React Router 7)
│   │   ├── app/        # Route components
│   │   ├── components/ # UI components
│   │   ├── hooks/      # React hooks
│   │   └── lib/        # Utilities
│   └── server/         # Backend (Hono/Cloudflare Workers)
│       ├── src/
│       │   ├── lib/    # Core libraries
│       │   ├── routes/ # API routes
│       │   └── trpc/   # tRPC routers
│       └── drizzle/    # Database schema
├── packages/           # Shared packages
└── docker-compose.db.yaml
```

## Deployment

This app is designed to deploy to Cloudflare:
- Frontend: Cloudflare Workers
- Backend: Cloudflare Workers
- Database: Use a managed PostgreSQL (Neon, Supabase, etc.)
- Cache: Upstash Redis

```bash
# Deploy frontend
pnpm deploy:frontend

# Deploy backend
pnpm deploy:backend
```

## License

This is based on the Zero email client. See the original project for license details.
