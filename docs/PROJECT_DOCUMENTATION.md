# RoopDarshan Project Documentation

This guide describes the checked-in application code in `Backend/` and `Frontend/`. It documents current behavior, including gaps that should not be mistaken for implemented features. Environment-file values are intentionally not included.

## 1. Product overview

RoopDarshan is a bilingual English/Marathi costume, clothing, and rental-hub catalog. Customers can browse categories and products, search the catalog, inspect product images, and keep a local browser cart. Administrators can manage categories/products, visibility, category order, and uploaded media.

There is **no order, checkout, payment, inventory, or customer-account API** in the current backend. The cart is a browser-local list, not a persisted order.

## 2. Architecture and request flow

```text
Browser (React/Vite)
  ├─ React Router pages and components
  ├─ Axios -> VITE_API_URL
  ├─ localStorage -> admin token, category cache, cart
  └─ Cloudinary URLs -> images/video assets
             |
             v
Express API (Backend/app.js)
  ├─ Admin authentication middleware -> JWT + Redis blacklist
  ├─ Controllers -> Joi validation -> service layer
  ├─ Mongoose -> MongoDB
  └─ Multer + Sharp -> Cloudinary uploads
```

The API mounts routers at `/admin`, `/category`, and `/product`; `/awake` is a simple reachability endpoint. MongoDB connection is initiated during app startup. CORS is configured for localhost and the production RoopDarshan domains.

### Main runtime dependencies

| Area | Packages / service | Current use |
|---|---|---|
| Frontend framework/build | `react`, `react-dom`, `vite`, `@vitejs/plugin-react` | SPA UI and development/build tooling |
| Routing/forms | `react-router-dom`, `react-hook-form` | Client routes and product form state |
| HTTP/UI | `axios`, `react-hot-toast`, `lucide-react`, `react-icons`, `remixicon` | API calls, notifications, icons |
| Styling | `tailwindcss`, `postcss`, `autoprefixer` | Utility-first styling |
| Animation/maps | `gsap`, `@gsap/react`, `leaflet`, `react-leaflet` | Scroll/hover effects and store map |
| UI controls | `@mui/material`, `@emotion/react`, `@emotion/styled` | Category/tag autocompletes and related UI |
| API | `express`, `cors`, `cookie-parser`, `dotenv` | HTTP API, cross-origin policy, cookies, configuration |
| Data and validation | `mongoose`, `mongodb`, `joi` | MongoDB models and request validation |
| Authentication | `jsonwebtoken`, `bcrypt` | Three-hour JWTs and password hashes |
| Cache/blacklist | `ioredis` + Redis | Logout token blacklist only |
| Uploads/media | `multer`, `sharp`, `cloudinary`, `multer-storage-cloudinary` | Multipart parsing, image conversion, media hosting |

`multer-storage-cloudinary`, `bcryptjs`, `fs`, and `path` appear in the backend dependencies, but the inspected application uses direct Cloudinary uploads, `bcrypt`, and Node's built-in `fs`/`path`; some declared packages may be removable after dependency-usage verification.

## 3. Local development and configuration

### Prerequisites

- Node.js 22.x for the backend (declared in `Backend/package.json`); use a compatible current Node version for Vite.
- npm.
- MongoDB connection string.
- Redis instance (host, port, and password).
- Cloudinary account credentials.

### Run the applications

From the repository root, use separate terminals:

```powershell
cd Backend
npm install
npm start
```

```powershell
cd Frontend
npm install
npm run dev
```

The backend listens on `PORT`, defaulting to `5000`. Vite normally serves the frontend on `http://localhost:5173`. Set `VITE_API_URL` to the backend base URL (for example, `http://localhost:5000`). The frontend sends paths such as `/product/search/fuzzy`, so the value should not already include one of the resource prefixes.

### Environment configuration

Create local, untracked environment files. The repository ignores both `.env` files.

| Variable | Used by | Purpose |
|---|---|---|
| `PORT` | Backend | API listen port; defaults to `5000` |
| `MONGO_URI` | Backend | MongoDB connection URI |
| `JWT_SECRET` | Backend | Signs and verifies admin JWTs; must be a strong private secret |
| `REDIS_HOST` | Backend | Redis host for logout blacklist |
| `REDIS_PORT` | Backend | Redis port |
| `REDIS_PASSWORD` | Backend | Redis authentication, if required by the deployment |
| `NODE_ENV` | Backend | Controls the `secure` flag on the auth cookie |
| `CLOUDINARY_CLOUD_NAME` | Backend | Cloudinary account name |
| `CLOUDINARY_API_KEY` | Backend | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Backend | Cloudinary API secret |
| `FRONTEND_LINK` | Backend env file | Present in the configured environment; no use was found in the inspected source |
| `VITE_API_URL` | Frontend | API base URL; Vite exposes `VITE_` variables to browser code |

Never put secrets in `Frontend/.env`: values prefixed `VITE_` are bundled into client-side code. Do not copy real values into documentation, issue reports, or source control.

### Available scripts and checks

- Backend: `npm start` starts `node app.js`. Its `npm test` script intentionally exits with “no test specified”; there is no backend test suite configured.
- Frontend: `npm run dev`, `npm run build`, `npm run preview`, and `npm run lint`.
- No CI workflow or automated test command was found in the repository files inspected for this guide. Run the frontend build/linter before release; add API tests as a separate improvement.

## 4. Data models and persistence

MongoDB stores three Mongoose collections:

### Admin

`username`, unique `email`, unique numeric `phone`, hashed `password`, and Mongoose timestamps. Joi validates signup fields; password minimum is six characters. Password hashes use bcrypt with cost factor 10.

### Category

`eng_name`, `mar_name`, `eng_description`, `mar_description`, `visible` (default `true`), `order` (default `0`), `products` (array of Product ObjectIds), and `image` (`url`, Cloudinary `public_id`), plus timestamps.

Categories maintain a stored product-reference array in addition to the product's `category` reference. Create/delete operations update both sides separately, so a failed multi-step operation can leave these references inconsistent. Category fetches populate the product references and sort by `order`.

### Product

`eng_name`, `mar_name`, `img` (array of `{url, public_id}`), optional English/Marathi descriptions, required `category` ObjectId, `tag` string array, `visible` (default `true`), optional numeric `price`, and timestamps.

Joi requires at least one product image for creation. The product validator expects image `type` metadata too; the upload middleware supplies that metadata. Although the schema has `price`, the create service does not persist it from request data and the current add-product UI has no price field.

### Media storage

MongoDB stores media URLs and Cloudinary public IDs, not binary content. Category images and product images are uploaded to Cloudinary folder `ecommerce`. Images are resized to width 800 and converted to WebP at quality 80 before upload. The upload middleware also accepts video/audio MIME types and sends them as Cloudinary `resource_type: "video"`; product validation is currently shaped for image records, not general audio/video.

## 5. Storage and caching

### Server-side

- **MongoDB** is the durable source of truth for admins, categories, and products.
- **Redis** is not a general response/data cache. Logout stores the raw token as a key with value `logout` and a five-hour TTL; admin middleware checks Redis before accepting a JWT. JWT lifetime is three hours.
- **Cloudinary** stores media assets; records retain the corresponding URLs and public IDs.
- `Backend/app.js` clears files in a relative `uploads/` directory at startup. This temporary-disk cleanup is best-effort; uploads should not depend on local files being durable.

### Browser-side

- `Frontend/src/utils/localStorage.js` stores `{data, expiresAt}` JSON entries and removes invalid JSON or expired entries when read.
- `categories` is the primary catalog cache. The category/product browsing flow commonly gives it a two-day TTL. The product-list page also stores `categories_meta` with a `lastUpdated` timestamp, checks `/category/lastUpdated`, and invalidates on expiry or timestamp mismatch.
- The category detail page accepts a cached category immediately and does not revalidate it against the server on a cache hit.
- Product detail can locate a product in cached categories; related-product fallback fetches all categories and writes them with a six-hour TTL. The same key therefore has different TTL policies depending on which page wrote it.
- Admin category reordering removes the `categories` cache key after success.
- `Admin-Token` stores an admin JWT in `localStorage`; `cartproducts` stores the complete product objects in `localStorage` with no expiry.

### Cache limitations to be aware of

`/category/lastUpdated` derives its value from the most recently updated **category** document. Editing a product does not necessarily update its category timestamp, so a client may keep stale product content while believing the cache is fresh. Other flows do not perform a consistent version check. Category visibility/product visibility changes can also remain stale in an already-cached category list. Prefer a single shared cache policy, explicit invalidation/versioning, and a server response designed for cache validation (for example, an ETag/version).

## 6. Search and catalog behavior

### Standard product search

`GET /product/search/products` accepts:

- `q`: case-insensitive regular-expression search over English name, Marathi name, and tags (the query is escaped before it becomes a regex).
- `category`: category ObjectId filter.
- `tags`: one or more tag values.
- `page` (default `1`) and `limit` (default `12`).
- `minPrice`, `maxPrice`, and `sortBy` are parsed by the controller but **currently ignored by the service**.

Results are sorted newest-first, populated with category, and returned with pagination metadata.

### Fuzzy search

`GET /product/search/fuzzy?q=...&limit=...` requires at least two characters. The service first attempts MongoDB `$text` search against English and Marathi names, then scores up to 100 newest products using substring/word checks and a simple character-position similarity function. It combines results, limits them, and populates categories.

The text index is defined by a helper in `Backend/service/product.service.js`, but that helper is not called by app startup or an exposed migration script. Until an index is created manually, `$text` can fail and the function silently falls back to simple regex search. The fallback itself catches failures and returns an empty list. Search endpoints currently do not filter `visible: false`, so hidden products may be included in public search results.

### Storefront filtering and paging

The products page lists **categories**, searches their English/Marathi names in the browser, hides invisible categories client-side, and uses “Show More” paging locally. The `Filter` component currently collects gender/category checkboxes but the products page only logs filter changes; there is no functional price filter. Category detail filters invisible products in the UI and loads additional cards in local batches.

## 7. HTTP API reference

All paths below are relative to the API base URL. “Admin” means `adminAuth` middleware requires a JWT supplied in the `authToken` cookie or an `Authorization: Bearer <token>` header. Request/response JSON is abbreviated; multipart routes use `multipart/form-data`.

### Admin

| Method and path | Access | Purpose |
|---|---|---|
| `POST /admin/signup` | Public in current routing | Validate, hash password, create admin, issue token/cookie |
| `POST /admin/login` | Public | Verify email/password and issue token/cookie |
| `GET /admin/` | Admin | Return current authenticated admin |
| `GET /admin/logout` | Currently not behind `adminAuth`; token must be supplied for blacklist | Add token to Redis blacklist, clear cookie |

### Categories

| Method and path | Access | Purpose |
|---|---|---|
| `POST /category/create` | Admin | Create category; multipart field `image` required |
| `POST /category/visibility/:id` | Admin | Toggle category visibility |
| `POST /category/reorder/bulk` | Admin | Set `order` from `{ "orderedIds": [...] }` |
| `GET /category/lastUpdated` | Public | Return newest category `updatedAt`, or epoch when empty |
| `GET /category/all` | Public | Return all categories, populated products, sorted by order |
| `PUT /category/:id` | Admin | Update category; optional multipart image |
| `DELETE /category/:id` | Admin + current admin password in JSON body | Delete category, its products, and associated Cloudinary media |
| `GET /category/:id` | Public | Return category populated with products |
| `GET /category/:id/products` | Public | Return the category's populated products |

### Products

| Method and path | Access | Purpose |
|---|---|---|
| `POST /product/` | Admin | Create product; multipart field `images`, up to five files |
| `GET /product/all` | Public | Return all products, populated with category |
| `PUT /product/:id` | Admin | Update product and reconcile existing/new images |
| `DELETE /product/bulk` | Admin | Delete products listed in `{ "ids": [...] }` |
| `DELETE /product/:id` | Admin | Delete product and its Cloudinary images, remove category reference |
| `GET /product/:id` | Public | Return one product |
| `GET /product/data/:id` | Admin | Return product populated with category (response currently uses HTTP 404 even on success) |
| `PATCH /product/:id/visibility` | Admin | Toggle product visibility |
| `GET /product/search/products` | Public | Standard filtered/paginated search |
| `GET /product/search/fuzzy` | Public | Text-first fuzzy search |

### Miscellaneous

| Method and path | Purpose |
|---|---|
| `GET /awake` | Returns `awaked`; used as a basic frontend API ping |

## 8. Frontend routes and feature map

The router lazy-loads most pages. A route wrapped with `AdminAuth` is intended to require admin login.

| Route | Page / feature |
|---|---|
| `/` | Home/landing page with hero, banners, category highlights, footer |
| `/products` | Category catalog, local category search and “Show More” |
| `/category/:id` | Category detail and visible product cards |
| `/product/:id` | Product detail, image zoom, related products, local cart action |
| `/search` | Debounced fuzzy product search |
| `/cart` | Browser-local cart list/removal/clear |
| `/about`, `/contact`, `/gallary` | About/map/video gallery; Contact is currently a placeholder |
| `/admin/login`, `/admin/logout` | Admin login/logout |
| `/admin/dashboard`, `/admin/hidden` | Protected category dashboard and hidden-products screen |
| `/product/add`, `/product/edit/:id`, `/product/visible/:id`, `/product/delete/:id` | Protected product management |
| `/category/add`, `/category/edit/:id`, `/category/visible/:id`, `/category/delete/:id` | Protected category management |
| `/admin-category/:id` | Protected category product management |

Global contexts provide English/Marathi selection and in-memory admin state. Styling is primarily Tailwind CSS, with local fonts in `Frontend/public/fonts/`; GSAP handles visual animation and Leaflet renders the map.

## 9. File-by-file source map

This is a guide to the application source files (not generated dependency files or media/font assets).

### Backend

| File | Responsibility |
|---|---|
| `Backend/app.js` | Loads config, middleware, routes, DB connection, `/awake`, temp-upload cleanup, and HTTP listener |
| `Backend/config/db.js` | Mongoose connection and connection-failure exit |
| `Backend/config/cloudinary.js` | Cloudinary configuration, asset deletion, and usage reporting helper |
| `Backend/config/upload.js` | Multer temp storage; Sharp WebP conversion; image/video upload to Cloudinary |
| `Backend/controller/admin.controller.js` | Signup/login/logout/current-admin request handling |
| `Backend/controller/category.controller.js` | Category CRUD, visibility, product cascade delete, reorder |
| `Backend/controller/product.controller.js` | Product CRUD, image cleanup, visibility, bulk deletion, search |
| `Backend/middleware/adminAuth.js` | JWT extraction/verification, Redis blacklist lookup, admin loading |
| `Backend/models/admin.js` | Admin Mongoose schema and Joi signup validator |
| `Backend/models/category.js` | Category schema and Joi validator |
| `Backend/models/product.js` | Product schema and Joi validator |
| `Backend/router/admin.routes.js` | Admin endpoints and auth middleware placement |
| `Backend/router/category.routes.js` | Category endpoint mapping and upload middleware placement |
| `Backend/router/product.routes.js` | Product endpoint mapping and upload middleware placement |
| `Backend/service/admin.service.js` | Admin database operations |
| `Backend/service/category.service.js` | Category operations, product references, visibility, ordering |
| `Backend/service/product.service.js` | Product operations, standard/fuzzy search, text-index helper |
| `Backend/service/redis.service.js` | Shared ioredis client |
| `Backend/utils/hash-password.js` | bcrypt hash and compare helpers |
| `Backend/utils/jwt.js` | JWT issue and verification helpers |
| `Backend/scripts/initCategoryOrder.js` | One-off script assigning category order by creation time |

### Frontend entry, routing, shared state and configuration

| File | Responsibility |
|---|---|
| `Frontend/src/main.jsx` | React root and context-provider composition |
| `Frontend/src/App.jsx` | App shell, toast provider, router |
| `Frontend/src/router/Router.jsx` | Public/admin route declarations and lazy imports |
| `Frontend/src/config/axios.js` | Axios instance using `VITE_API_URL` |
| `Frontend/src/auth/AdminAuth.jsx` | Client-side admin route gate and server token check |
| `Frontend/src/context/AdminContext.jsx` | In-memory admin identity state |
| `Frontend/src/context/LanguageContext.jsx` | In-memory English/Marathi language state |
| `Frontend/src/utils/localStorage.js` | Expiring JSON localStorage read/write helpers |
| `Frontend/src/index.css` | Tailwind directives, font-face declarations, app typography |

### Frontend shared components

| File | Responsibility |
|---|---|
| `Frontend/src/Components/Admin-Category-Card.jsx` | Admin category card, ordering, visibility/edit/delete links |
| `Frontend/src/Components/Admin-Category.jsx` | Admin category detail, product selection and bulk actions |
| `Frontend/src/Components/Admin-Product.jsx` | Admin product card and actions |
| `Frontend/src/Components/Banner.jsx` | Home banner with hover videos and GSAP animation |
| `Frontend/src/Components/Categories.jsx` | Public category detail and visible product list |
| `Frontend/src/Components/Category-Card.jsx` | Public category card |
| `Frontend/src/Components/Filter.jsx` | Gender/category checkbox filter UI (currently not connected to filtering) |
| `Frontend/src/Components/Footer.jsx` | Bilingual footer and contact information |
| `Frontend/src/Components/Hero.jsx` | Home hero copy/images and scroll animation |
| `Frontend/src/Components/Landing-Page.jsx` | Landing visuals, brand links and language-aware text |
| `Frontend/src/Components/MiniNavbar.jsx` | Landing-page navigation, social links and language selector |
| `Frontend/src/Components/MostPopular.jsx` | Promotional image/video category section |
| `Frontend/src/Components/MyMap.jsx` | Leaflet map with directions link |
| `Frontend/src/Components/Navbar.jsx` | Shared navigation and scroll fade behavior |
| `Frontend/src/Components/Page4.jsx` | Home editorial section with scroll-triggered images |
| `Frontend/src/Components/Product.jsx` | Admin product card (separate from the public product card) |

### Frontend product cards

| File | Responsibility |
|---|---|
| `Frontend/src/Product/Product.jsx` | Public product card and local cart add action |
| `Frontend/src/Product/CartProduct.jsx` | Card used in the cart |

### Frontend pages

| File | Responsibility |
|---|---|
| `Frontend/src/Pages/About.jsx` | Bilingual About page, showcase videos, location/contact details |
| `Frontend/src/Pages/Add-Category.jsx` | Admin category creation form and image preview |
| `Frontend/src/Pages/Add-Product.jsx` | Admin product creation, category/tag selection, image previews |
| `Frontend/src/Pages/Admin-Dashboard.jsx` | Category administration, search and reorder |
| `Frontend/src/Pages/admin-login.jsx` | Admin login form and token/context setup |
| `Frontend/src/Pages/Cart.jsx` | Reads and edits `cartproducts` localStorage |
| `Frontend/src/Pages/Contact.jsx` | Placeholder page displaying “Contact” |
| `Frontend/src/Pages/Delete-Category.jsx` | Password-confirmed category deletion |
| `Frontend/src/Pages/Delete-Product.jsx` | Product deletion on page entry |
| `Frontend/src/Pages/Edit-Category.jsx` | Admin category editor and image replacement |
| `Frontend/src/Pages/Edit-Product.jsx` | Admin product editor, tags, and image reconciliation |
| `Frontend/src/Pages/HiddenProductsPage.jsx` | Admin list of hidden products and visibility restore |
| `Frontend/src/Pages/Home.jsx` | Home composition and `/awake` API ping |
| `Frontend/src/Pages/Logout.jsx` | Calls logout and clears browser token |
| `Frontend/src/Pages/ProdcutsPage.jsx` | Category listing, cache validation, local search and paging |
| `Frontend/src/Pages/Product-Detial.jsx` | Product details, cached lookup, related products, zoom and cart |
| `Frontend/src/Pages/ProductVisible.jsx` | Triggers product visibility toggle then navigates back |
| `Frontend/src/Pages/Search-Page.jsx` | Debounced UI for fuzzy product search |
| `Frontend/src/Pages/UpdateOrder-Category.jsx` | Alternate category reorder UI; not referenced by the router |
| `Frontend/src/Pages/VideoGallary.jsx` | Bilingual-shell video gallery with mute controls |
| `Frontend/src/Pages/Visible.jsx` | Triggers category visibility toggle then navigates back |

### Frontend project configuration and static assets

`Frontend/package.json` declares the app scripts and dependencies; `Frontend/vite.config.js` configures React; `Frontend/tailwind.config.js` scans the HTML and `src`; `Frontend/postcss.config.js` enables Tailwind and Autoprefixer; `Frontend/eslint.config.js` configures ESLint; `Frontend/vercel.json` rewrites requests to the SPA entry; `Frontend/index.html` provides the app root and title. `Frontend/public/fonts/` holds local font assets. Backend and frontend lockfiles pin npm dependency resolution.

## 10. Findings and recommended improvements

Items below are based on the checked-in code, ordered by impact. They are recommendations, not claims that the behavior has already been changed.

### Priority 0 — security and data correctness

1. **Restrict admin account creation.** `POST /admin/signup` is public and creates a privileged admin. Disable public signup after bootstrap or require an existing administrator/invite.
2. **Do not persist bearer JWTs in `localStorage`.** A same-origin XSS can read `Admin-Token`. Prefer an `HttpOnly`, `Secure`, appropriately `SameSite` cookie-only flow, set Axios `withCredentials`, align CORS credential settings, and add CSRF protection as needed. Keep cookie settings consistent when clearing it.
3. **Enforce visibility in the API.** Public category/product/search responses currently include hidden records; visibility is mostly filtered in selected React views. Apply public visibility filters server-side and keep admin-only endpoints for hidden items.
4. **Validate and limit uploads server-side.** Add file-size/count/MIME allowlists and safe image processing limits at Multer/Sharp boundaries. The browser's 5 MB check is not a security or capacity limit.
5. **Make catalog mutations consistent.** Product/category writes, Cloudinary deletes, and category reference changes span multiple systems/queries without transactions. Use MongoDB transactions where available, safe cleanup queues/retries for Cloudinary, and reconciliation tooling.

### Priority 1 — fix concrete defects and reliability

1. **Fix standard search parameters.** Implement `minPrice`, `maxPrice`, and `sortBy`, validate/clamp `page` and `limit`, and combine tag/text filters intentionally.
2. **Create and manage the MongoDB text index.** Add a migration/initialization command and verify the index is deployed. Avoid silent error-to-empty fallbacks; expose actionable logs and retain the original failure context.
3. **Unify cache validity.** Product mutations should invalidate/update the catalog version used by `/category/lastUpdated`; choose one TTL and one invalidation policy for category, product detail, and related-products data.
4. **Correct HTTP status/response contracts.** `GET /product/data/:id` responds with 404 on success; product read/search error paths also use 404 for broad failures. Define and test consistent 4xx/5xx statuses.
5. **Review category edit image semantics.** The controller currently keeps the existing image when no replacement is uploaded; the UI's `remove_image` intent is not handled. Implement explicit keep/replace/remove behavior and clean up old assets safely.
6. **Fix admin card action wiring.** In `Frontend/src/Components/Admin-Product.jsx`, the eye-icon button is wired to the delete handler rather than `onToggleVisibility`; use the visibility callback and avoid destructive action from the visibility control.
7. **Make add-to-cart cooldown state persistent.** The cooldown variable in product cards is a local variable recreated on each render, so it does not reliably prevent repeated clicks. Use a ref/state or remove the cooldown if duplicate prevention is sufficient.
8. **Handle stale/invalid localStorage safely.** Cart reads call `JSON.parse` without a try/catch and browser storage can be unavailable/quota-limited. Store only product IDs or minimal snapshots and reconcile with current server data.
9. **Wait for DB readiness before listening.** `app.js` calls `db()` without awaiting it before `app.listen`; initialize dependencies first and fail startup clearly if MongoDB/Redis is unavailable.
10. **Protect and observe Redis usage.** Add Redis connection/error handlers and define behavior when Redis is down; currently blacklist lookups are essential to admin auth.

### Priority 2 — maintainability and user experience

1. Add backend request tests for authentication, validation, visibility, CRUD, and search; add frontend tests for routes/forms and cart/cache utilities.
2. Add request schema validation for every route, especially query pagination, ID formats, bulk lists, and update payloads. Validate update operations with Mongoose/Joi and restrict writable fields.
3. Add structured logging, centralized Express error handling, request IDs, health/readiness endpoints for MongoDB/Redis/Cloudinary, and graceful shutdown.
4. Make frontend auth state reactive and clear `AdminContext` on logout; avoid depending on a one-time token read and an effect with incomplete dependencies.
5. Implement the existing filter UI or remove it, finish the Contact page, and document whether category listing is intended to show all catalog categories or only visible ones.
6. Improve accessibility: meaningful alt text, keyboard-operable controls, visible focus states, labels for icon-only buttons, reduced-motion handling, and responsive form layout.
7. Consolidate duplicate navigation, media cards, language strings, cache logic, and toast providers; move hard-coded content/URLs into a small content/config layer.
8. Add API pagination for category/product lists and avoid populating every product on every category request as the catalog grows.
9. Remove unused imports/dependencies and dead UI code after verifying package usage. Backend `npm test` currently has no test suite.
10. Define a product lifecycle for the rental catalog (availability, rental terms, price, contact/booking workflow) if the business intends the site to accept rental requests or orders.

## 11. Operational notes

- Keep all `.env` files private and rotate any credential that has been exposed.
- Cloudinary cleanup is attempted during product/category deletion, but external API failure can leave orphaned assets; periodically reconcile database public IDs with Cloudinary.
- The category ordering script connects to MongoDB, sorts categories by `createdAt`, and rewrites `order`. Run it intentionally as an operational migration, not on every app start.
- Vercel's frontend rewrite supports client-side routes, but the API is a separate Express deployment and must be reachable at `VITE_API_URL`.
- The map uses OpenStreetMap tile servers; review their usage policy and expected traffic before scaling.
- The current source inspection is not a security certification or load/performance test. Validate deployment settings and run tests against staging before production changes.
