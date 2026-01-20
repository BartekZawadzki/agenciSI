# 🔒 SECURITY CHECKLIST

> **Checklista bezpieczeństwa do użycia przed każdym commitem i release**

## 🔐 Authentication & Authorization

### Authentication
- [ ] Secure password storage (bcrypt/argon2, nie plain text)
- [ ] Password requirements enforced (min length, complexity)
- [ ] JWT tokens z expiration time
- [ ] Refresh tokens z rotation
- [ ] Session management secure

### Authorization
- [ ] Role-based access control (RBAC) zaimplementowany
- [ ] Permission checks przed każdym działaniem
- [ ] Resource ownership verification
- [ ] No privilege escalation possible

---

## 🛡️ Input Validation

### Server-side Validation
- [ ] Wszystkie inputy walidowane po stronie serwera
- [ ] Type checking
- [ ] Format validation (email, phone, etc.)
- [ ] Length validation
- [ ] Range validation

### Sanitization
- [ ] Input sanitization przed zapisem
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (output encoding)
- [ ] Command injection prevention

---

## 🔒 Output Encoding

### XSS Protection
- [ ] HTML encoding dla user-generated content
- [ ] JavaScript encoding dla dynamic scripts
- [ ] URL encoding dla URLs
- [ ] Content Security Policy (CSP) skonfigurowany

### Data Exposure
- [ ] Sensitive data nie w logach
- [ ] Error messages nie ujawniają system info
- [ ] Stack traces tylko w development

---

## 🌐 Security Headers

### Required Headers
- [ ] X-Content-Type-Options: nosniff
- [ ] X-Frame-Options: DENY
- [ ] X-XSS-Protection: 1; mode=block
- [ ] Strict-Transport-Security (HSTS)
- [ ] Content-Security-Policy
- [ ] Referrer-Policy

---

## 🔐 Secrets Management

### Secrets Storage
- [ ] Secrets w Key Manager (nie w kodzie)
- [ ] `.env` w `.gitignore`
- [ ] `.env.example` w repo (bez wartości)
- [ ] Secrets rotation plan

### Environment Variables
- [ ] Environment variables dla config (nie secrets)
- [ ] Default values bezpieczne
- [ ] Production secrets różne od dev

---

## 🚨 Error Handling

### Error Messages
- [ ] Error messages nie ujawniają system info
- [ ] Generic messages dla użytkowników
- [ ] Detailed errors tylko w logs
- [ ] No stack traces w production

### Logging
- [ ] Security events logowane
- [ ] Failed login attempts logowane
- [ ] Unauthorized access attempts logowane
- [ ] No sensitive data w logach

---

## 🔍 OWASP Top 10

### A01: Broken Access Control
- [ ] Access control zaimplementowany
- [ ] Resource ownership verified
- [ ] No direct object references
- [ ] Role checks przed każdym działaniem

### A02: Cryptographic Failures
- [ ] Sensitive data encrypted
- [ ] Strong encryption algorithms
- [ ] Keys securely managed
- [ ] No deprecated algorithms

### A03: Injection
- [ ] SQL injection prevention
- [ ] NoSQL injection prevention
- [ ] Command injection prevention
- [ ] Parameterized queries everywhere

### A04: Insecure Design
- [ ] Security by design
- [ ] Threat modeling wykonany
- [ ] Security requirements zdefiniowane
- [ ] Secure defaults

### A05: Security Misconfiguration
- [ ] Default passwords changed
- [ ] Unnecessary features disabled
- [ ] Error handling configured
- [ ] Security headers set

### A06: Vulnerable Components
- [ ] Dependencies updated
- [ ] No known vulnerabilities
- [ ] Regular dependency scanning
- [ ] Patch management process

### A07: Authentication Failures
- [ ] Strong password policy
- [ ] Multi-factor authentication (jeśli wymagane)
- [ ] Account lockout after failed attempts
- [ ] Secure session management

### A08: Software and Data Integrity
- [ ] Code signing
- [ ] Dependency verification
- [ ] CI/CD pipeline secure
- [ ] No untrusted sources

### A09: Security Logging Failures
- [ ] Security events logged
- [ ] Log monitoring active
- [ ] Alerting configured
- [ ] Log retention policy

### A10: Server-Side Request Forgery
- [ ] URL validation
- [ ] Whitelist for external requests
- [ ] Network segmentation
- [ ] No user-controlled URLs

---

## 🔄 Regular Security Tasks

### Before Each Commit
- [ ] Security Auditor Agent passed
- [ ] No secrets in code
- [ ] Input validation checked
- [ ] Output encoding checked

### Before Each Release
- [ ] Full security audit
- [ ] Dependency vulnerability scan
- [ ] Penetration testing (jeśli wymagane)
- [ ] Security headers verified

### Regular Maintenance
- [ ] Dependencies updated monthly
- [ ] Security patches applied immediately
- [ ] Security audit quarterly
- [ ] Incident response plan reviewed

---

## 📋 Security Documentation

- [ ] `doc/SECURITY.md` zaktualizowany
- [ ] Security incidents documented
- [ ] Security procedures documented
- [ ] Incident response plan ready

---

**Pamiętaj:** Security is not optional!

