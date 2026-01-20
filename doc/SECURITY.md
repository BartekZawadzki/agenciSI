# 🔒 SECURITY POLICY

> **Single Source of Truth dla polityki bezpieczeństwa i best practices.**

## 📋 Informacje ogólne

### Security Standards

- **OWASP Top 10** compliance
- **GDPR** compliance (jeśli dotyczy)
- **ISO 27001** best practices (jeśli dotyczy)

---

## 🔐 Authentication & Authorization

### Authentication

- **Mechanizm:** JWT (zobacz `doc/decisions.md`)
- **Token expiration:** 15 minut
- **Refresh token:** 7 dni
- **Password requirements:**
  - Minimum 8 znaków
  - Co najmniej 1 wielka litera
  - Co najmniej 1 mała litera
  - Co najmniej 1 cyfra

### Authorization

- **RBAC:** Role-Based Access Control
- **Permissions:** Granularne uprawnienia
- **Resource ownership:** Weryfikacja własności zasobów

---

## 🛡️ Security Best Practices

### Input Validation

- ✅ Wszystkie inputy są walidowane
- ✅ Server-side validation (nie tylko client-side)
- ✅ Sanitization przed zapisem do DB
- ✅ Type checking

### Output Encoding

- ✅ XSS protection
- ✅ HTML encoding
- ✅ JSON encoding
- ✅ SQL parameterized queries

### Secrets Management

- ✅ Secrets w Key Manager (nie w kodzie)
- ✅ Environment variables dla config
- ✅ Rotation secrets regularnie
- ✅ `.env` w `.gitignore`

---

## 🔒 Security Headers

### Required Headers

```javascript
// Security headers middleware
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Strict-Transport-Security', 'max-age=31536000');
  res.setHeader('Content-Security-Policy', "default-src 'self'");
  next();
});
```

---

## 🚨 Security Vulnerabilities

### Common Vulnerabilities

#### SQL Injection

**Prevention:**
- Parameterized queries
- ORM with built-in protection
- Input validation

**Example:**
```javascript
// ❌ BAD
const query = `SELECT * FROM users WHERE email = '${email}'`;

// ✅ GOOD
const query = 'SELECT * FROM users WHERE email = $1';
await db.query(query, [email]);
```

#### XSS (Cross-Site Scripting)

**Prevention:**
- Output encoding
- Content Security Policy
- Input sanitization

**Example:**
```javascript
// ❌ BAD
res.send(`<div>${userInput}</div>`);

// ✅ GOOD
res.send(`<div>${escapeHtml(userInput)}</div>`);
```

#### CSRF (Cross-Site Request Forgery)

**Prevention:**
- CSRF tokens
- SameSite cookies
- Origin validation

**Example:**
```javascript
// ✅ GOOD
app.use(csrf({ cookie: true }));
```

---

## 🔍 Security Audit

### Regular Audits

- **Automated:** Przed każdym commitem (Security Auditor Agent)
- **Manual:** Co miesiąc
- **External:** Co kwartał

### Tools

- **Static Analysis:** [SonarQube / Snyk]
- **Dependency Scanning:** [npm audit / Snyk]
- **Penetration Testing:** [OWASP ZAP / Burp Suite]

---

## 📊 Security Checklist

### Development

- [ ] Input validation implemented
- [ ] Output encoding implemented
- [ ] Parameterized queries used
- [ ] Secrets not in code
- [ ] Security headers configured
- [ ] HTTPS enforced (production)

### Before Commit

- [ ] Security Auditor Agent passed
- [ ] No secrets in code
- [ ] Dependencies updated
- [ ] No known vulnerabilities

### Before Release

- [ ] Security audit completed
- [ ] Penetration testing passed
- [ ] Security headers verified
- [ ] Secrets rotated (if needed)

---

## 🚨 Incident Response

### Security Incident Procedure

1. **Identify** - Zidentyfikuj incydent
2. **Contain** - Ogranicz szkody
3. **Eradicate** - Usuń przyczynę
4. **Recover** - Przywróć system
5. **Document** - Udokumentuj incydent
6. **Review** - Przeprowadź review

### Contact

- **Security Team:** security@example.com
- **Emergency:** [Phone number]

---

## 🔄 Security Updates

### Dependency Updates

```bash
# Check for vulnerabilities
npm audit

# Fix vulnerabilities
npm audit fix

# Update dependencies
npm update
```

### Regular Reviews

- **Dependencies:** Co tydzień
- **Security patches:** Natychmiast
- **Policy review:** Co kwartał

---

## 📋 Compliance

### GDPR (jeśli dotyczy)

- ✅ Right to access
- ✅ Right to erasure
- ✅ Data portability
- ✅ Privacy by design

### OWASP Top 10

- ✅ A01: Broken Access Control
- ✅ A02: Cryptographic Failures
- ✅ A03: Injection
- ✅ A04: Insecure Design
- ✅ A05: Security Misconfiguration
- ✅ A06: Vulnerable Components
- ✅ A07: Authentication Failures
- ✅ A08: Software and Data Integrity
- ✅ A09: Security Logging Failures
- ✅ A10: Server-Side Request Forgery

---

## 🔄 Historia zmian

| Data | Wersja | Zmiana | Autor |
|------|--------|--------|-------|
| [Data] | 1.0 | Initial version | [Autor] |

---

**⚠️ WAŻNE:** Ten plik jest Single Source of Truth dla polityki bezpieczeństwa.  
Wszystkie zmiany w polityce bezpieczeństwa muszą być tutaj udokumentowane.

