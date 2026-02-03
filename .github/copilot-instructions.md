# Copilot Instructions for Obaatanpa Kente Hub

## Project Overview
This is a Firebase-hosted e-commerce platform for authentic Ghanaian Kente cloth. The main site is a static HTML/CSS/JS application in `public/`, serving product categories (male, female, unisex). Backend uses Firebase Firestore and Data Connect with PostgreSQL for structured data (users, sellers, products, orders, reviews).

## Architecture
- **Frontend**: Static site in `public/` (HTML pages like `index.html`, `male.html`) hosted on Firebase Hosting
- **Backend**: Firebase services - Firestore for flexible data, Data Connect for relational data with GraphQL schema in `public/dataconnect/schema/schema.gql`
- **Admin/Web App**: Separate Vite React app in `web-app/` (currently template, intended for seller/admin interface)
- **Data Flow**: Static pages link to category HTML files; Data Connect handles e-commerce operations via GraphQL mutations/queries

## Key Components
- `public/index.html`: Landing page with hero, product categories grid, about section
- `public/dataconnect/schema/schema.gql`: Core entities - User, SellerProfile, Product, Order, OrderItem, Review
- `public/dataconnect/example/queries.gql`: Example GraphQL operations (CreateUser, ListProducts, AddReview, GetSellerProfile)
- `web-app/`: React app structure (App.jsx, main.jsx) - extend for admin features

## Developer Workflows
- **Local Development**: Run `firebase emulators:start` from project root to start Firestore, Hosting, and UI emulators
- **Web App Development**: `cd web-app && npm run dev` for React app (Vite dev server)
- **Data Seeding**: Use mutations in `public/dataconnect/seed_data.gql` to populate demo data
- **Deployment**: `firebase deploy` for production (hosting + functions if added)

## Patterns & Conventions
- **Authentication**: Use `@auth(level: USER)` for user-specific operations, `@auth(level: PUBLIC)` for public reads
- **Data Connect**: Define tables with `@table`, use `_insert`, `_insertMany` for mutations, `where` clauses for queries
- **IDs**: Use UUID expressions like `id_expr: "uuidV4()"` for new records
- **Timestamps**: `createdAt_expr: "request.time"` for automatic timestamps
- **File Structure**: Keep static assets in `public/`, React components in `web-app/src/`
- **Styling**: Inline CSS in HTML files (e.g., `public/index.html` uses grid layouts, responsive design)

## Common Tasks
- Adding products: Extend category pages (`male.html`) with product grids fetching from Data Connect
- User management: Implement auth flows using Firebase Auth, link to User table
- Orders: Use Order/OrderItem tables for cart/checkout functionality
- Reviews: Add Review mutations to product detail pages

## Dependencies
- Firebase CLI required for emulators (`npm install -g firebase-tools`)
- Web app: Standard Vite React setup (React 19, Vite 7)
- No custom build scripts - use Firebase for deployment</content>
<parameter name="filePath">c:\Users\User\.vscode\jenny\.github\copilot-instructions.md