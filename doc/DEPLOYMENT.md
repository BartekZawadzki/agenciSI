# 🚀 DEPLOYMENT GUIDE

> **Single Source of Truth dla procesu deploymentu aplikacji.**

## 📋 Informacje ogólne

### Strategia deploymentu

- **Development:** Manual (lokalnie)
- **Staging:** Automated (CI/CD)
- **Production:** Automated (CI/CD) z manual approval

### Environments

Zobacz [`doc/ENVIRONMENT.md`](ENVIRONMENT.md) dla szczegółów konfiguracji środowisk.

---

## 🔄 Deployment Process

### Development Deployment

**Lokalne uruchomienie:**

```bash
# 1. Clone repository
git clone <repo-url>
cd project

# 2. Install dependencies
npm install

# 3. Setup environment
cp .env.example .env
# Edit .env with your local config

# 4. Setup database
docker-compose up -d postgres
npm run migrate:dev
npm run seed:dev

# 5. Start application
npm run dev
```

---

### Staging Deployment

**Automated via CI/CD:**

```bash
# 1. Push to staging branch
git checkout staging
git merge develop
git push origin staging

# 2. CI/CD automatically:
# - Runs tests
# - Builds application
# - Deploys to staging
# - Runs smoke tests
```

**Manual deployment (jeśli potrzeba):**

```bash
# 1. Build
npm run build

# 2. Run tests
npm test

# 3. Deploy
npm run deploy:staging
```

---

### Production Deployment

**Automated via CI/CD z manual approval:**

```bash
# 1. Create release branch
git checkout -b release/v1.0.0
git push origin release/v1.0.0

# 2. CI/CD:
# - Runs full test suite
# - Builds production bundle
# - Waits for manual approval
# - Deploys to production
# - Runs health checks
```

**Rollback procedure:**

```bash
# 1. Identify previous version
git log --oneline

# 2. Rollback
git checkout <previous-commit>
npm run deploy:production

# Or use CI/CD rollback button
```

---

## 🐳 Docker Deployment

### Build Image

```bash
# Build
docker build -t myapp:latest .

# Tag for registry
docker tag myapp:latest registry.example.com/myapp:v1.0.0

# Push
docker push registry.example.com/myapp:v1.0.0
```

### Run Container

```bash
# Development
docker-compose up -d

# Production
docker run -d \
  --name myapp \
  -p 3000:3000 \
  --env-file .env.production \
  myapp:latest
```

---

## ☸️ Kubernetes Deployment

### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: registry.example.com/myapp:v1.0.0
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: myapp-secrets
              key: database-url
```

### Deploy

```bash
# Apply
kubectl apply -f k8s/deployment.yaml

# Check status
kubectl get deployments
kubectl get pods

# Rollout update
kubectl rollout restart deployment/myapp

# Rollback
kubectl rollout undo deployment/myapp
```

---

## 🔍 Health Checks

### Application Health Endpoint

```javascript
// GET /health
{
  "status": "healthy",
  "timestamp": "2024-01-20T10:00:00Z",
  "version": "1.0.0",
  "database": "connected",
  "redis": "connected"
}
```

### Pre-deployment Checks

- [ ] All tests passing
- [ ] Build successful
- [ ] No security vulnerabilities
- [ ] Database migrations ready
- [ ] Environment variables configured
- [ ] Secrets in Key Manager

### Post-deployment Checks

- [ ] Health endpoint responding
- [ ] Database connected
- [ ] Redis connected
- [ ] API endpoints working
- [ ] Frontend accessible
- [ ] Monitoring active
- [ ] Error tracking active

---

## 📊 Deployment Checklist

### Before Deployment

- [ ] Code reviewed and approved
- [ ] All tests passing
- [ ] Documentation updated
- [ ] Database migrations tested
- [ ] Environment variables configured
- [ ] Secrets in Key Manager
- [ ] Backup current version
- [ ] Rollback plan ready

### During Deployment

- [ ] Monitor deployment logs
- [ ] Check health endpoints
- [ ] Verify database migrations
- [ ] Test critical endpoints
- [ ] Check error logs

### After Deployment

- [ ] Verify application is running
- [ ] Run smoke tests
- [ ] Check monitoring dashboards
- [ ] Verify error tracking
- [ ] Test critical user flows
- [ ] Monitor for 15-30 minutes

---

## 🚨 Rollback Procedure

### Automatic Rollback

CI/CD automatycznie rollbackuje jeśli:
- Health checks fail
- Smoke tests fail
- Error rate > threshold

### Manual Rollback

```bash
# 1. Identify previous version
git log --oneline

# 2. Rollback code
git checkout <previous-commit>
git push origin main --force

# 3. Rollback database (if needed)
npm run migrate:rollback

# 4. Redeploy
npm run deploy:production
```

### Database Rollback

```bash
# Check migration status
npm run migrate:status

# Rollback last migration
npm run migrate:down

# Rollback to specific version
npm run migrate:down -- --to <version>
```

---

## 📈 Monitoring

### Metrics to Monitor

- **Application:** CPU, Memory, Response time
- **Database:** Connection pool, Query time
- **API:** Request rate, Error rate, Latency
- **Frontend:** Page load time, Error rate

### Alerts

- **Critical:** Application down, Database down
- **Warning:** High error rate, High latency
- **Info:** Deployment started, Deployment completed

---

## 🔄 Historia zmian

| Data | Wersja | Zmiana | Autor |
|------|--------|--------|-------|
| [Data] | 1.0 | Initial version | [Autor] |

---

**⚠️ WAŻNE:** Ten plik jest Single Source of Truth dla procesu deploymentu.  
Wszystkie zmiany w procesie deploymentu muszą być tutaj udokumentowane.

