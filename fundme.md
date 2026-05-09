# Crescent Foundation – Full-Stack Fundraising Platform

## Stack
- **Backend**: Laravel 11 (REST API only – no Blade views except for auth scaffolding if needed)
- **Frontend**: React 18 + Vite (fully decoupled SPA)
- **State Management**: Zustand or React Query (TanStack Query) for all server state
- **Styling**: Tailwind CSS
- **Auth**: Laravel Sanctum (token-based for SPA)
- **DB**: MySQL

---

## Architecture Rules (CRITICAL)
1. **Laravel is API-only.** Every data operation MUST go through a versioned REST API (`/api/v1/...`). No server-side rendering, no Blade templates for frontend.
2. **React consumes 100% of its data from Laravel APIs.** No hardcoded data in React components. All content (campaigns, donations, settings, chatbot FAQs, impact metrics, footer info) must come from API calls.
3. **Axios** (with interceptors for auth token injection and 401 handling) is the HTTP client in React.
4. **React Router v6** for client-side routing.
5. **Environment variables**: React uses `.env` with `VITE_API_BASE_URL=http://localhost:8000/api/v1`. Laravel uses `.env` for DB, mail, payment keys.
6. All API responses follow a **consistent JSON envelope**: `{ success, data, message, errors?, meta? }`.

---

## Laravel Backend – Required API Modules

### Auth APIs (`/api/v1/auth`)
- `POST /register` – user registration + send verification email
- `POST /login` – returns Sanctum token
- `POST /logout`
- `POST /forgot-password`
- `POST /reset-password`
- `GET /me` – authenticated user profile
- `PUT /profile` – update profile
- `POST /email/verify/{id}/{hash}`

### Campaigns APIs (`/api/v1/campaigns`)
- `GET /` – paginated list with filters: category, keyword, status, featured, sort (recent, most-funded)
- `GET /{slug}` – campaign details
- `GET /featured` – featured campaigns for homepage
- `GET /categories` – list all categories
- Admin only:
  - `POST /` – create campaign
  - `PUT /{id}` – update campaign
  - `DELETE /{id}` – delete campaign
  - `POST /{id}/status` – change status (active/completed/draft/archived)
  - `POST /{id}/feature` – toggle featured
  - `POST /{id}/updates` – add campaign update
  - `POST /{id}/image` – upload campaign image

### Donations APIs (`/api/v1/donations`)
- `POST /` – create donation (one-time or recurring), returns payment intent/session
- `GET /` – authenticated user's donation history (paginated, filterable by date)
- `GET /{id}/receipt` – download PDF receipt
- `GET /tax-summary?year=` – annual tax summary PDF
- `GET /recurring` – user's recurring donations
- `DELETE /recurring/{id}` – cancel recurring donation
- Admin only:
  - `GET /admin` – all donations with filters (campaign, donor, date, status)
  - `GET /admin/stats` – total amounts, donor counts

### Payment Webhooks (`/api/v1/webhooks`)
- `POST /stripe` – handle Stripe events (payment_intent.succeeded, failed, invoice.paid for recurring)
- `POST /paypal` – handle PayPal IPN/webhooks
- Webhooks must verify signatures before processing

### Admin APIs (`/api/v1/admin`)
- `GET /dashboard` – stats: total campaigns, donations, donors, users, recent activity
- `GET /donors` – donor list with search/filter
- Campaigns CRUD (see above)
- Donations management (see above)
- `GET|PUT /settings/contact` – contact info (org name, address, phone, email, map link, footer text)
- `GET|PUT /settings/smtp` – SMTP configuration
- `POST /settings/smtp/test` – send test email
- `GET|PUT /settings/impact` – impact dashboard metrics (lives impacted, meals served, etc.)
- `GET|PUT /settings/homepage` – hero text, CTA text, featured section config
- `GET|PUT /chatbot/faqs` – manage chatbot Q&A pairs
- `POST /chatbot/faqs` – add FAQ
- `DELETE /chatbot/faqs/{id}` – delete FAQ
- `GET|PUT /settings/donation-tiers` – manage preset donation amounts and impact labels

### Public Content APIs (`/api/v1/content`)
- `GET /homepage` – hero, impact metrics, featured campaigns, trust section
- `GET /footer` – legal info, contact, EIN, Benevity ID, links
- `GET /chatbot/faqs` – public FAQ list for chatbot
- `GET /impact` – live impact dashboard numbers
- `GET /gallery` – gallery images
- `GET /pages/{slug}` – about, mission, privacy-policy, terms, donation-policy

---

## React Frontend – Page & Component Structure

### Public Pages
1. **Home** – Hero, sticky Donate CTA, Featured Campaigns, Impact Dashboard, Trust Section, Footer
2. **Campaigns** – Filterable campaign listing cards (category, keyword, status, featured)
3. **Campaign Detail** – Full details, Crescent Phase Progress Tracker, Donation Form, Updates, Related Campaigns, Social Share
4. **Donate** – General donation page with tiered amounts
5. **About** – content from API
6. **Mission** – content from API
7. **Gallery** – images from API
8. **Contact** – contact info from API + contact form
9. **Login / Register** – auth forms
10. **Privacy Policy / Terms / Donation Policy** – from API

### Donor Dashboard (authenticated)
- Profile summary
- Total donated + recent donations
- Payment history table (filterable)
- Receipt downloads
- Recurring donation management (view/cancel)
- Annual tax summary download
- Account settings

### Admin Panel (admin role only, separate layout)
- Dashboard with stats cards + charts (donations over time, campaign performance, donor growth, payment method breakdown) using Recharts or Chart.js
- Campaigns management (CRUD table)
- Campaign categories management
- Donations management (filterable table)
- Donors list
- Contact Settings form
- Impact Metrics editor
- Chatbot FAQ manager
- SMTP Settings + test email button
- Homepage content editor

---

## Special Features to Implement

### Crescent Phase Progress Tracker
A custom SVG moon-phase component in React:
- 0% → New Moon (dark circle)
- 25% → Crescent
- 50% → Half Moon
- 75% → Gibbous
- 100% → Full Moon (bright circle)
- Animate moon waxing smoothly as percentage changes
- Used on campaign detail pages and campaign cards

### Donation Form
- Preset donation tiers (amounts + impact labels from API)
- Custom amount input
- One-time / Recurring toggle
- Anonymous donation checkbox
- "Cover the fees" toggle (adds 3% dynamically, shows updated total)
- Donor info fields
- Payment method: Card, Apple Pay, Google Pay, PayPal
- Optional account creation for guests

### Sticky Donate Button
- Sticky header on all pages
- High-contrast "Donate Now" button always visible
- Mobile + desktop compatible

### AI Community Assistant Chatbot
- Floating chat widget (bottom-right)
- Loads FAQs from `/api/v1/chatbot/faqs`
- Simple keyword-matching or LLM-powered responses
- Does NOT expose any donor data

### Automated PDF Receipt
- Generated server-side in Laravel (use `barryvdh/laravel-dompdf`)
- Triggered after successful payment webhook
- Emailed automatically to donor
- Includes: logo, donor name, amount, date, campaign, transaction ID, EIN, 501(c)(3) status

---

## Laravel Project Setup Commands
```bash
composer create-project laravel/laravel crescent-backend
cd crescent-backend
composer require laravel/sanctum
composer require barryvdh/laravel-dompdf
composer require spatie/laravel-permission
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

## React Project Setup Commands
```bash
npm create vite@latest crescent-frontend -- --template react
cd crescent-frontend
npm install axios react-router-dom @tanstack/react-query zustand tailwindcss @tailwindcss/vite recharts
npx tailwindcss init
```

---

## Folder Structure

### Laravel (`crescent-backend/`)
```
app/
  Http/Controllers/Api/V1/
    AuthController.php
    CampaignController.php
    DonationController.php
    WebhookController.php
    Admin/DashboardController.php
    Admin/SettingsController.php
    Admin/ChatbotController.php
  Models/ (User, Campaign, Category, Donation, RecurringDonation, FAQ, Setting)
  Services/ (PaymentService, ReceiptService, MailService)
routes/api.php  ← all routes here
```

### React (`crescent-frontend/src/`)
```
api/          ← all axios calls organized by module
  campaigns.js
  donations.js
  auth.js
  admin.js
  content.js
components/
  CrescentTracker/
  DonationForm/
  ChatBot/
  CampaignCard/
pages/
  public/
  dashboard/
  admin/
layouts/
  PublicLayout.jsx
  DashboardLayout.jsx
  AdminLayout.jsx
store/        ← Zustand stores
hooks/        ← custom React Query hooks
```

---

## Security Requirements
- Sanctum middleware on all protected routes
- `admin` middleware (spatie/laravel-permission) on all admin routes
- CORS configured for React dev + production origins
- CSRF not needed (token-based SPA auth)
- Payment webhook signature verification (Stripe: `Stripe-Signature` header)
- No raw card data stored – use Stripe Elements / PayPal JS SDK
- HTTPS enforced in production
- Input validation on all API endpoints (Form Requests)
- XSS: React handles this by default; sanitize any HTML content from API

---

## Start Order
1. Set up Laravel with DB, Sanctum, Permissions
2. Create all migrations and models
3. Build all API routes and controllers (start with Auth → Campaigns → Donations → Admin → Content)
4. Set up React with routing, Axios instance, React Query provider
5. Build API service layer in React (`src/api/`)
6. Build layouts and pages consuming APIs
7. Implement Crescent Phase Tracker component
8. Implement Donation Form with payment integration
9. Build Admin Panel
10. Build Donor Dashboard
11. Implement Chatbot widget
12. Implement PDF receipt generation + email
13. Test all API endpoints and frontend flows
14. Security audit + mobile responsiveness check