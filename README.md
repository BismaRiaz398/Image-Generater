# imagify

AI-powered text-to-image generator built with React, Node.js, MongoDB, ClipDrop API, and Razorpay.

## Features

- Landing page with hero, how-it-works, testimonials, and CTA
- User registration and login (JWT)
- AI image generation from text prompts (ClipDrop)
- Credit-based usage (5 free credits on signup)
- Purchase credits via Razorpay (Basic, Advanced, Business plans)

## Setup

### 1. Backend

```bash
cd server
npm install
cp .env.example .env
# Fill in MongoDB, JWT, ClipDrop, and Razorpay credentials
npm run dev
```

### 2. Frontend

```bash
cd client
npm install
cp .env.example .env
# Set VITE_BACKEND_URL and VITE_RAZORPAY_KEY_ID
npm run dev
```

Open http://localhost:5173

## Environment variables

| Variable | Where | Description |
|----------|-------|-------------|
| `MONGODB_URI` | server | MongoDB connection string |
| `JWT_SECRET` | server | Secret for JWT signing |
| `CLIPDROP_API` | server | [ClipDrop API](https://clipdrop.co/apis) key |
| `RAZORPAY_KEY_ID` | server + client | Razorpay key ID |
| `RAZORPAY_KEY_SECRET` | server | Razorpay key secret |
| `CURRENCY` | server | Payment currency (e.g. USD) |
| `VITE_BACKEND_URL` | client | Backend URL (default `http://localhost:4000`) |
