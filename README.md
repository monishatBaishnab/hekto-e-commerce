# Hekto - End-to-End E-Commerce Ecosystem

Hekto is a feature-rich, full-stack e-commerce platform designed to provide a seamless shopping experience for customers, efficient management tools for vendors, and comprehensive oversight for administrators. Built with a modern, scalable architecture, Hekto integrates a robust Node.js/Express backend with a dynamic React/Redux frontend.

---

## 🔗 Project Links

- **Live Application:** [hekto-1a747.web.app](https://hekto-1a747.web.app/)
- **API Documentation:** [hekto-server.vercel.app](https://hekto-server.vercel.app/)

---

## 👥 User Roles & Features

### 🔐 Administrator

- **User Management:** Full control over user accounts, including the ability to suspend or delete accounts.
- **Vendor Moderation:** Review, approve, or blacklist vendor shops to ensure platform quality.
- **Category Management:** Dynamically create and organize product categories.
- **Platform Oversight:** Monitor high-level metrics, payment transitions, and overall system activity.

### 🏪 Vendor

- **Shop Management:** Create and customize professional shop profiles.
- **Product Lifecycle:** Add, edit, duplicate, or remove products within their specific inventory.
- **Order Fulfillment:** Monitor real-time inventory levels and track order history.
- **Customer Engagement:** Respond directly to customer reviews and ratings.

### 🛍️ Customer

- **Advanced Discovery:** Explore products with high-performance filtering, search, and mega-menu navigation.
- **Smart Cart:** Real-time quantity management with vendor-specific logic.
- **Seamless Checkout:** Secure payment processing integrated with Aamarpay and coupon support.
- **Personalized Experience:** View order history, track purchases, and follow favorite shops.

---

## 🛠️ Technology Stack

### Frontend (Client-Side)

- **Core Framework:** React.js (v18) with TypeScript for type-safety.
- **State Management:** Redux Toolkit & RTK Query for efficient data fetching and global state.
- **Styling & UI:** Tailwind CSS, Radix UI, and Lucide Icons for a modern, responsive interface.
- **Animations:** Framer Motion for smooth, professional transitions.
- **Form Handling:** React Hook Form & Zod for robust client-side validation.

### Backend (Server-Side)

- **Runtime:** Node.js with Express.js (TypeScript).
- **ORM:** Prisma for type-safe database interactions with PostgreSQL.
- **Authentication:** JWT-based session management with Bcrypt password hashing.
- **File Management:** Cloudinary integration via Multer for high-performance image hosting.
- **Communications:** Nodemailer for automated transactional emails and notifications.

---

## 📁 Detailed Project Structure

### Backend (`/backend`)

- **`src/server.ts`**: Entry point for initializing the server.
- **`src/app.ts`**: Main Express app setup (middlewares, root routes).
- **`src/app/config/index.ts`**: Centralized configuration management using `dotenv`.
- **`src/app/modules/`**: Contains business logic separated by domains (Auth, User, Product, Order, etc.).
  - Each module typically includes: `controller`, `service`, `interface`, `route`, and `validation`.
- **`src/app/middlewares/`**: Global middlewares like `globalErrorHandler`, `auth`, and `validateRequest`.
- **`src/app/routes/`**: Centralized routing hub connecting all individual module routes.
- **`prisma/`**: Database schema management and migration history.

### Frontend (`/frontend`)

- **`src/main.tsx`**: React application entry point.
- **`src/redux/`**: Managed state using Redux Toolkit and API services with RTK Query.
  - **`features/`**: Redux slices and logic for specific domains (Cart, Shop, Products, etc.).
- **`src/pages/`**: View components for the application.
  - **`dashboard/`**: Specialized pages for Admin and Vendor dashboards.
- **`src/components/`**: Atomic and reusable UI components (Buttons, Inputs, Modals).
- **`src/layouts/`**: Structural components for defining page shells.
- **`src/routes/`**: Route definitions using React Router with protection guards.
- **`src/assets/`**: Static assets like images and global stylesheets.

---

## � Environment Configuration

The project uses centralized configuration for environment variables. Follow the steps below to set up your local environment:

### Backend Envs (`backend/.env`)

Copy `backend/.env.example` to `backend/.env` and fill in:

- **`PORT`**: Server listening port (default: 3000).
- **`DATABASE_URL`**: Prisma connection string (PostgreSQL).
- **`BCRYPT_SALT`**: Complexity for password hashing.
- **`ADMIN_JWT_SECRET` / `USER_JWT_SECRET`**: Secrets for secure authentication.
- **`CLOUDINARY_*`**: Credentials for image hosting services.
- **`STORE_ID` / `SIGNATURE_KEY`**: Aamarpay payment gateway credentials.

### Frontend Envs (`frontend/.env`)

Create `frontend/.env` based on `frontend/.env.example` and add:

- **`VITE_API_BASE_URL`**: The URL of your running backend API.

---

## ⚙️ Getting Started

### 1. Clone & Install

```bash
git clone <repository-url>
cd hekto
# Install dependencies for both parts
cd backend && npm install
cd ../frontend && npm install
```

### 2. Database Setup

```bash
cd backend
# Ensure your .env is configured
npx prisma migrate dev
npx prisma generate
```

### 3. Run Development Servers

```bash
# Backend (from /backend)
npm run start:dev

# Frontend (from /frontend)
npm run dev
```

---

## ✨ Key Highlights

- **Mobile-First Design:** Optimized for a premium experience on every device.
- **Infinite Scrolling:** Smooth data loading for large product catalogs.
- **Secure Transactions:** Integrated Aamarpay for reliable e-commerce payments.
- **Scalable Architecture:** Paginated APIs and clean separation of concerns.

---

## 📜 License

This project is licensed under the MIT License.

---

_Created and maintained by Monishat Baishnab._
