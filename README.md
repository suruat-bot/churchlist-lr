# ChurchList LR

A simple, mobile-first church directory for Liberia.

**Live:** https://suruat-bot.github.io/churchlist-lr

---

## What it does

- Lists churches in Liberia with name, location, neighborhood, denomination
- Filter by denomination (Baptist, Pentecostal, Charismatic, etc.)
- Search by name, neighborhood, or denomination
- Mobile-first design (works on 3G, low-storage Android devices)
- No app download required — just a link

## Why it exists

There is no reliable digital directory of churches in Liberia. Pastors can not reach their communities beyond word of mouth. Diaspora families can not find a church near their relatives back home. This fills that gap.

---

## Data

Church data is in `churches.json`. Fields:
- `name` — church name
- `city`, `county`, `neighborhood` — location
- `denomination` — faith tradition
- `founded` — founding year (if known)
- `note` — any notable info
- `whatsapp`, `phone` — contact (to be filled in)
- `verified` — has the church claimed/confirmed their listing

Currently: 20 Monrovia churches (seed data). Needs expansion.

---

## How to add churches

Edit `churches.json` and increment the `id`. The site is a static JSON + HTML app — no backend needed.

For bulk imports, a Google Sheet → JSON export workflow is planned.

---

## Roadmap

- [ ] More churches (goal: 200 Monrovia, 50 upcountry)
- [ ] Church claiming/verification flow (WhatsApp-based)
- [ ] Service times + Easter/special event listings
- [ ] Epyst integration (link to sermon decks from church profile)
- [ ] LibEx integration (church as donation/giving point)
- [ ] Multi-county support (Bong, Nimba, Grand Bassa, etc.)

---

## Connection to broader Liberia stack

- **ChurchList LR** → discovery layer (find a church)
- **Epyst** → content layer (share what the church teaches)
- **LibEx** → financial layer (send money to/from Liberia)
- **Internet stations** → infrastructure layer (connectivity)

---

*Bootstrapped by Suruat, March 2026. For Taurus Omejia / Liberia focus.*
