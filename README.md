# ShopNex — Full-Stack E-Commerce System with Payment Gateway

**ShopNex** is a full-stack e-commerce platform built with the **MERN-style stack** — an Express + MongoDB REST API on the backend and a React (Vite) single-page app on the frontend — with an integrated **SSLCommerz payment gateway** for live transaction handling.

Built as an SDP400 software development project, it covers a complete commerce flow: browsing and filtering products, wishlist and cart management, OTP-based passwordless authentication, invoice generation with VAT, hosted checkout, and post-purchase reviews.

## Overview

The system is split into two independently runnable applications:

- **`src/`** — the Express REST API (controller → service → model layered architecture)
- **`client/`** — the React SPA that consumes it

Authentication is **OTP-based and passwordless**: a user enters an email, receives a one-time code via Nodemailer, and on verification receives a JWT that's stored as a cookie and attached to subsequent requests.

## Features

### Product browsing
- Browse by **brand**, **category**, **keyword search**, and **remark** (e.g. new / popular / top)
- Product detail pages with image galleries and star ratings
- Homepage sliders and "similar products" recommendations
- Multi-criteria filtering via `POST /ProductListByFilter`

### User accounts
- **Passwordless OTP login** — request a code by email, verify, receive a JWT
- Profile creation and updating (customer details + separate shipping details)
- Session logout

### Shopping
- **Wishlist** — save, remove, and list saved products
- **Cart** — add, update quantity, remove, and list cart items
- Cart totals computed server-side using discounted price when a discount is active

### Checkout & payment
- **Invoice generation** with automatic **5% VAT** calculation
- **SSLCommerz** hosted payment gateway integration
- Full callback handling: `PaymentSuccess`, `PaymentFail`, `PaymentCancel`, and `PaymentIPN` (Instant Payment Notification)
- Order history and per-invoice product listings

### Content & reviews
- Product reviews, submitted only by authenticated users
- Static legal/informational pages (privacy, refund, how-to-buy, about, contact, complaints) served from the database

## Architecture

The backend follows a clean **three-layer separation**:

```
Route  →  Controller  →  Service  →  Model
```

- **Routes** (`src/routes/api.js`) — declare every endpoint and attach `AuthVerification` middleware where a session is required
- **Controllers** — thin HTTP handlers that call services and shape the response
- **Services** — all business logic, including MongoDB aggregation pipelines
- **Models** — Mongoose schemas
- **Middleware** — `AuthVerification.js` validates the JWT and injects `user_id` and `email` into request headers
- **Utility** — `TokenHelper.js` (JWT sign/verify) and `EmailHelper.js` (Nodemailer OTP delivery)

### How checkout works

`CreateInvoiceService` runs a multi-step flow:

1. **Calculate totals** — aggregate the user's cart with a `$lookup` join against `products`, applying `discountPrice` where a discount is set
2. **Add VAT** — 5% on the subtotal, producing the payable amount
3. **Prepare details** — pull customer and shipping details from the user's profile
4. **Generate a transaction ID** and set `payment_status` / `delivery_status` to `pending`
5. **Create the invoice** and its associated `InvoiceProduct` line items
6. **Initialize the gateway session** by posting a `FormData` payload to SSLCommerz using credentials read from the `paymentsettings` collection, then return the redirect URL

Payment settings (store ID, password, currency, and the success/fail/cancel/IPN/init URLs) live in the **`paymentsettings` MongoDB collection** rather than in code — so gateway config is data, not a redeploy.

## Tech stack

**Backend:** Node.js · Express · MongoDB · Mongoose · JWT · Nodemailer · Axios · form-data
**Frontend:** React 18 · Vite · React Router v6 · Zustand (state) · Axios · Bootstrap 5 · Bootstrap Icons · React Hot Toast · SweetAlert2 · React Image Gallery · React Star Ratings · React Loading Skeleton · Lottie
**Payment:** SSLCommerz

## Project structure

```
ShopNex/
│
├── src/                          # Express backend
│   ├── routes/
│   │   └── api.js                # All API route definitions
│   ├── controllers/              # ProductController, UserController, CartListController,
│   │                             # WishListController, InvoiceController, FeaturesController
│   ├── services/                 # Business logic + aggregation pipelines
│   ├── models/                   # Mongoose schemas (Product, User, Cart, Wish, Invoice,
│   │                             # InvoiceProduct, Review, Profile, Brand, Category,
│   │                             # Legal, Features, ProductSlider, ProductDetail,
│   │                             # PamentSettingModel)
│   ├── middlewares/
│   │   └── AuthVerification.js   # JWT guard
│   └── utility/
│       ├── TokenHelper.js        # JWT encode/decode
│       └── EmailHelper.js        # Nodemailer OTP sender
│
├── client/                       # React frontend (Vite)
│   ├── src/
│   │   ├── pages/                # home, login, otp, profile, cart, order, invoice,
│   │   │                         # product-details, product-by-brand/category/keyword,
│   │   │                         # about, contact, privacy, refund, how-to-buy, complain
│   │   ├── components/
│   │   │   ├── layout/           # appNavBar, footer, layout, no-data
│   │   │   ├── product/          # products, product-list, details, slider, brands,
│   │   │   │                     # categories, reviews, ProductImages
│   │   │   ├── cart/ wish/ user/ invoice/ features/
│   │   ├── assets/               # css, images, logo
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
│
└── README.md
```

## API reference

| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| GET | `/ProductBrandList` | — | All brands |
| GET | `/ProductCategoryList` | — | All categories |
| GET | `/ProductSliderList` | — | Homepage slider items |
| GET | `/ProductListByBrand/:BrandID` | — | Products by brand |
| GET | `/ProductListByCategory/:CategoryID` | — | Products by category |
| GET | `/ProductListBySmilier/:CategoryID` | — | Similar products |
| GET | `/ProductListByKeyword/:Keyword` | — | Keyword search |
| GET | `/ProductListByRemark/:Remark` | — | Products by remark |
| GET | `/ProductDetails/:ProductID` | — | Full product detail |
| GET | `/ProductReviewList/:ProductID` | — | Reviews for a product |
| POST | `/ProductListByFilter` | — | Multi-criteria filtering |
| POST | `/CreateReview` | ✅ | Submit a review |
| GET | `/UserOTP/:email` | — | Send an OTP to an email |
| GET | `/VerifyLogin/:email/:otp` | — | Verify OTP, issue JWT |
| GET | `/UserLogout` | ✅ | End session |
| POST | `/CreateProfile` | ✅ | Create profile |
| POST | `/UpdateProfile` | ✅ | Update profile |
| GET | `/ReadProfile` | ✅ | Read profile |
| POST | `/SaveWishList` | ✅ | Add to wishlist |
| POST | `/RemoveWishList` | ✅ | Remove from wishlist |
| GET | `/WishList` | ✅ | List wishlist |
| POST | `/SaveCartList` | ✅ | Add to cart |
| POST | `/UpdateCartList/:cartID` | ✅ | Update cart quantity |
| POST | `/RemoveCartList` | ✅ | Remove from cart |
| GET | `/CartList` | ✅ | List cart |
| GET | `/CreateInvoice` | ✅ | Create invoice, init payment |
| GET | `/InvoiceList` | ✅ | Order history |
| GET | `/InvoiceProductList/:invoice_id` | ✅ | Line items for an invoice |
| POST | `/PaymentSuccess/:trxID` | — | Gateway success callback |
| POST | `/PaymentCancel/:trxID` | — | Gateway cancel callback |
| POST | `/PaymentFail/:trxID` | — | Gateway failure callback |
| POST | `/PaymentIPN/:trxID` | — | Gateway IPN callback |
| GET | `/FeaturesList` | — | Site feature blocks |
| GET | `/LegalDetails/:type` | — | Legal page content |

## Prerequisites

- **Node.js 18+** and npm
- **MongoDB** — local instance or MongoDB Atlas
- An **SSLCommerz sandbox account** — [register here](https://developer.sslcommerz.com/) for test store credentials
- A **Gmail account with an App Password** for OTP email delivery

## ⚠️ Setup required before running

This repository currently contains **only the `src/` and `client/` source folders** — the backend's root `package.json` and entry file were not committed. You'll need to add them before the API will start.

### 1. Create the backend `package.json`

In the project root:

```bash
npm init -y
npm install express mongoose jsonwebtoken nodemailer axios form-data cors cookie-parser dotenv express-rate-limit helmet mongo-sanitize
npm install --save-dev nodemon
```

Then add scripts to the generated `package.json`:

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  }
}
```

### 2. Create `app.js` and `index.js` in the root

```js
// app.js
const express = require('express');
const cors = require('cors');
const mongoose = require('mongoose');
const cookieParser = require('cookie-parser');
const router = require('./src/routes/api');

const app = express();

app.use(cors({ origin: true, credentials: true }));
app.use(express.json({ limit: '50mb' }));
app.use(express.urlencoded({ extended: true }));
app.use(cookieParser());

mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('MongoDB connected'))
  .catch(err => console.error('MongoDB error:', err));

app.use('/api', router);
app.use('*', (req, res) => res.status(404).json({ status: 'fail', message: 'Not found' }));

module.exports = app;
```

```js
// index.js
require('dotenv').config();
const app = require('./app');
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

### 3. Create a `.env` file in the root

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/shopnex
JWT_SECRET=replace_with_a_long_random_string
JWT_EXPIRATION_TIME=86400
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password
WEB_CACHE=false
```

Add `.env` and `node_modules/` to a `.gitignore` so they're never committed.

### 4. Seed the payment settings

The gateway won't initialize until the `paymentsettings` collection has a document. Insert your SSLCommerz sandbox credentials:

```js
db.paymentsettings.insertOne({
  store_id: "your_sandbox_store_id",
  store_passwd: "your_sandbox_store_password",
  currency: "BDT",
  success_url: "http://localhost:5000/api/PaymentSuccess",
  fail_url:    "http://localhost:5000/api/PaymentFail",
  cancel_url:  "http://localhost:5000/api/PaymentCancel",
  ipn_url:     "http://localhost:5000/api/PaymentIPN",
  init_url:    "https://sandbox.sslcommerz.com/gwprocess/v4/api.php",
  createdAt: new Date(),
  updatedAt: new Date()
});
```

## How to run

### Backend

```bash
# From the project root
npm install
npm run dev
```
The API starts on `http://localhost:5000`.

### Frontend

```bash
cd client
npm install
npm run dev
```
The React app starts on `http://localhost:5173`.

### Production build

```bash
cd client
npm run build      # outputs to client/dist
npm run preview    # preview the production build locally
```

## Testing the payment flow

SSLCommerz sandbox never charges real money. Use their test cards from the [sandbox documentation](https://developer.sslcommerz.com/doc/v4/) — for example VISA `4111111111111111` with any future expiry and any CVV. After paying, the gateway will POST back to your `success_url`.

> **Note:** the gateway callbacks (especially IPN) cannot reach `localhost` from SSLCommerz's servers. For end-to-end callback testing, expose your local server with a tunnel such as `ngrok http 5000` and point the callback URLs in `paymentsettings` at the public tunnel URL.

## 🔒 Security notes — please address these

A few issues worth fixing before this repository is shown to employers or deployed anywhere:

1. **A Gmail App Password is hardcoded and committed** in `src/utility/EmailHelper.js`. **Revoke that password immediately** at [Google Account → Security → App Passwords](https://myaccount.google.com/apppasswords), then refactor to read from environment variables:

   ```js
   const nodemailer = require('nodemailer');

   const EmailSend = async (EmailTo, EmailText, EmailSubject) => {
     const transport = nodemailer.createTransport({
       host: "smtp.gmail.com",
       port: 465,
       secure: true,
       auth: {
         user: process.env.EMAIL_USER,
         pass: process.env.EMAIL_PASS
       }
     });
     return await transport.sendMail({
       from: process.env.EMAIL_USER,
       to: EmailTo,
       subject: EmailSubject,
       text: EmailText
     });
   };

   module.exports = EmailSend;
   ```

   Because the secret is in git history, rotating the credential is the fix — deleting the line alone is not enough.

2. **`client/dist/` is committed.** Build artifacts should be regenerated, not versioned. Add `dist/` and `node_modules/` to `.gitignore`.

3. **OTP endpoints use `GET`.** `/UserOTP/:email` and `/VerifyLogin/:email/:otp` put the email and OTP in the URL, where they land in server logs and browser history. `POST` with a JSON body would be safer.

4. **No rate limiting on OTP requests** — an open `/UserOTP/:email` endpoint can be used to spam arbitrary inboxes. `express-rate-limit` on that route would help.

## Future improvements

- Admin dashboard for product, order, and inventory management
- Order tracking with delivery status transitions
- Refresh-token rotation instead of a single long-lived JWT
- Product image upload to cloud storage rather than static asset paths
- Unit and integration tests for the service layer
- Docker Compose setup so the API, client, and MongoDB start with one command
