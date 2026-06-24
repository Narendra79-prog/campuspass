# CampusPass - Event Registration & Ticketing Platform

College event registration, ticketing, and check-in platform with QR codes, Razorpay payments, and role-based access control.

## Features

- **3 User Roles**: Admin, Ticket Seller, Ticket Checker
- **Event Management**: Create/edit events with multiple ticket types (Delegate, Executive)
- **Ticket Sales**: Cash and Razorpay online payments
- **QR Code Tickets**: Auto-generated QR codes with 12-digit unique serials
- **Email Notifications**: HTML emails with PDF ticket attachments via Gmail SMTP
- **Check-In System**: Camera-based QR scanning + manual serial entry
- **Admin Dashboard**: Sales analytics with charts and revenue reports
- **PDF Generation**: Downloadable ticket PDFs
- **Print Support**: Browser print dialog for physical tickets
- **Premium Dark UI**: Glassmorphism design with animations

## Tech Stack

| Layer      | Technology            |
|------------|----------------------|
| Frontend   | React (Vite)          |
| Backend    | Node.js + Express     |
| Database   | Supabase (Postgres)   |
| Payments   | Razorpay (Test Mode)  |
| Email      | Nodemailer (Gmail)    |
| QR Codes   | qrcode (npm)          |
| QR Scanner | html5-qrcode         |
| Charts     | Recharts              |
| PDF        | PDFKit                |
-------------------------------------
## Quick Start

### 1. Prerequisites
- Node.js 18+
- Supabase project
- Razorpay test account
- Gmail App Password

### 2. Database Setup
1. Go to your Supabase Dashboard → SQL Editor
2. Copy and run the contents of `backend/db/schema.sql`

### 3. Backend Setup
```bash
cd backend
cp .env.example .env
# Edit .env with your credentials
npm install
npm run seed    # Creates test users + sample event
npm run dev     # Starts on port 5000
```

### 4. Frontend Setup
```bash
cd frontend
npm install
npm run dev     # Starts on port 5173
```

### 5. Open the App
Visit `http://localhost:5173`

## Test Credentials

| Role    | Email                   | Password   |
|---------|------------------------|------------|
| Admin   | admin@campuspass.com   | admin123   |
| Seller  | seller@campuspass.com  | seller123  |
| Checker | checker@campuspass.com | checker123 |

## Environment Variables

Create `backend/.env` from `.env.example`:

```env
PORT=5000
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
JWT_SECRET=your-jwt-secret-minimum-32-chars
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxxx
RAZORPAY_KEY_SECRET=xxxxxxxxxxxxxxxxxxxx
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-gmail-app-password
FRONTEND_URL=http://localhost:5173
```

## API Endpoints
----------------------------------------------------------------------------------
| Method | Path                       | Role          | Description              |
|--------|---------------------------|---------------|--------------------------|
| POST   | /api/auth/login           | Public        | Login with email/password |
| GET    | /api/auth/me              | Authenticated | Get current user          |
| GET    | /api/events               | Authenticated | List events               |
| POST   | /api/events               | Admin         | Create event              |
| PUT    | /api/events/:id           | Admin         | Update event              |
| DELETE | /api/events/:id           | Admin         | Delete event              |
| GET    | /api/users                | Admin         | List users                |
| POST   | /api/users                | Admin         | Create user               |
| DELETE | /api/users/:id            | Admin         | Delete user               |
| POST   | /api/tickets/sell         | Seller/Admin  | Sell ticket (cash/online) |
| POST   | /api/tickets/sell/confirm | Seller/Admin  | Confirm Razorpay payment  |
| GET    | /api/tickets/validate     | Checker/Admin | Validate ticket           |
| POST   | /api/tickets/checkin      | Checker/Admin | Check-in ticket           |
| GET    | /api/tickets              | Authenticated | List tickets              |
| GET    | /api/tickets/:id/pdf      | Authenticated | Download ticket PDF       |
| GET    | /api/reports/sales        | Admin         | Sales report              |
| GET    | /api/reports/checkins     | Admin         | Check-in report           |
----------------------------------------------------------------------------------
## Project Structure

```
campuspass/
├── backend/
│   ├── db/
│   │   ├── schema.sql     # Database schema
│   │   └── seed.js        # Seed test data
│   ├── lib/
│   │   ├── supabase.js    # Supabase client
│   │   ├── razorpay.js    # Razorpay client
│   │   ├── qrGenerator.js # QR code generation
│   │   └── emailService.js# Email + PDF service
│   ├── middleware/
│   │   └── auth.js        # JWT + RBAC middleware
│   ├── routes/
│   │   ├── auth.js        # Auth endpoints
│   │   ├── events.js      # Events CRUD
│   │   ├── users.js       # User management
│   │   ├── tickets.js     # Ticket operations
│   │   └── reports.js     # Analytics
│   └── server.js          # Express entry point
├── frontend/
│   └── src/
│       ├── context/       # Auth context
│       ├── layouts/       # Dashboard layout
│       ├── components/    # Reusable components
│       ├── pages/
│       │   ├── admin/     # Dashboard, Events, Users, Reports
│       │   ├── seller/    # Sell, Confirmation, History
│       │   └── checker/   # Check-In, History
│       ├── utils/         # API client
│       ├── App.jsx        # Router
│       └── index.css      # Design system
└── README.md
```
