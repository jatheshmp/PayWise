# PayWise — a GPay-style digital wallet (MERN stack)

A real, working peer-to-peer payments app: create an account, get an instant UPI-style ID,
add money to your wallet, send money to other users, and see a full transaction ledger.
Built with **MongoDB, Express, React, Node.js**.

## What it actually does

- **Auth**: email/password signup & login, JWT sessions, bcrypt-hashed passwords
- **Wallet**: every user gets a unique `name@paywise` UPI ID and a wallet balance
- **Send money**: search a recipient by UPI ID / phone / email / name, enter an amount,
  confirm with a separate 4-digit transaction PIN (bcrypt-hashed, distinct from your login password)
- **Add money**: simulated top-up endpoint (swap in a real gateway like Razorpay/Stripe for production)
- **Transaction history**: paginated ledger of every debit, credit, and top-up, with running
  balances stored on each transaction record
- **Race-condition-safe transfers**: balance deduction uses an atomic conditional MongoDB update
  (`findOneAndUpdate` with a `balance >= amount` guard) instead of a naive read-then-write,
  so two simultaneous payment requests can't overdraw a wallet

## Project structure

```
gpay-clone/
├── backend/                 Express API + MongoDB models
│   ├── config/db.js         MongoDB connection
│   ├── models/               User.js, Transaction.js
│   ├── middleware/auth.js   JWT verification
│   ├── routes/               auth.js, wallet.js, transactions.js
│   ├── server.js
│   └── .env.example
└── frontend/                 React (Vite) app
    ├── src/pages/            Login, Register, Dashboard, SendMoney, Transactions
    ├── src/components/       AppLayout, LedgerRow
    ├── src/context/          AuthContext
    ├── src/api/axios.js      Axios instance with JWT interceptor
    └── src/index.css         Design tokens ("ledger" theme)
```

## Running it locally

### 1. Prerequisites
- Node.js 18+
- A MongoDB instance — either install MongoDB locally, or create a free cluster at
  [MongoDB Atlas](https://www.mongodb.com/atlas) and grab its connection string

### 2. Backend

```bash
cd backend
npm install
cp .env.example .env
# edit .env: set MONGO_URI to your local or Atlas connection string,
# and set JWT_SECRET to any long random string
npm run dev
```

The API runs on `http://localhost:5000`. Check `http://localhost:5000/api/health` to confirm it's up.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs on `http://localhost:5173` and proxies `/api` requests to the backend automatically
(see `vite.config.js`). Open it in your browser, create an account, and you'll land with a
₹100 welcome bonus already in your wallet — create a second account (in another browser/incognito
window) to actually send money between two real users.

## API reference

| Method | Route                     | Auth | Description                          |
|--------|---------------------------|------|---------------------------------------|
| POST   | `/api/auth/register`      | No   | Create account, returns JWT           |
| POST   | `/api/auth/login`         | No   | Log in, returns JWT                   |
| GET    | `/api/auth/me`            | Yes  | Current user profile                  |
| GET    | `/api/wallet/me`          | Yes  | Current wallet balance                |
| GET    | `/api/wallet/search?query=`| Yes | Find a payee by name/UPI/phone/email  |
| POST   | `/api/wallet/topup`       | Yes  | Add money to your own wallet          |
| POST   | `/api/wallet/pay`         | Yes  | Send money (requires PIN)             |
| GET    | `/api/transactions`       | Yes  | Paginated transaction history         |

## Security notes / what to harden before real production use

- Add HTTPS, helmet, and stricter CORS origin locking
- Add refresh tokens / shorter-lived access tokens
- Replace the simulated `/wallet/topup` with a real payment gateway (Razorpay, Stripe, etc.)
- Add server-side transaction logging/audit trail and idempotency keys for payments
- Add email/phone OTP verification at signup
- Consider MongoDB replica-set multi-document transactions if you extend the money-movement
  logic beyond a single atomic conditional update (e.g. adding fees, multi-party splits)

## Design

The UI uses a "ledger" visual language on purpose — dotted leader lines, a monospaced type
(JetBrains Mono) for all money figures, and a deep plum-indigo brand color — to feel like a
running financial record rather than a generic dashboard template.
