# Consent Live Data Platform

A production-ready, consent-based remote data sharing platform between two people.

## Product Overview

**FOLLOWER** = Person receiving data  
**FOLLOWEE** = Device owner who explicitly consents to share specific data

### Core Principle
> "One-time consent, minimal ongoing interaction, immediate revocation."

## Key Features

- ✅ Explicit, granular consent per permission
- ✅ One-time secure invitation URL
- ✅ Mobile-first Hebrew RTL interface
- ✅ Electronic signature with immutable records
- ✅ Identity verification
- ✅ Real-time data only (no fake data)
- ✅ Instant revocation capability
- ✅ Audit logging of all actions
- ✅ Privacy-first architecture
- ✅ Browser-based (no native app installation)

## Supported Data Sources

- 📍 Location (browser Geolocation API)
- 📹 Camera (browser WebRTC API)
- 🎤 Microphone (browser WebRTC API)
- 🖥️ Screen Sharing (browser APIs)
- 📧 Email reporting

## Technology Stack

- **Frontend:** Next.js, TypeScript, Tailwind CSS, RTL support
- **Backend:** Node.js, Express
- **Database:** Supabase (PostgreSQL)
- **Authentication:** Supabase Auth
- **Storage:** Supabase Storage (private documents)
- **Email:** Resend/SendGrid
- **Security:** HTTPS, RLS, secure tokens, audit logging

## Architecture

```
consent-live-data/
├── apps/
│   ├── web/                 # Next.js frontend
│   │   ├── app/
│   │   ├── components/
│   │   ├── lib/
│   │   └── public/
│   └── api/                 # Backend API
│       ├── src/
│       ├── routes/
│       └── middleware/
├── packages/
│   ├── database/            # Supabase schemas
│   ├── shared/              # Shared types & utils
│   └── email/               # Email templates
├── docs/
└── docker-compose.yml
```

## Getting Started

### Prerequisites

- Node.js 18+
- Supabase project
- Resend/SendGrid account
- GitHub account

### Installation

```bash
# Clone repository
git clone https://github.com/morf829-cell/consent-live-data.git
cd consent-live-data

# Install dependencies
pnpm install

# Setup environment variables
cp .env.example .env.local

# Run database migrations
pnpm db:migrate

# Start development servers
pnpm dev
```

## Development Roadmap

### Phase 1: Core Infrastructure
- [x] Project initialization
- [ ] Database schema
- [ ] Authentication system
- [ ] Basic UI components

### Phase 2: Follower Flow
- [ ] Agreement creation
- [ ] Agreement locking
- [ ] Invitation link generation
- [ ] Dashboard layout

### Phase 3: Followee Flow
- [ ] Onboarding screens
- [ ] Identity verification
- [ ] Consent confirmation
- [ ] Electronic signature

### Phase 4: Data Sources
- [ ] Location integration
- [ ] Camera integration
- [ ] Microphone integration
- [ ] Screen sharing integration

### Phase 5: Live Data & Revocation
- [ ] Live data display
- [ ] Map integration
- [ ] Single permission revocation
- [ ] Bulk revocation

### Phase 6: Email & Notifications
- [ ] Email templates
- [ ] Event-based emails
- [ ] Audit logging
- [ ] Security notifications

## Security & Compliance

✅ No Apple Account/iCloud password storage  
✅ No third-party credential collection  
✅ No bypass of browser/OS security controls  
✅ Real data only (no fake monitoring)  
✅ Explicit per-permission consent  
✅ Immutable consent records  
✅ Complete audit trail  
✅ Row-level security (RLS)  
✅ Private storage for sensitive documents  

## Privacy

Users can:
- View consent agreement
- See all active permissions
- Revoke individual permissions
- Revoke all permissions instantly
- Delete account and data
- Download their data
- View audit log

See [Privacy Policy](./docs/PRIVACY.md) and [Terms](./docs/TERMS.md)

## License

MIT License - See LICENSE file

## Support

For issues and questions: [GitHub Issues](https://github.com/morf829-cell/consent-live-data/issues)
