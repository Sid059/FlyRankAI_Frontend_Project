# FlyRank AI Capstone Project

## Overview
Capstone project for the FlyRank AI Frontend Engineering Internship.

## Project Description
**A full-featured e-commerce frontend built as the capstone project for the FlyRank AI Frontend Engineering Internship.**

This application demonstrates modern React development practices including:

- Feature-based architecture with domain-driven design
- Client-side state management with Redux Toolkit
- Server-state management with TanStack Query
- Type-safe development with TypeScript
- Performance optimization with lazy loading, suspense, and memoization
- Component-driven UI with Tailwind CSS

## Project Status

| Phase | Status |
|-------|--------|
| Backend API | ✅ Complete |
| Frontend Architecture | 🚧 In Progress |
| Authentication | 🚧 In Progress |
| Core Features | 🚧 In Progress |
| Polish & Deployment | ⏳ Planned |

---

## Tech Stack
### Frontend Framework & Tooling

| Tool | Version | Purpose |
|------|---------|---------|
| React | 19 | UI Library |
| TypeScript | 5.x | Type Safety |
| Vite | 5.x | Build Tool |
| Tailwind CSS | 4.x | Styling |
| React Router | 7.x | Routing & Navigation |
| TanStack Query | 5.x | Server State Management |
| Redux Toolkit | 2.x | Client State Management |
| React Hook Form | 7.x | Form Handling |
| Axios | 1.x | HTTP Client |

### Development Tools

| Tool | Purpose |
|------|---------|
| ESLint | Code Quality |
| GitHub Copilot | AI-assisted development |
| Claude | AI-assisted development |

## Getting Started

### Prerequisites
- Node.js (LTS)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/Sid059/FlyRankAI_Frontend_Project
cd FrontendCapstoneProject

# Install dependencies
npm install

# Start development server
npm run dev
```

### Available Scripts
| Command | Description |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run build` | Build the app for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run linting checks |

## Features
### Authentication
- User registration with validation
- Login with JWT authentication
- Protected routes for authenticated users
- Persistent session with redux-persist

### Product Management
- Browse all products with pagination
- Filter by category, price range, and search
- View individual product details
- Responsive product grid and cards

### Shopping Cart
- Add/remove items from cart
- Update quantities in real-time
- Optimistic UI updates for snappy feel
- Persistent cart across sessions
- Cart total calculation with tax and shipping

### Wishlist
- Save favorite products
- Remove products from wishlist
- Quick access from navigation

### Orders
- Place orders from cart
- View order history
- Order status tracking

### User Experience
- Lazy loading for pages
- Suspense fallbacks for loading states
- Error boundaries for graceful failure
- Empty states for empty lists
- Debounced search input
- Mobile-first responsive design

### Developer Experience
- Feature-based architecture
- Reusable component library
- Type-safe API clients
- Centralized error handling
- Environment-based configuration

## Demo
_Coming soon._

## Project Structure
```
src/
├── app/                      # App-wide setup (not domain-specific)
│   ├── store.ts              # Redux store configuration
│   ├── hooks.ts              # useAppDispatch, useAppSelector
│   └── queryClient.ts        # TanStack Query client configuration
│
├── shared/                   # Truly reusable across the entire app
│   ├── components/           # Button, Input, Card, Modal, Loader
│   ├── hooks/                # useDebounce, useLocalStorage, useMediaQuery
│   ├── utils/                # formatCurrency, formatDate, cn (if you add clsx later)
│   ├── types/                # Global TypeScript interfaces (e.g., ApiResponse, Pagination)
│   └── api/
│       └── axiosConfig.ts    # Base API client with interceptors
│
├── features/                 # Domain-based features (the core business logic)
│   ├── auth/
│   │   ├── authSlice.ts
│   │   ├── authApi.ts
│   │   ├── auth.types.ts
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   └── RegisterForm.tsx
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   └── Register.tsx
│   │   └── index.ts
│   │
│   ├── products/
│   │   ├── productsApi.ts
│   │   ├── products.types.ts
│   │   ├── hooks/
│   │   │   └── useProducts.ts
│   │   ├── components/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductList.tsx
│   │   │   └── ProductFilters.tsx
│   │   ├── pages/
│   │   │   ├── Products.tsx
│   │   │   └── ProductDetail.tsx
│   │   └── index.ts
│   │
│   ├── cart/
│   │   ├── cartSlice.ts
│   │   ├── cartApi.ts
│   │   ├── cart.types.ts
│   │   ├── hooks/
│   │   │   └── useCart.ts
│   │   ├── components/
│   │   │   ├── CartItem.tsx
│   │   │   └── CartSummary.tsx
│   │   ├── pages/
│   │   │   └── Cart.tsx
│   │   └── index.ts
│   │
│   ├── wishlist/
│   │   └── ...same pattern
│   │
│   └── orders/
│       └── ...same pattern
│
├── routes/
│   └── index.tsx              # All routes + lazy loading
│
├── layouts/
│   └── RootLayout.tsx         # Navbar + Outlet (if using layout routes)
│
├── App.tsx
├── main.tsx
└── index.css
```

### Backend Integration
This frontend connects to a Node.js + Express backend with the following API base URL:
```
http://localhost:5000/api
```
**Backend Features:**
- JWT authentication
- Product CRUD operations
- Cart management
- Order processing
- Wishlist management

See the Backend Readme for API details.

### Performance Optimizations
| Technique | Implementation |
| --- | --- |
| Lazy Loading | Routes and heavy components loaded on-demand |
| Code Splitting | Vite's built-in code splitting |
| Caching | TanStack Query with stale-while-revalidate |
| Memoization | React.memo, useCallback, useMemo |
| Debouncing | Custom useDebounce hook for search |
| Error Boundaries | Graceful failure handling |

## Deployment
### Build for Production
npm run build

### Preview Production Build
npm run preview

### Deploy to Vercel
npm install -g vercel
vercel

### Contributing
This is a capstone project for the FlyRank AI internship. While not open for external contributions, feedback and suggestions are welcome via issues.

### License
MIT

### Acknowledgments
- FlyRank AI for the internship opportunity
- AI-assisted development with GitHub Copilot and Claude