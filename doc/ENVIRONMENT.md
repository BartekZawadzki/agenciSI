# 🌍 ENVIRONMENT CONFIGURATION

> **Single Source of Truth dla konfiguracji środowisk (Development, Staging, Production).**

## 📋 Informacje ogólne

### Środowiska

- **Development** - lokalne środowisko deweloperskie
- **Staging** - środowisko testowe przed produkcją
- **Production** - środowisko produkcyjne

---

## 🔧 Development Environment

### Wymagania

- **Node.js:** [Wersja, np. 20.11.1]
- **Database:** [PostgreSQL 15.0 / MongoDB 7.0 / etc.]
- **Redis:** [Wersja, jeśli używane]
- **Docker:** [Wersja, jeśli używane]

### Konfiguracja

#### Environment Variables

```bash
# .env.development
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/myapp_dev
REDIS_URL=redis://localhost:6379
JWT_SECRET=dev-secret-key-change-in-production
JWT_EXPIRATION=15m
REFRESH_TOKEN_EXPIRATION=7d
LOG_LEVEL=debug
```

#### Lokalne uruchomienie

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend
cd frontend
npm install
npm run dev

# Database
docker-compose up -d postgres
npm run migrate:dev
```

### Narzędzia deweloperskie

- **Hot reload:** ✅ Włączony
- **Debug mode:** ✅ Włączony
- **Mock data:** ✅ Dostępne
- **Test database:** ✅ Automatycznie tworzona

---

## 🧪 Staging Environment

### Wymagania

- **Infrastructure:** [AWS / Azure / GCP / etc.]
- **Database:** Managed database service
- **CDN:** [Jeśli używane]
- **Monitoring:** [Narzędzia monitoringu]

### Konfiguracja

#### Environment Variables

```bash
# .env.staging
NODE_ENV=staging
PORT=3000
DATABASE_URL=postgresql://staging-db.example.com:5432/myapp_staging
REDIS_URL=redis://staging-redis.example.com:6379
JWT_SECRET=[SECRET_FROM_KEY_MANAGER]
JWT_EXPIRATION=15m
REFRESH_TOKEN_EXPIRATION=7d
LOG_LEVEL=info
SENTRY_DSN=[SENTRY_DSN]
```

#### Deployment

```bash
# Automated via CI/CD
git push origin staging
# GitHub Actions / GitLab CI deploys automatically
```

### Charakterystyka

- **Data:** Kopie produkcyjne (anonymized)
- **Performance:** Podobne do produkcji
- **Monitoring:** ✅ Włączony
- **Error tracking:** ✅ Włączony

---

## 🚀 Production Environment

### Wymagania

- **Infrastructure:** [AWS / Azure / GCP / etc.]
- **Database:** Managed database service (High Availability)
- **CDN:** ✅ Wymagane
- **Monitoring:** ✅ Wymagane
- **Backup:** ✅ Automatyczne

### Konfiguracja

#### Environment Variables

```bash
# .env.production
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://prod-db.example.com:5432/myapp_prod
REDIS_URL=redis://prod-redis.example.com:6379
JWT_SECRET=[SECRET_FROM_KEY_MANAGER]
JWT_EXPIRATION=15m
REFRESH_TOKEN_EXPIRATION=7d
LOG_LEVEL=warn
SENTRY_DSN=[SENTRY_DSN]
CDN_URL=https://cdn.example.com
```

#### Security

- **HTTPS:** ✅ Wymagane
- **Secrets:** Zarządzane przez Key Manager
- **Rate limiting:** ✅ Włączone
- **CORS:** Tylko whitelisted domains

### Charakterystyka

- **Data:** Produkcyjne dane
- **Performance:** Zoptymalizowane
- **Monitoring:** ✅ 24/7
- **Backup:** ✅ Automatyczne (codziennie)
- **Disaster Recovery:** ✅ Skonfigurowane

---

## 🔐 Secrets Management

### Development

- **Lokalne pliki `.env`** (nie commituj do Git!)
- **`.env.example`** w repo (bez wartości)

### Staging/Production

- **AWS Secrets Manager** / **Azure Key Vault** / **GCP Secret Manager**
- **Nie przechowuj secrets w kodzie!**

### Przykład `.env.example`

```bash
# .env.example
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/myapp_dev
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret-key-here
JWT_EXPIRATION=15m
REFRESH_TOKEN_EXPIRATION=7d
LOG_LEVEL=debug
```

---

## 📊 Porównanie środowisk

| Feature | Development | Staging | Production |
|---------|-------------|---------|------------|
| **Hot reload** | ✅ | ❌ | ❌ |
| **Debug mode** | ✅ | ❌ | ❌ |
| **Mock data** | ✅ | ❌ | ❌ |
| **Error tracking** | ❌ | ✅ | ✅ |
| **Monitoring** | ❌ | ✅ | ✅ |
| **Backup** | ❌ | ✅ | ✅ |
| **HTTPS** | ❌ | ✅ | ✅ |
| **Rate limiting** | ❌ | ✅ | ✅ |
| **CDN** | ❌ | ✅ | ✅ |

---

## 🔄 Historia zmian

| Data | Wersja | Zmiana | Autor |
|------|--------|--------|-------|
| [Data] | 1.0 | Initial version | [Autor] |

---

**⚠️ WAŻNE:** Ten plik jest Single Source of Truth dla konfiguracji środowisk.  
Wszystkie zmiany w konfiguracji muszą być tutaj udokumentowane.

