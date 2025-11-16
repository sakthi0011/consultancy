# Deployment Guide

Complete guide for deploying the Abroad Job Consultancy CRM system to production.

## Prerequisites

- Node.js 18+ environment
- Access to Supabase database
- Domain name (optional but recommended)
- SSL certificate (for HTTPS)

## Environment Setup

### Backend Environment Variables

Create `crm-backend/.env` with production values:

```bash
NODE_ENV=production
PORT=5000

# Supabase (from your Supabase dashboard)
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-role-key

# Generate secure random strings for these
JWT_SECRET=$(openssl rand -base64 64)
JWT_REFRESH_SECRET=$(openssl rand -base64 64)
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Generate a secure system API key
SYSTEM_API_KEY=$(openssl rand -base64 32)

# Generate 32-character encryption key
ENCRYPTION_KEY=$(openssl rand -base64 32 | cut -c1-32)

# Update with your frontend URL
CORS_ORIGIN=https://your-frontend-domain.com

# Rate limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Retention
SOFT_DELETE_RETENTION_DAYS=180
```

### Frontend Environment Variables

Create `crm-frontend/.env.production`:

```bash
VITE_API_URL=https://your-backend-domain.com/api
VITE_APP_NAME=CRM System
```

## Deployment Options

### Option 1: Heroku Deployment

#### Backend on Heroku

1. Install Heroku CLI
2. Login and create app:
```bash
cd crm-backend
heroku login
heroku create your-crm-backend
```

3. Set environment variables:
```bash
heroku config:set NODE_ENV=production
heroku config:set SUPABASE_URL=your-url
heroku config:set SUPABASE_SERVICE_KEY=your-key
heroku config:set JWT_SECRET=your-secret
heroku config:set JWT_REFRESH_SECRET=your-refresh-secret
heroku config:set SYSTEM_API_KEY=your-system-key
heroku config:set ENCRYPTION_KEY=your-encryption-key
heroku config:set CORS_ORIGIN=https://your-frontend.netlify.app
```

4. Deploy:
```bash
git init
git add .
git commit -m "Initial commit"
git push heroku main
```

5. Create admin user:
```bash
curl -X POST https://your-crm-backend.herokuapp.com/api/auth/internal/admins \
  -H "X-SYSTEM-API-KEY: your-system-key" \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"YourSecurePass@123","email":"admin@yourcompany.com","mobile_number":"+1234567890"}'
```

6. Run seed script (optional):
```bash
heroku run npm run seed
```

#### Frontend on Netlify

1. Build the project:
```bash
cd crm-frontend
npm run build
```

2. Deploy to Netlify:
   - Sign up at netlify.com
   - Drag and drop the `dist/` folder
   - Or connect your Git repository
   - Set environment variables in Netlify dashboard
   - Configure redirects (create `public/_redirects`):
   ```
   /*  /index.html  200
   ```

### Option 2: DigitalOcean Droplet

#### Setup Droplet

1. Create Ubuntu 22.04 droplet
2. SSH into droplet
3. Install Node.js:
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

4. Install PM2:
```bash
sudo npm install -g pm2
```

#### Deploy Backend

1. Clone repository:
```bash
git clone your-repo-url
cd crm-backend
```

2. Install dependencies:
```bash
npm ci --production
```

3. Create `.env` file with production values

4. Start with PM2:
```bash
pm2 start src/server.js --name crm-backend
pm2 startup
pm2 save
```

#### Setup Nginx

1. Install Nginx:
```bash
sudo apt-get install nginx
```

2. Create Nginx config `/etc/nginx/sites-available/crm`:
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location /api {
        proxy_pass http://localhost:5000/api;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_cache_bypass $http_upgrade;
    }

    location / {
        root /var/www/crm-frontend;
        try_files $uri $uri/ /index.html;
    }
}
```

3. Enable site:
```bash
sudo ln -s /etc/nginx/sites-available/crm /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### Deploy Frontend

1. Build frontend locally:
```bash
cd crm-frontend
npm run build
```

2. Copy to server:
```bash
scp -r dist/* user@your-server:/var/www/crm-frontend/
```

#### Setup SSL with Let's Encrypt

```bash
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
sudo systemctl reload nginx
```

### Option 3: Docker Deployment

#### Create Root docker-compose.yml

```yaml
version: '3.8'

services:
  backend:
    build: ./crm-backend
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_SERVICE_KEY=${SUPABASE_SERVICE_KEY}
      - JWT_SECRET=${JWT_SECRET}
      - JWT_REFRESH_SECRET=${JWT_REFRESH_SECRET}
      - SYSTEM_API_KEY=${SYSTEM_API_KEY}
      - ENCRYPTION_KEY=${ENCRYPTION_KEY}
      - CORS_ORIGIN=http://localhost:3000
    restart: always
    networks:
      - crm-network

  frontend:
    build: ./crm-frontend
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: always
    networks:
      - crm-network

networks:
  crm-network:
    driver: bridge
```

#### Frontend Dockerfile

Create `crm-frontend/Dockerfile`:

```dockerfile
FROM node:18-alpine as build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Create `crm-frontend/nginx.conf`:

```nginx
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://backend:5000/api;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

#### Deploy with Docker Compose

```bash
docker-compose up -d --build
```

### Option 4: AWS Deployment

#### Backend on AWS Elastic Beanstalk

1. Install AWS CLI and EB CLI
2. Initialize EB:
```bash
cd crm-backend
eb init -p node.js crm-backend
```

3. Create environment:
```bash
eb create crm-backend-prod
```

4. Set environment variables:
```bash
eb setenv NODE_ENV=production SUPABASE_URL=xxx JWT_SECRET=xxx ...
```

5. Deploy:
```bash
eb deploy
```

#### Frontend on AWS S3 + CloudFront

1. Create S3 bucket
2. Enable static website hosting
3. Build and upload:
```bash
cd crm-frontend
npm run build
aws s3 sync dist/ s3://your-bucket-name/
```

4. Create CloudFront distribution pointing to S3 bucket

## Post-Deployment Steps

### 1. Create Initial Admin

```bash
curl -X POST https://your-api-domain.com/api/auth/internal/admins \
  -H "X-SYSTEM-API-KEY: your-system-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "SecurePassword@123",
    "email": "admin@yourcompany.com",
    "mobile_number": "+1234567890",
    "name": "System Administrator"
  }'
```

### 2. Test the Application

1. Access frontend at your domain
2. Login with admin credentials
3. Create a test telecaller
4. Test all main features

### 3. Setup Monitoring

#### Backend Health Check

```bash
curl https://your-api-domain.com/health
```

Should return:
```json
{
  "success": true,
  "status": "healthy",
  "database": "connected"
}
```

#### PM2 Monitoring (if using PM2)

```bash
pm2 monit
pm2 logs
```

### 4. Setup Backups

#### Database Backups (Supabase)

Supabase provides automated backups. Configure additional backups:
- Enable Point-in-Time Recovery (PITR)
- Schedule regular database dumps
- Store backups in separate location

#### Application Backups

```bash
# Backup script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
tar -czf backup-$DATE.tar.gz /path/to/app
# Upload to S3 or other storage
aws s3 cp backup-$DATE.tar.gz s3://your-backup-bucket/
```

### 5. Security Hardening

1. **Enable firewall**:
```bash
sudo ufw allow 22
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

2. **Setup fail2ban**:
```bash
sudo apt-get install fail2ban
sudo systemctl enable fail2ban
```

3. **Regular updates**:
```bash
sudo apt-get update && sudo apt-get upgrade
```

4. **Rotate secrets** regularly

### 6. Setup Logging

Configure application logging:
- Use PM2 logs or system logs
- Setup log rotation
- Consider centralized logging (Loggly, Papertrail)

### 7. Performance Optimization

1. Enable Gzip compression in Nginx
2. Configure caching headers
3. Use CDN for static assets
4. Enable database connection pooling
5. Monitor and optimize slow queries

## Scaling Considerations

### Horizontal Scaling

1. **Backend**: Deploy multiple instances behind load balancer
2. **Database**: Use Supabase connection pooling
3. **Frontend**: Use CDN for global distribution

### Vertical Scaling

1. Increase server resources (CPU, RAM)
2. Optimize database queries
3. Implement caching (Redis)

## Monitoring & Alerts

### Setup Application Monitoring

1. **Uptime monitoring**: UptimeRobot, Pingdom
2. **Error tracking**: Sentry
3. **Performance**: New Relic, Datadog
4. **Logs**: ELK Stack, CloudWatch

### Key Metrics to Monitor

- API response times
- Error rates
- Database connection pool
- Memory usage
- CPU usage
- Disk space
- Number of active users

## Rollback Strategy

### Quick Rollback (PM2)

```bash
pm2 list
pm2 describe crm-backend
pm2 restart crm-backend@previous
```

### Docker Rollback

```bash
docker-compose down
git checkout previous-commit
docker-compose up -d --build
```

### Database Rollback

```bash
# Restore from backup
pg_restore -d database_name backup_file.dump
```

## Troubleshooting

### Backend Issues

1. Check logs: `pm2 logs` or `docker logs container-name`
2. Verify environment variables
3. Check database connectivity
4. Review Nginx error logs

### Frontend Issues

1. Check browser console
2. Verify API URL configuration
3. Check CORS settings
4. Clear browser cache

### Database Issues

1. Check Supabase dashboard
2. Verify connection string
3. Check RLS policies
4. Review query performance

## Maintenance

### Regular Tasks

- **Weekly**: Review error logs
- **Monthly**: Update dependencies
- **Quarterly**: Security audit, penetration testing
- **Yearly**: Review and rotate secrets

### Update Process

1. Test updates in staging environment
2. Schedule maintenance window
3. Notify users
4. Create backup
5. Deploy updates
6. Verify functionality
7. Monitor for issues

## Support

For deployment issues:
1. Check logs for error messages
2. Review documentation
3. Verify all environment variables
4. Test individual components

---

**Note**: Always test deployment process in a staging environment before deploying to production!
