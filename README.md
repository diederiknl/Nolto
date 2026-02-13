# 🌐 Nolto — Federated Professional Network

[![Codeberg](https://img.shields.io/badge/Codeberg-2185D0?logo=codeberg&logoColor=white)](https://codeberg.org/Tensetti/Nolto)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/Jtensetti/fediverse-career-nexus)

Nolto was an experimental federated professional networking platform built on ActivityPub.

It combined profile-based networking, job listings, and long-form content with Fediverse interoperability. The public instance has been shut down, but the code remains available for transparency, learning, and further development.

---

## Project Status

The hosted instance is permanently offline.

Before shutdown, users were provided with:
- A GDPR Article 20 structured data export
- An ActivityPub-compatible export (including following list)

All hosted user data has been deleted.

---

## Features (Implemented)

- CV-style professional profiles
- Skills, endorsements, and recommendations
- Professional connections and messaging
- Structured job board
- Articles and events
- ActivityPub federation (actors, inbox/outbox, follow flow)
- WebFinger discovery
- HTTP signature verification
- Domain and actor moderation

---

## Tech Stack

- React 18 + TypeScript + Vite  
- Tailwind CSS + shadcn/ui  
- Supabase (Postgres + Edge Functions)  
- ActivityPub + HTTP Signatures  
- Supabase Auth  
- TanStack Query  

---

## AI-Assisted Development

Parts of the codebase were developed using AI-assisted tooling.

Architecture, data modeling, federation logic, and infrastructure decisions were manual.

AI reduced implementation time. Responsibility remained human.

---

<<<<<<< HEAD
## License
=======
## 📁 Project Structure

```
src/
├── components/          # React components
│   ├── common/          # Shared components (buttons, cards, etc.)
│   ├── homepage/        # Landing page components
│   ├── onboarding/      # User onboarding flow
│   ├── profile/         # Profile-related components
│   └── ui/              # shadcn/ui components
├── contexts/            # React contexts (Auth)
├── hooks/               # Custom React hooks
├── i18n/                # Internationalization
├── pages/               # Route components
├── services/            # API service layer
└── integrations/        # Supabase client & types

supabase/
├── functions/           # Edge Functions (Deno)
│   ├── actor/           # ActivityPub actor endpoint
│   ├── inbox/           # ActivityPub inbox
│   ├── outbox/          # ActivityPub outbox
│   ├── webfinger/       # WebFinger discovery
│   └── ...              # Other functions
└── migrations/          # Database migrations
```

---

## 🌍 Federation Guide

Nolto implements the ActivityPub protocol for federation with other Fediverse instances (Mastodon, Pleroma, etc.).

### Endpoints
- `/.well-known/webfinger` — WebFinger discovery
- `/.well-known/nodeinfo` — NodeInfo for instance metadata
- `/actor/:username` — ActivityPub actor profile
- `/inbox` — Shared inbox for receiving activities
- `/actor/:username/outbox` — User's outbox
- `/actor/:username/followers` — Followers collection
- `/actor/:username/following` — Following collection

### WebFinger test calls
- ❌ `/.well-known/webfinger?resource=acct:alice@nolto.social`
- ❌ `/.well-known/webfinger?resource=acct:not-a-user@nolto.social` (should return 404)
- ❌ `/.well-known/webfinger?resource=mailto:alice@nolto.social` (should return 400)
- ❌ `/.well-known/webfinger?resource=acct:alice@otherdomain.tld` (should return 400)

### Supported Activities
- **Create** — Posts, articles
- **Follow** / **Accept** / **Reject** — Follow relationships
- **Undo** — Undo follows
- **Like** — Reactions
- **Announce** — Boosts/reshares

---

## 🛣️ Roadmap

- [ ] Generate RSA keys at signup for every actor
- [ ] Actor-level moderation UI enhancements
- [ ] Increase test coverage to ≥ 80%
- [ ] Mobile app (React Native)
- [ ] Enhanced analytics dashboard
- [ ] Stripe integration for premium features

---

## 🤝 Contributing

We welcome contributions! Check out our issues for good first tasks.
Given how this project is built, the most valuable contributions right now are often bug reports, federation edge cases, security review, and documentation.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📜 License
>>>>>>> codeberg/main

This project is [MIT Licensed](LICENSE).

---

## 🔗 Links

- [Documentation](docs/)
- [API Spec](docs/openapi.yaml)
- [Code of Conduct](CODE_OF_CONDUCT.md)

---

> To everyone who joined, tested, or supported the project in good faith, thank you. It meant more than you know.
