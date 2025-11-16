# Quick Start Guide

Get the CRM system running in 5 minutes!

## Prerequisites Checklist

- [ ] Node.js 18+ installed
- [ ] npm installed
- [ ] Terminal/command prompt open

## Step 1: Start Backend (2 minutes)

```bash
# Navigate to backend
cd crm-backend

# Install dependencies (first time only)
npm install

# Start the server
npm run dev
```

✅ Backend running at `http://localhost:5000`

## Step 2: Seed Database (1 minute)

Open a **new terminal window**:

```bash
cd crm-backend

# Create admin and sample data
npm run seed
```

✅ Database populated with:
- 1 Admin (username: `admin`, password: `Admin@123`)
- 3 Telecallers
- 5 Companies
- 10 Jobs
- 5 Agencies
- 20 Leads

## Step 3: Start Frontend (2 minutes)

Open another **new terminal window**:

```bash
# Navigate to frontend
cd crm-frontend

# Install dependencies (first time only)
npm install

# Start the development server
npm run dev
```

✅ Frontend running at `http://localhost:3000`

## Step 4: Login

1. Open browser to `http://localhost:3000`
2. Login with:

**Admin Account**:
- Username: `admin`
- Password: `Admin@123`

**Telecaller Account**:
- Username: `john.doe`
- Password: `Tele@123`

## 🎉 You're Done!

The CRM system is now running locally.

## What to Explore

### As Admin:
- Create telecallers
- View all data
- Access recycle bin
- View audit logs

### As Telecaller:
- Create companies
- Create jobs
- Create agencies
- Create and manage leads

## API Documentation

Visit `http://localhost:5000/api-docs` for complete API documentation.

## Troubleshooting

### Backend won't start
- Check if port 5000 is available
- Verify `.env` file exists in crm-backend
- Check console for error messages

### Frontend won't start
- Check if port 3000 is available
- Verify `.env` file exists in crm-frontend
- Run `npm install` again

### Can't login
- Ensure backend is running
- Check that seed script completed successfully
- Verify browser console for errors

### Database connection issues
- Supabase credentials are pre-configured
- Check internet connection
- Verify SUPABASE_URL in backend `.env`

## Next Steps

1. **Read Documentation**: Check `README.md` for full details
2. **Explore API**: Visit `/api-docs` for endpoint details
3. **Customize**: Modify components to fit your needs
4. **Deploy**: Follow `DEPLOYMENT.md` for production deployment

## Useful Commands

```bash
# Backend
cd crm-backend
npm run dev          # Start development server
npm run seed         # Populate database
npm test             # Run tests
npm run build        # Build for production

# Frontend
cd crm-frontend
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
```

## Important URLs

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- API Docs: http://localhost:5000/api-docs
- Health Check: http://localhost:5000/health

## Default Credentials

After seeding:

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | Admin@123 |
| Telecaller | john.doe | Tele@123 |
| Telecaller | jane.smith | Tele@123 |
| Telecaller | mike.johnson | Tele@123 |

## System API Key

For creating admins via internal API:
```
X-SYSTEM-API-KEY: CRM-SYSTEM-KEY-2024-SECURE-TOKEN
```

Example:
```bash
curl -X POST http://localhost:5000/api/auth/internal/admins \
  -H "X-SYSTEM-API-KEY: CRM-SYSTEM-KEY-2024-SECURE-TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"username":"newadmin","password":"Pass@123","email":"admin@example.com","mobile_number":"+1234567890"}'
```

## Need Help?

1. Check `README.md` for detailed documentation
2. Check `DEPLOYMENT.md` for deployment guides
3. Check `PROJECT_STATUS.md` for project overview
4. Review API documentation at `/api-docs`

---

**Happy coding! 🚀**
