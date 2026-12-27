# Shabana's Cosmetics API

Node.js + Express + MongoDB starter API.

## Setup
```bash
npm install
cp .env.example .env
# Add your MongoDB connection string to .env
npm run dev
```

## Endpoints
- GET /api/health
- GET /api/products
- GET /api/products/:id
- POST /api/products
- PATCH /api/products/:id
- DELETE /api/products/:id

## Production security checklist
This starter intentionally does not expose public admin write access as production-ready. Before deployment, add admin authentication/authorization, rate limiting, request validation, secure CORS allowlists, logging, and HTTPS. Configure secrets only in the hosting provider's environment settings. Orders, payments and customer accounts are not implemented yet.