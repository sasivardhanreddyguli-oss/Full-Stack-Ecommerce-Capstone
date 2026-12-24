# ShopSphere — Full-Stack E-Commerce Capstone

A modular e-commerce product catalog built with React, React Router, Express, MongoDB, and JWT authentication. Checkout is a demo flow; no real payments are processed.

## Features
- Responsive storefront, product search, category filters, sorting
- Product detail pages and client-side routing
- Register/login with hashed passwords and JWT
- MongoDB product and user models
- REST API with validation and centralized error handling
- Persistent cart in browser local storage
- Demo checkout confirmation (no payment collection)
- Production build support and deployment configuration

## Architecture
```text
shopsphere-capstone/
├── client/                 # React + Vite frontend
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
└── server/                 # Express REST API
    ├── src/
    │   ├── config/
    │   ├── middleware/
    │   ├── models/
    │   ├── routes/
    │   └── index.js
    ├── .env.example
    └── package.json
```

## Run locally
### Requirements
- Node.js 18+
- MongoDB database (local or MongoDB Atlas)

### 1. Start backend
```bash
cd server
npm install
cp .env.example .env
# Set MONGODB_URI and JWT_SECRET in .env
npm run seed
npm run dev
```
API runs at `http://localhost:5000`.

### 2. Start frontend
Open a second terminal:
```bash
cd client
npm install
cp .env.example .env
npm run dev
```
Open the Vite URL shown in the terminal (usually `http://localhost:5173`).

## Environment variables
### server/.env
- `PORT=5000`
- `MONGODB_URI=your_mongodb_connection_string`
- `JWT_SECRET=replace_with_a_long_random_secret`
- `CLIENT_ORIGIN=http://localhost:5173`

### client/.env
- `VITE_API_URL=http://localhost:5000/api`

## Deploy
### Backend — Render
1. Push the project to GitHub.
2. Create a new **Web Service** on Render and select the repository.
3. Set Root Directory to `server`.
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Add `MONGODB_URI`, `JWT_SECRET`, and `CLIENT_ORIGIN` environment variables.
7. Deploy and copy the backend URL, e.g. `https://your-api.onrender.com`.

### Frontend — Vercel
1. Import the same GitHub repository into Vercel.
2. Set Root Directory to `client`.
3. Add `VITE_API_URL=https://your-api.onrender.com/api`.
4. Deploy.
5. Add your Vercel URL to the backend's `CLIENT_ORIGIN` on Render, then redeploy the backend.

### SPA routing
`client/vercel.json` includes a rewrite so React Router routes resolve correctly on refresh.

## API endpoints
- `GET /api/health`
- `GET /api/products`
- `GET /api/products/:id`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me` (Bearer token)
- `POST /api/orders` (Bearer token; demo order record)

## Before submission
- Add your own screenshots to the README.
- Replace demo product images if desired and verify image licensing.
- Test registration, login, filters, product details, cart, and demo checkout.
- Deploy both services and paste the public frontend URL into your submission.
- Never commit `.env` files or real secrets.
