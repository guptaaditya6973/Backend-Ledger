# Backend-Ledger

Backend-Ledger is a REST API for managing users, accounts, balances, and money transfers. It uses Node.js, Express, MongoDB/Mongoose, JWT authentication, and Gmail OAuth2 for email notifications.

## Features

- User registration, login, and logout
- JWT authentication through cookies or the `Authorization` header
- Account creation and balance lookup
- Ledger-based account balances
- Idempotent money transfers
- MongoDB transactions for debit and credit entries
- Registration and transaction email notifications

## Tech Stack

- Node.js
- Express 5
- MongoDB and Mongoose
- JSON Web Tokens
- bcrypt
- Nodemailer with Gmail OAuth2

## Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB database
- A Gmail OAuth2 configuration for email notifications

## Installation

```bash
git clone <repository-url>
cd Backend-Ledger
npm install
```

Create a `.env` file in the project root:

```env
MONGO_URI=mongodb://127.0.0.1:27017/backend-ledger
JWT_SECRET=replace-with-a-long-random-secret

EMAIL_USER=your-email@gmail.com
CLIENT_ID=your-gmail-oauth-client-id
CLIENT_SECRET=your-gmail-oauth-client-secret
REFRESH_TOKEN=your-gmail-oauth-refresh-token
```

`MONGO_URI` and `JWT_SECRET` are required for the API to start securely. The email variables are used when sending registration and transaction emails.

## Running the Server

Development mode with Nodemon:

```bash
npm run dev
```

Production-style local start:

```bash
npm start
```

The server runs at `http://localhost:3000`.

## Authentication

After registering or logging in, use the returned JWT in one of these forms:

```http
Authorization: Bearer <token>
```

or allow the API to read the `token` cookie set during login or registration.

## API Endpoints

### Health

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Check that the service is running |

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Authenticate a user |
| `POST` | `/api/auth/logout` | Blacklist the current JWT |

Example registration request:

```json
{
  "name": "Aditya Gupta",
  "email": "aditya@example.com",
  "password": "secure-password"
}
```

### Accounts

All account routes require authentication.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/accounts` | Create an account |
| `GET` | `/api/accounts` | List the authenticated user's accounts |
| `GET` | `/api/accounts/balance/:accountId` | Get an account balance |

### Transactions

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `POST` | `/api/transactions` | Transfer funds between accounts | Regular user |
| `POST` | `/api/transactions/system/initial-funds` | Add initial funds to an account | System user |

Example transfer request:

```json
{
  "fromAccount": "<source-account-id>",
  "toAccount": "<destination-account-id>",
  "amount": 500,
  "idempotencyKey": "unique-transfer-key-001"
}
```

## Transaction Model

Each transfer creates one `DEBIT` ledger entry for the source account and one `CREDIT` ledger entry for the destination account. Account balances are derived from those immutable ledger entries.

The `idempotencyKey` field prevents the same transfer from being processed more than once.

## Project Structure

```text
src/
  config/       MongoDB connection
  controllers/  Request handlers
  middleware/   JWT authentication
  models/       Mongoose models
  routes/       Express route definitions
  services/     Email notifications
server.js       Application entry point
```

## Notes

- The server currently listens on port `3000`.
- MongoDB replica-set transactions are required for the transfer flow.
- The test script is not configured yet.