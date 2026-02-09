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

## 📁 System Architecture

The project is organized as a monorepo for simplified development and deployment:

```text
hekto/
├── frontend/             # React/Vite client application
│   ├── src/              # Logic, Components, Redux slices
│   └── public/           # Static assets and icons
├── backend/              # Node.js/Express server
│   ├── src/              # API controllers, Routes, Services
│   └── prisma/           # Schema definitions and migrations
└── README.md             # Consolidated documentation
```

---

## 🚀 Setup & Installation

### Prerequisites

- Node.js (Latest LTS)
- npm or yarn
- PostgreSQL or a Prisma-compatible database
- Environment variables for Cloudinary, JWT, and Payment Gateways.

### Quick Start

1. **Clone and Enter Workspace:**

   ```bash
   git clone <repository-url>
   cd hekto
   ```

2. **Backend Configuration:**

   ```bash
   cd backend
   npm install
   # Configure .env with DATABASE_URL, JWT_SECRET, CLOUDINARY_URL
   npx prisma generate
   npm run start:dev
   ```

3. **Frontend Configuration:**
   ```bash
   cd ../frontend
   npm install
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
