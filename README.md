# Hi, I'm Jorge 👋

**Full Stack Developer · AI Systems** — Quito, Ecuador 🇪🇨 · Open to remote roles

I build AI-powered systems for real businesses and keep them running in production: WhatsApp AI assistants, management apps, websites and the integrations that connect them (Meta, WhatsApp, Google).

🔨 Founder of **[Hola Bebop](https://holabebop.pages.dev)**, a custom software studio with **3 paying clients under contract** (monthly maintenance and support)

🌐 Spanish (native) · English (professional working proficiency)

## 🏥 In production: full system for an aesthetic medicine clinic in Quito

*Paid client work. The code is private; happy to walk through it in an interview.*

| Project | What it does | Stack |
|---|---|---|
| **WhatsApp AI assistant** | Answers questions, shares prices and books appointments 24/7. In one month it handled 100+ people, 72% outside business hours. | Python · FastAPI · Gemini · WhatsApp Cloud API · Render |
| **Management app** | Calendar, chat inbox, CRM pipeline, payments, weekly goals and reports for the clinic staff. | React 19 · TypeScript · Vite · Supabase |
| **Meta Conversions API integration** | Tells Meta which ads bring appointments and paying patients, without sending personal data, so ads optimize for real sales. | Python · Meta CAPI · Supabase |
| **Clinic website** | Treatment catalog with direct WhatsApp booking. | HTML · CSS · JS · Cloudflare |

**How I keep it reliable**
- Fallback model + holding message + staff alert when the LLM fails, so patients never hit a dead end.
- Booking runs as a PostgreSQL function with a lock and capacity check, so concurrent requests can't double-book.
- Row-level security (RLS), weekly encrypted backups with GitHub Actions, health checks, daily uptime monitoring and monthly security reviews.
- **34 automated tests** (pytest). Changes go through branches, pull requests and code review.

## 📦 Open source

**[telefonos-ecuador](https://github.com/jorgebaiser-glitch/telefonos-ecuador)** — Python library that normalizes and matches Ecuadorian phone numbers (+593) in any format. **42 tests** with pytest and CI with GitHub Actions on Python 3.10 and 3.14. Born from a real production bug.

## 🛠️ Other work

| Project | What it does | Stack |
|---|---|---|
| **onpaper.ec** | Catalog of ~100 packaging models, size guide, WhatsApp quotes and SEO. | HTML · CSS · JS · Cloudflare |
| **Box quote calculator** | Customers choose size, material and quantity and get an instant quote. | JavaScript |
| **Order tracking tool** | Orders and performance tracking for a sticker print business. | JavaScript |
| **Revenue-loss calculator** | Interactive funnel that estimates how much a business loses per month and routes leads to WhatsApp. | JavaScript · Cloudflare Pages |
| **Interactive prototypes** | Clickable demos for prospects (gyms, clinics, ice-cream shops) with sample data. | JavaScript · Cloudflare Workers |
| **Oficina Bebop** | Internal app where 13 AI agents (sales, content, ads, support, competitor research, QA, uptime monitoring, security) prepare work that I review and approve, with a database and scheduled tasks. | JavaScript · database · AI agents · scheduled tasks |

## 🧰 Stack

Python · FastAPI · pytest · JavaScript · TypeScript · React · Vite · SQL · Supabase/PostgreSQL · Cloudflare (Pages, Workers) · Render · Git · GitHub Actions · WhatsApp Cloud API · Meta APIs · Gemini · Claude · MCP

**Currently learning:** Docker, RAG and evals.

## 📫 Contact

jorgebaiser@gmail.com · [LinkedIn](https://www.linkedin.com/in/jorge-rodrigo-diaz-rodr%C3%ADguez-5bb82a211/) · [holabebop.pages.dev](https://holabebop.pages.dev)

---

### 🇪🇸 En español

Desarrollador full stack en Quito. Construyo y mantengo en producción sistemas con IA para negocios reales: asistentes de WhatsApp que responden y agendan 24/7, apps de gestión (agenda, CRM, cobros, reportes), webs, cotizadores y conexiones con Meta para saber qué anuncios traen clientes que pagan. Fundador de Hola Bebop, con 3 clientes bajo contrato. Trabajo con pruebas automáticas (pytest), Pull Requests y revisión de código, y publico código abierto como [telefonos-ecuador](https://github.com/jorgebaiser-glitch/telefonos-ecuador). Los repositorios de clientes son privados; con gusto muestro el código en una entrevista.
