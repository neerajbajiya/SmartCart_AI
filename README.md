# SmartCart AI 🛍️

A modern, AI-powered e-commerce platform with intelligent product recommendations and seamless shopping experience.

## 🚀 Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Radix UI
- **Backend**: Node.js, Express.js, TypeScript, Passport.js
- **Database**: PostgreSQL with Drizzle ORM (in-memory fallback)
- **Authentication**: JWT, Google OAuth 2.0
- **Payments**: Stripe integration

## ✨ Features

- 🛒 Product catalog with smart search and filters
- 🤖 AI-powered product recommendations
- 🔐 JWT authentication with Google OAuth
- 💳 Stripe payment processing
- 📱 Responsive design with dark/light themes
- 👤 User accounts and order management

## 🚀 Quick Start

1. **Clone and install**
   ```bash
   git clone <repo-url>
   cd SmartCart AI
   npm install
   ```

2. **Set up environment**
   ```bash
   # Create .env file with:
   NODE_ENV=development
   PORT=5000
   JWT_SECRET=your-secret-key
   DATABASE_URL=postgresql://username:password@localhost:5432/smartcart_ai
   ```

3. **Run the app**
   ```bash
   npm run dev
   ```

4. **Open browser**: http://localhost:5000

## 🔧 Optional Setup

- **Google OAuth**: Add `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` to `.env`
- **Stripe Payments**: Add `STRIPE_SECRET_KEY` and `STRIPE_PUBLISHABLE_KEY` to `.env`
- **PostgreSQL**: Set `DATABASE_URL` for persistent storage (in-memory used by default)

## 📁 Project Structure

```
├── client/                 # React frontend
├── server/                 # Express backend
├── shared/                 # Shared schemas
└── ecommerce-app/          # Additional frontend app
```

The app runs both frontend and backend on port 5000 for seamless integration.
