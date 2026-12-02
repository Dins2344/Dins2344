# Dinson C D
 
Full-stack developer working mostly in Node.js, TypeScript and React. I spent two years at Neutrinos in Bangalore building backend APIs and microservices for Manulife, Sun Life and a UAE bank. Since January 2026 I've been freelancing: GaragePulse, a workshop management platform, runs in production at a garage in Kerala, and I've shipped a few products of my own alongside it.
 
I'm looking for a full-time role, remote or onsite.
Email: dinson.cd@gmail.com · [LinkedIn](https://www.linkedin.com/in/dinson-davis-61164b165/) · [LeetCode](https://leetcode.com/dinson23)
 
## Projects
 
### GaragePulse: workshop management platform
[Live](https://dctech.space/home) · [API](https://github.com/Dins2344/garageCrm-be) · [Web](https://github.com/Dins2344/garageCrm-fe) · [Mobile](https://github.com/Dins2344/garageCrm-app)
 
Job cards, estimates, invoicing, inventory, customers, vehicles, staff and service reminders for independent garages. It replaced paper job cards at the workshop it was built for.
 
- Multi-tenant API on Express 5, TypeScript and PostgreSQL (Drizzle). Every record is scoped to a garage, and tenant-isolation tests check that one garage gets a 404 for another garage's data.
- Layered as route → controller → usecase → model, with Zod validation, OpenAPI docs, and service reminders sent by SMS and email from a cron job.
- Tested with Vitest and Supertest against an in-process Postgres (PGlite). A push to `main` builds a Docker image and redeploys to EC2 through GitHub Actions.
- React 19 web app (React Hook Form, Zod, Recharts, Testing Library) and a React Native app for mechanics.
### ChatFlow AI: RAG chatbot platform
[Code](https://github.com/Dins2344/chatFlow)
 
Train a chatbot on a web page or uploaded documents, then embed it on any site with one script tag.
 
- RAG pipeline: chunking, OpenAI embeddings, pgvector similarity search, and answers from Claude, OpenAI or Gemini, chosen per bot.
- Stripe billing with monthly quotas, per-IP rate limiting, per-bot domain allowlists and SSRF-guarded URL fetching.
- MongoDB for application data, PostgreSQL with pgvector for embeddings, Redis for caching and counters. Deployed with Docker behind nginx on a single EC2 t2.micro.
### Trove: offline semantic file search for Windows
[Download](https://github.com/Dins2344/trove/releases) · [Code](https://github.com/Dins2344/trove)
 
- Finds passages in your own files by meaning, using a transformer model that runs on the device. No account, API key or server.
- Hybrid SQLite FTS5 and vector search: 4 ms median and 6 ms p95 across 2,200 passages, with 106 unit and integration tests running in CI.
### MyGarage: car and bike records for Android
[Google Play](https://play.google.com/store/apps/details?id=com.dctechs.mygarage)
 
- Offline-first Expo / React Native app. Vehicle papers live in encrypted SQLite, on-device OCR reads expiry dates from scans, and reminders go out before insurance, PUC or service fall due.
- Optional cloud sync and family sharing. Files are encrypted on the phone (AES-256-GCM) before upload to a Node.js and PostgreSQL API.
## Tech I work with
 
- Languages: TypeScript, JavaScript
- Frontend: React, React Native (Expo), Electron, Tailwind CSS, React Hook Form, Recharts
- Backend: Node.js, Express, REST, Zod, JWT, OpenAPI
- Data: PostgreSQL (Drizzle), MongoDB (Mongoose), Redis, SQLite, pgvector
- Testing and delivery: Vitest, Supertest, Testing Library, Docker, GitHub Actions, AWS EC2, nginx
 
