# Furniture Store Ecosystem

A full-stack furniture e-commerce platform with a customer storefront, an administration dashboard, and a Node.js API. This repository contains three applications that work together:

- [`furniture-app`](./furniture-app): Customer storefront built with Next.js.
- [`adminpanel`](./adminpanel): Catalog and order management dashboard built with React and Vite.
- [`server`](./server): REST API built with Express and MongoDB.

## Features

### Customer Storefront

- Browse products and categories
- Search and filter the catalog
- Shopping cart and wishlist
- Customer authentication
- Checkout and order management
- Responsive interface with animations

### Administration Dashboard

- Product, category, subcategory, and attribute management
- Customer and order management
- Home page content management
- Testimonials and FAQ management
- Admin profile and company profile management

### Backend API

- Customer and administrator route groups
- MongoDB persistence with Mongoose
- JWT authentication
- Image uploads
- Shopping cart and order APIs
- Razorpay integration support

## Project Structure

```text
myfinalproject/
├── furniture-app/   # Next.js customer storefront
├── adminpanel/      # React + Vite administration dashboard
└── server/          # Express API and MongoDB models
```

## Architecture

```text
Customer Storefront (Next.js) ─┐
                                ├──> Express API ──> MongoDB
Admin Dashboard (React/Vite) ──┘          │
                                          └──> Uploaded files (/uploads)
```

## Technology Stack

| Application | Technologies |
| --- | --- |
| Storefront | Next.js 16, React 19, Redux Toolkit, Axios, Tailwind CSS, Framer Motion, Swiper |
| Admin panel | React 19, Vite 8, React Router 7, Axios, Tailwind CSS 4, React Toastify |
| Backend | Node.js, Express 5, MongoDB, Mongoose, JWT, bcrypt, Nodemailer, Multer, Razorpay |

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB running locally or a MongoDB Atlas connection string
- (Optional) Razorpay credentials for payment integration

## Installation

Clone the repository:

```bash
git clone https://github.com/altumiya/myfinalproject.git
cd myfinalproject
```

Open three terminals and run the API, admin panel, and storefront separately.

### 1. Start the API server

```bash
cd server
npm install
```

Create `server/.env`:

```dotenv
PORT=8000
DBNAME=furniture_store
ADMINEMAIL=admin@example.com
ADMINPASSWORD=replace-with-a-strong-password
JWT_SECRET=replace-with-a-long-random-secret
MONGODB_URI=mongodb://127.0.0.1:27017/
```

> The repository's database connection configuration may use `DBNAME` or `MONGODB_URI` depending on the implementation. Verify `server/App/config/dbConnection.js` before starting the API.

Start the server:

```bash
npm start
```

The API runs at `http://localhost:8000`.

### 2. Start the admin panel

```bash
cd adminpanel
npm install
```

Create `adminpanel/.env`:

```dotenv
VITE_APIBASEURL=http://localhost:8000/api/admin/
```

Start the development server:

```bash
npm run dev
```

The admin panel runs at `http://localhost:5173` by default.

### 3. Start the customer storefront

```bash
cd furniture-app
npm install
npm run dev
```

The storefront runs at `http://localhost:3000` by default.

## API Routes

The API uses the following route prefixes:

| Prefix | Purpose |
| --- | --- |
| `/api/web` | Customer-facing features |
| `/api/web/auth` | Customer authentication |
| `/api/web/home` | Storefront home content |
| `/api/web/product` | Product and category data |
| `/api/web/cart` | Shopping cart |
| `/api/web/order` | Checkout and orders |
| `/api/admin` | Administration features |
| `/uploads/...` | Uploaded static images |

## Environment Variables

| Variable | Application | Description |
| --- | --- | --- |
| `PORT` | Server | API port; defaults in the code should not replace the configured value |
| `DBNAME` | Server | MongoDB database name |
| `MONGODB_URI` | Server | MongoDB connection URI, if supported by the database configuration |
| `ADMINEMAIL` | Server | Initial administrator email |
| `ADMINPASSWORD` | Server | Initial administrator password |
| `JWT_SECRET` | Server | Secret used to sign and verify authentication tokens |
| `VITE_APIBASEURL` | Admin panel | Base URL for API requests |

Do not commit `.env` files or real credentials. Use different credentials for local development and production.

## Scripts

### Server

```bash
npm start       # Start the server with nodemon
npm test        # Run test script (currently no tests are configured)
```

### Admin panel

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

### Storefront

```bash
npm run dev
npm run build
npm run start
npm run lint
```

## Production Notes

- Update API URLs in the frontend environment files for the deployed backend.
- Configure CORS to allow the deployed storefront and admin domains.
- Use a hosted MongoDB database and restrict network access appropriately.
- Serve uploaded files through a persistent storage location or object storage; local files may be lost on ephemeral hosting platforms.
- Generate strong, unique secrets and administrator credentials.
- Add an appropriate open-source license if the repository is intended for public distribution.

## License

No license file is currently included. Consult the repository owner before reusing or distributing this project.
