# SYNERGY Global

**BOOK RADIO — Where Books, Authors & Readers Connect.**

Listen live. Discover new books. Meet remarkable authors.
Experience literature in a whole new way.

SYNERGY Global is a global book radio platform where authors appear on live
radio and video programmes, readers discover books and authors, publishers
promote titles, hosts manage shows, and administrators operate the network
from one central dashboard.

## Status

- ✅ Technical blueprint complete — see
  [`docs/synergy-global-technical-blueprint.pdf`](docs/synergy-global-technical-blueprint.pdf)
  (26 pages: MVP/V1/V2 phasing, live radio/video architecture, broadcast
  failover, PostgreSQL data model, `/api/v1` catalogue, dashboards and RBAC,
  memberships/payments, security, privacy, content rights, provider
  decisions, scalability, roadmap, risks, owner decisions checklist)
- ✅ Working MVP prototype built in Muse (live app, not in this repo):
  homepage with looping hero video and persistent player, 12 shows,
  timezone-aware schedule, authors, books with large cover artwork, episodes,
  events, book clubs, literary news, global search, membership, animated
  client reviews, and Listener / Author / Host / Publisher / Admin
  dashboards with saved submissions, follows, saves, reminders and chat
- ⏳ Production build: real streaming infrastructure, public accounts,
  Stripe/Paystack payments, transactional email/push, live video provider

## Design

- Netflix-inspired colour theme: near-black, red accent, white/grey text
  (colours only — SYNERGY Global branding throughout)
- Short looping video behind the homepage headline
- Large, gallery-style book covers (≈200×286px desktop, 3 per row)
  with original cover artwork on every book
- Animated client reviews carousel (European reviewers)

## Principles

- Never fabricate ISBNs, publishers, awards, reviews, or book information.
  Only verified or supplied information is displayed.
- Demo/sample content is always clearly marked.
- No fake functionality that appears operational when it is not.
  Unconfigured integrations show honest "not configured" states.

## Open owner decisions

1. Domain name
2. Broadcast source (studio/home setup or hosted radio service)
3. Launch countries and currencies (Stripe vs Paystack first)
4. Real launch shows, hosts, authors, and books
5. Content rights for broadcast (music, interviews, books)
6. Moderation policy for live chat and book clubs

## Repository layout

```
.
├── README.md
└── docs/
    └── synergy-global-technical-blueprint.pdf
```

Production application code will be added here as the build begins,
following the blueprint.
