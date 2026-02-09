# Hekto - End-to-End E-Commerce Ecosystem

Hekto is a comprehensive, full-stack e-commerce solution designed for modern digital commerce. It provides a seamless shopping experience for customers, efficient management tools for vendors, and administrative oversight. The platform is built on a scalable architecture, integrating a Node.js/Express backend with a React/Redux frontend.

---

## Project Links

- **Live Application:** [hekto-1a747.web.app](https://hekto-1a747.web.app/)
- **API Documentation:** [hekto-server.vercel.app](https://hekto-server.vercel.app/)

---

## User Roles and Features

### Administrator

- **Account Management:** Oversight of all user accounts with abilities to suspend or remove users.
- **Vendor Governance:** Review and moderation of vendor shops to maintain platform standards.
- **Category Control:** Dynamic management of product categories and site organization.
- **Platform Analytics:** Monitoring of system metrics, transaction status, and administrative activity.

### Vendor

- **Shop Profile:** Creation and customization of digital storefronts.
- **Product Management:** Full CRUD (Create, Read, Update, Delete) capabilities for products and inventory.
- **Order Tracking:** Real-time monitoring of sales, inventory levels, and order history.
- **Customer Relations:** Management of product reviews and direct feedback responses.

### Customer

- **Discovery Engine:** Advanced product search, multi-level filtering, and intuitive navigation.
- **Cart Logic:** Intelligent shopping cart system with vendor-specific handling.
- **Secure Checkout:** Integration with Aamarpay for secure payments and coupon-based discounts.
- **Personalized Access:** Order history tracking, profile management, and shop following features.

---

## Technical Specifications

### Frontend Architecture

| Component        | Technology                     |
| :--------------- | :----------------------------- |
| Framework        | React.js (v18) with TypeScript |
| State Management | Redux Toolkit & RTK Query      |
| Styling          | Tailwind CSS & Radix UI        |
| Typography/Icons | Lucide React                   |
| Animations       | Framer Motion                  |
| Validation       | React Hook Form & Zod          |

### Backend Architecture

| Component      | Technology              |
| :------------- | :---------------------- |
| Runtime        | Node.js                 |
| Framework      | Express.js (TypeScript) |
| Database/ORM   | Prisma with PostgreSQL  |
| Authentication | JWT & Bcrypt            |
| File Hosting   | Cloudinary              |
| Communication  | Nodemailer              |

---

## Directory Structure

### Backend (/backend)

- **src/server.ts**: Entry point for server initialization.
- **src/app.ts**: Express application configuration and middleware integration.
- **src/app/config/index.ts**: Centralized environment variable management.
- **src/app/modules/**: Domain-driven modules (Auth, User, Product, Order).
- **src/app/middlewares/**: Global handlers (Error Handling, Auth, Validation).
- **prisma/**: Database schema definitions and migrations.

### Frontend (/frontend)

- **src/main.tsx**: Application bootstrap.
- **src/redux/**: State management logic and RTK Query services.
- **src/pages/**: Application views including specialized dashboard components.
- **src/components/**: Atomic UI components and reusable modules.
- **src/routes/**: Navigation logic and route protection guards.

---

## Environment Configuration

### Backend Variable Requirements

| Variable                     | Description                          |
| :--------------------------- | :----------------------------------- |
| `PORT`                       | Server listener port                 |
| `DATABASE_URL`               | PostgreSQL connection string         |
| `ADMIN_JWT_SECRET`           | Secret key for administrative tokens |
| `USER_JWT_SECRET`            | Secret key for customer tokens       |
| `CLOUDINARY_URL`             | Image hosting credentials            |
| `STORE_ID` / `SIGNATURE_KEY` | Aamarpay payment gateway keys        |

### Frontend Variable Requirements

| Variable            | Description                              |
| :------------------ | :--------------------------------------- |
| `VITE_API_BASE_URL` | Destination URL for backend API services |

---

## Getting Started

### 1. Installation

```bash
git clone https://github.com/monishatBaishnab/hekto-e-commerce.git
cd hekto-e-commerce
# Install project-wide dependencies
cd backend && npm install
cd ../frontend && npm install
```

### 2. Database Initialization

```bash
cd backend
# Ensure .env is properly configured before running migrations
npx prisma migrate dev
npx prisma generate
```

### 3. Execution

```bash
# Start Backend Development Server
cd backend && npm run start:dev

# Start Frontend Development Server
cd ../frontend && npm run dev
```

---

## Key Performance Indicators

- **High Responsiveness:** Optimized for mobile, tablet, and desktop viewports.
- **Data Efficiency:** Paginated API endpoints and infinite scrolling for large datasets.
- **Security Standards:** Industry-standard JWT authentication and password encryption.

---

## License

This project is licensed under the MIT License.

---

_Created and maintained by Monishat Baishnab._
