# Abroad Job Consultancy CRM System

A secure, production-ready CRM system with separate frontend and backend codebases for managing telecallers, companies, jobs, agencies, and leads in the abroad job consultancy business.

## 📋 Project Overview

This CRM system provides:
- **Two distinct roles**: Admin and Telecaller with role-based access control
- **Atomic ID generation**: KIT### for telecallers, KIC### for companies, KIA### for agencies
- **Secure data handling**: Field-level encryption for sensitive data (Aadhaar, Passport)
- **Soft delete with recycle bin**: 180-day retention with admin restore/hard-delete capability
- **Comprehensive audit logging**: Track all CRUD operations with before/after snapshots
- **JWT authentication**: Access and refresh token implementation
- **RESTful API**: OpenAPI/Swagger documented endpoints
- **Modern React UI**: Material-UI components with responsive design

## 🏗️ Architecture

### Technology Stack

**Backend (crm-backend)**
- Node.js 18+ with Express.js
- PostgreSQL (Supabase) with Row Level Security
- JWT for authentication
- Bcrypt for password hashing
- Field-level encryption for PII
- Swagger/OpenAPI documentation

**Frontend (crm-frontend)**
- React 19 with Vite
- Material-UI (MUI) components
- React Router for navigation
- Axios for API calls
- React Hook Form for forms
- Notistack for notifications

## 📁 Project Structure

```
project/
├── crm-backend/          # Node.js Express API
│   ├── src/
│   │   ├── config/       # Database configuration
│   │   ├── controllers/  # Request handlers
│   │   ├── middleware/   # Auth, audit, error handling
│   │   ├── routes/       # API routes
│   │   ├── services/     # Business logic
│   │   ├── utils/        # Utilities (encryption, JWT, audit)
│   │   └── server.js     # Main server file
│   ├── scripts/
│   │   └── seed.js       # Database seeding script
│   ├── .env              # Environment variables
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── package.json
│
└── crm-frontend/         # React application
    ├── src/
    │   ├── components/   # Reusable UI components
    │   ├── contexts/     # React contexts (Auth, etc.)
    │   ├── pages/        # Page components
    │   ├── services/     # API service layer
    │   └── utils/        # Helper functions
    ├── .env
    ├── Dockerfile
    └── package.json
```

## 🚀 Quick Start

### Prerequisites

- Node.js 18 or higher
- npm or yarn
- Supabase account (database already provisioned)

### 1. Backend Setup

```bash
cd crm-backend

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with your Supabase credentials (already configured in .env)

# Start the server
npm run dev
```

The backend API will be available at `http://localhost:5000`

### 2. Seed Database

With the backend running, open a new terminal:

```bash
cd crm-backend
npm run seed
```

This creates:
- 1 Admin (username: `admin`, password: `Admin@123`)
- 3 Telecallers (username: `john.doe` / `jane.smith` / `mike.johnson`, password: `Tele@123`)
- 5 Companies with jobs
- 5 Agencies
- 20 Leads

### 3. Frontend Setup

```bash
cd crm-frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will be available at `http://localhost:3000`

### 4. Access the Application

1. Open browser to `http://localhost:3000`
2. Login as Admin: `admin` / `Admin@123`
3. Or login as Telecaller: `john.doe` / `Tele@123`

## 🔐 Authentication & Authorization

### Admin Capabilities
- Create and manage telecallers
- View all data across the system
- Access recycle bin (restore/hard delete)
- Full CRUD on all entities
- View audit logs

### Telecaller Capabilities
- Create/view/edit companies, jobs, agencies
- Create/view/edit leads (only assigned to them)
- Force password change on first login
- Limited delete permissions

### Internal Admin Creation

Admins can ONLY be created via the internal API endpoint with system API key:

```bash
curl -X POST http://localhost:5000/api/auth/internal/admins \
  -H "X-SYSTEM-API-KEY: CRM-SYSTEM-KEY-2024-SECURE-TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "newadmin",
    "password": "SecurePass@123",
    "email": "admin@example.com",
    "mobile_number": "+1234567890",
    "name": "New Admin"
  }'
```

## 📊 Database Schema

### Key Tables

- **users**: Admin and telecaller authentication
- **telecallers**: Telecaller profiles (KIT### IDs)
- **companies**: Company records (KIC### IDs)
- **jobs**: Job listings linked to companies
- **agencies**: Agency records (KIA### IDs)
- **leads**: Lead management with encrypted PII
- **audit_logs**: Complete audit trail
- **id_sequences**: Atomic ID generation counters

### ID Generation

IDs are generated atomically using PostgreSQL sequences:
- Telecaller IDs: `KIT001`, `KIT002`, ...
- Company IDs: `KIC001`, `KIC002`, ...
- Agency IDs: `KIA001`, `KIA002`, ...

## 🔒 Security Features

1. **Password Security**: Bcrypt hashing with salt rounds
2. **Field Encryption**: AES-256-CBC for Aadhaar/Passport
3. **Row Level Security**: Database-enforced access control
4. **JWT Tokens**: Short-lived access (15m) + long-lived refresh (7d)
5. **Rate Limiting**: API request throttling
6. **CORS Protection**: Configured allowed origins
7. **Audit Logging**: Every action tracked with user, timestamp, and data snapshots

## 🗑️ Soft Delete & Recycle Bin

### Behavior

1. **Soft Delete**: Sets `is_deleted = true`, hides from default views
2. **Undo Toast**: 8-second window to restore after delete
3. **Recycle Bin** (Admin only): View all deleted items
4. **Restore**: Admin can restore soft-deleted items
5. **Hard Delete**: Admin can permanently delete with required reason
6. **Retention**: 180 days (configurable) before auto-cleanup
7. **Blocking Rules**: Cannot delete resources with active dependencies

### Example: Company Deletion

- Telecaller tries to delete company with active jobs → **409 Conflict** with blocking list
- Admin can override and delete (soft delete)
- Admin can restore from recycle bin or hard delete permanently

## 📝 API Documentation

Once backend is running, access Swagger UI at:
```
http://localhost:5000/api-docs
```

### Key Endpoints

**Authentication**
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - Logout
- `POST /api/auth/change-password` - Change password
- `POST /api/auth/internal/admins` - Create admin (requires X-SYSTEM-API-KEY)

**Telecallers** (Admin only)
- `POST /api/telecallers` - Create telecaller
- `GET /api/telecallers` - List telecallers
- `GET /api/telecallers/:id` - Get details
- `PUT /api/telecallers/:id` - Update
- `DELETE /api/telecallers/:id` - Soft delete

**Companies / Jobs / Agencies / Leads**
- Standard CRUD operations
- GET endpoints support pagination, search, filtering
- All include soft delete and restore endpoints

**Recycle Bin** (Admin only)
- `GET /api/recycle-bin` - List deleted items
- `DELETE /api/recycle-bin/:table/:id` - Hard delete
- `POST /api/recycle-bin/cleanup` - Clean old items

## 🧪 Testing

### Backend Tests

```bash
cd crm-backend
npm test
```

### Test Coverage

```bash
npm test -- --coverage
```

## 🐳 Docker Deployment

### Backend

```bash
cd crm-backend
docker-compose up -d
```

### Full Stack (Backend + Frontend)

Create a root `docker-compose.yml`:

```yaml
version: '3.8'

services:
  backend:
    build: ./crm-backend
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production
      # ... other env vars

  frontend:
    build: ./crm-frontend
    ports:
      - "3000:80"
    environment:
      - VITE_API_URL=http://localhost:5000/api
    depends_on:
      - backend
```

## 🌐 Deployment

### Heroku

**Backend:**
```bash
cd crm-backend
heroku create your-crm-backend
heroku config:set NODE_ENV=production
heroku config:set SUPABASE_URL=...
git push heroku main
```

**Frontend:**
```bash
cd crm-frontend
npm run build
# Deploy dist/ to static hosting (Netlify, Vercel, etc.)
```

### DigitalOcean / AWS / VPS

1. Set up Node.js environment
2. Clone repositories
3. Install dependencies: `npm ci --production`
4. Set environment variables
5. Use PM2 for process management:
   ```bash
   pm2 start src/server.js --name crm-backend
   ```
6. Configure Nginx as reverse proxy

## 📦 Environment Variables

### Backend (.env)

```
PORT=5000
NODE_ENV=development

SUPABASE_URL=your-supabase-url
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-key

JWT_SECRET=your-jwt-secret
JWT_REFRESH_SECRET=your-refresh-secret
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

SYSTEM_API_KEY=your-system-api-key
ENCRYPTION_KEY=32-character-encryption-key

CORS_ORIGIN=http://localhost:3000
SOFT_DELETE_RETENTION_DAYS=180
```

### Frontend (.env)

```
VITE_API_URL=http://localhost:5000/api
VITE_APP_NAME=CRM System
```

## 🎯 Key Features Implementation

### 1. Actions Column (View/Edit/Delete)

Every data table includes an Actions column with:
- **View**: Read-only modal showing full details
- **Edit**: Pre-filled form for updates
- **Delete**: Soft delete with 8-second undo toast

### 2. Form Validations

All forms include:
- Email format validation
- Phone number format validation
- Salary range validation (end >= start)
- Passport expiry > issue date validation
- Required field validation
- Custom business rules

### 3. KPI Dashboard

Telecaller dashboard shows:
- Total leads assigned
- Leads by status (pie chart)
- Recent activity
- Quick-create shortcuts
- Hot jobs list

### 4. Audit Trail

Every action logged with:
- User who performed action
- Action type (create/read/update/delete/restore/hard_delete)
- Timestamp
- Before snapshot (for updates/deletes)
- After snapshot (for creates/updates)
- IP address and user agent

## 🔧 Troubleshooting

### Backend won't start
- Check Supabase credentials in `.env`
- Verify database is accessible
- Check port 5000 is not in use

### Frontend API errors
- Ensure backend is running on port 5000
- Check `VITE_API_URL` in frontend `.env`
- Verify CORS_ORIGIN in backend `.env` matches frontend URL

### Login fails
- Check username/password are correct
- Verify JWT secrets are set in backend `.env`
- Check browser console for errors

### Seed script fails
- Ensure backend server is running first
- Check SYSTEM_API_KEY matches between seed script and backend
- Verify database connection

## 📄 License

MIT

## 👥 Support

For issues and questions:
1. Check the troubleshooting section
2. Review API documentation at `/api-docs`
3. Check backend logs for detailed error messages

## 🎓 Development Guidelines

### Backend
- Follow RESTful conventions
- Use parameterized queries (prevent SQL injection)
- Always validate input
- Log audit trail for all mutations
- Use transactions for multi-step operations

### Frontend
- Use React hooks and functional components
- Implement proper error handling
- Show loading states
- Validate forms before submission
- Use Material-UI components consistently

## 📌 Important Notes

1. **Admin Creation**: Only via internal API with X-SYSTEM-API-KEY header
2. **Password Policy**: Minimum 8 characters, must change on first login for telecallers
3. **Soft Delete Retention**: 180 days by default, configurable
4. **JWT Expiry**: Access tokens expire in 15 minutes, refresh in 7 days
5. **Rate Limiting**: 100 requests per 15 minutes per IP
6. **Encryption**: Aadhaar and Passport numbers encrypted at rest
7. **RLS Policies**: Enforced at database level for additional security

## ✅ Acceptance Criteria Status

- ✅ Separate frontend & backend repositories (JavaScript only)
- ✅ POST /internal/admins with X-SYSTEM-API-KEY
- ✅ Admin can create telecallers with KIT### IDs
- ✅ Telecaller login and access to Company/Job/Lead/Agency menus
- ✅ Tables with Actions column (View/Edit/Delete)
- ✅ Soft delete, undo toast, recycle bin, admin hard delete
- ✅ Atomic sequence generation (concurrency-safe)
- ✅ RBAC enforced server-side
- ✅ Sensitive fields encrypted, PII masked in UI
- ✅ OpenAPI documentation
- ✅ Dockerized with seed script
- ✅ Sample admin created via internal API
- ✅ Comprehensive README

---

**Built with ❤️ for Abroad Job Consultancy**
