# 🧪 TESTING STRATEGY

> **Single Source of Truth dla strategii testowania aplikacji.**

## 📋 Informacje ogólne

### Poziomy testowania

1. **Unit Tests** - testy jednostkowe
2. **Integration Tests** - testy integracyjne
3. **E2E Tests** - testy end-to-end
4. **Performance Tests** - testy wydajnościowe
5. **Security Tests** - testy bezpieczeństwa

### Coverage Requirements

- **Critical paths:** 100% coverage
- **Business logic:** 80%+ coverage
- **Overall:** 70%+ coverage

---

## 🔬 Unit Tests

### Framework

- **Backend:** [Jest / Vitest / Mocha]
- **Frontend:** [Jest / Vitest]

### Struktura

```
tests/
├── unit/
│   ├── backend/
│   │   ├── services/
│   │   ├── utils/
│   │   └── models/
│   └── frontend/
│       ├── components/
│       ├── hooks/
│       └── utils/
```

### Przykład

```javascript
// tests/unit/backend/services/authService.test.js
describe('AuthService', () => {
  describe('hashPassword', () => {
    it('should hash password correctly', async () => {
      const password = 'password123';
      const hash = await authService.hashPassword(password);
      expect(hash).not.toBe(password);
      expect(hash).toHaveLength(60); // bcrypt hash length
    });
  });
});
```

### Best Practices

- Testuj jedną rzecz na raz
- Używaj mocks dla zależności
- Testuj edge cases
- Testuj error handling

---

## 🔗 Integration Tests

### Framework

- **Backend:** [Jest / Supertest]
- **Frontend:** [Jest / React Testing Library]

### Struktura

```
tests/
├── integration/
│   ├── api/
│   │   ├── auth.test.js
│   │   └── users.test.js
│   └── database/
│       └── migrations.test.js
```

### Przykład

```javascript
// tests/integration/api/auth.test.js
describe('POST /api/auth/login', () => {
  it('should login user and return token', async () => {
    const response = await request(app)
      .post('/api/auth/login')
      .send({
        email: 'user@example.com',
        password: 'password123'
      });
    
    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty('token');
    expect(response.body).toHaveProperty('user');
  });
});
```

### Best Practices

- Używaj test database
- Cleanup po testach
- Testuj pełne flow
- Testuj error scenarios

---

## 🎭 E2E Tests

### Framework

- **Tool:** [Playwright / Cypress / Selenium]

### Struktura

```
tests/
├── e2e/
│   ├── auth/
│   │   └── login.spec.js
│   ├── users/
│   │   └── profile.spec.js
│   └── payments/
│       └── checkout.spec.js
```

### Przykład

```javascript
// tests/e2e/auth/login.spec.js
describe('Login Flow', () => {
  it('should login user and redirect to dashboard', async () => {
    await page.goto('http://localhost:3000/login');
    await page.fill('#email', 'user@example.com');
    await page.fill('#password', 'password123');
    await page.click('button[type="submit"]');
    await page.waitForURL('**/dashboard');
    expect(page.url()).toContain('/dashboard');
  });
});
```

### Best Practices

- Testuj critical user flows
- Używaj page object pattern
- Testuj na różnych przeglądarkach
- Testuj responsive design

---

## ⚡ Performance Tests

### Framework

- **Tool:** [k6 / JMeter / Artillery]

### Przykład

```javascript
// tests/performance/api-load.test.js
import http from 'k6/http';
import { check } from 'k6';

export let options = {
  stages: [
    { duration: '30s', target: 100 },
    { duration: '1m', target: 200 },
    { duration: '30s', target: 0 },
  ],
};

export default function () {
  let response = http.get('https://api.example.com/api/users');
  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
}
```

### Metrics

- **Response time:** < 500ms (p95)
- **Throughput:** > 1000 req/s
- **Error rate:** < 0.1%

---

## 🔒 Security Tests

### Framework

- **Tool:** [OWASP ZAP / Burp Suite]

### Test Cases

- SQL Injection
- XSS (Cross-Site Scripting)
- CSRF (Cross-Site Request Forgery)
- Authentication bypass
- Authorization flaws
- Input validation

### Przykład

```javascript
// tests/security/sql-injection.test.js
describe('SQL Injection Protection', () => {
  it('should prevent SQL injection in login', async () => {
    const response = await request(app)
      .post('/api/auth/login')
      .send({
        email: "admin' OR '1'='1",
        password: 'anything'
      });
    
    expect(response.status).toBe(401);
    expect(response.body.error).toBe('Invalid credentials');
  });
});
```

---

## 📊 Test Coverage

### Tools

- **Backend:** [Istanbul / c8]
- **Frontend:** [Istanbul / c8]

### Commands

```bash
# Run tests with coverage
npm run test:coverage

# Coverage report
npm run test:coverage:report
```

### Requirements

- **Critical paths:** 100%
- **Business logic:** 80%+
- **Overall:** 70%+

---

## 🔄 Test Execution

### Local Development

```bash
# Unit tests
npm run test:unit

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# All tests
npm test
```

### CI/CD

```yaml
# .github/workflows/test.yml
- name: Run tests
  run: |
    npm run test:unit
    npm run test:integration
    npm run test:coverage
```

---

## 📋 Testing Checklist

### Before Commit

- [ ] Unit tests passing
- [ ] Integration tests passing
- [ ] No new warnings
- [ ] Coverage maintained

### Before Merge

- [ ] All tests passing
- [ ] Coverage requirements met
- [ ] E2E tests passing (if applicable)
- [ ] Security tests passing

### Before Release

- [ ] Full test suite passing
- [ ] Performance tests passing
- [ ] Security audit passed
- [ ] Manual testing completed

---

## 🔄 Historia zmian

| Data | Wersja | Zmiana | Autor |
|------|--------|--------|-------|
| [Data] | 1.0 | Initial version | [Autor] |

---

**⚠️ WAŻNE:** Ten plik jest Single Source of Truth dla strategii testowania.  
Wszystkie zmiany w strategii testowania muszą być tutaj udokumentowane.

