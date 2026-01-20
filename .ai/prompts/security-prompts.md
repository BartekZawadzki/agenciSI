# 🔒 PROMPTY DLA SECURITY AGENT

> **Gotowe prompty do użycia z Security Agent**

## 📋 Jak używać

1. Zaznacz pliki:
   - `.ai/agents/security-agent.md`
   - `.ai/rules.md`
   - `doc/SECURITY.md`
   - `doc/decisions.md`

2. Skopiuj odpowiedni prompt i dostosuj

3. Wklej w Cursor Chat

---

## 🔹 Security Audit

### Prompt 1: Security audit endpointu

```
Działaj zgodnie z .ai/agents/security-agent.md.

Przeprowadź security audit endpoint POST /api/[ENDPOINT] zgodnie z doc/SECURITY.md:
- Sprawdź SQL injection
- Sprawdź XSS
- Sprawdź CSRF protection
- Sprawdź input validation
- Sprawdź authentication/authorization
- Zgłoś znalezione podatności

Pamiętaj:
- Tylko audit, zero implementacji
- Raportuj, nie poprawiaj
- Zgodnie z doc/SECURITY.md
```

### Prompt 2: Security audit komponentu

```
Działaj zgodnie z .ai/agents/security-agent.md.

Przeprowadź security audit komponentu [NAZWA] zgodnie z doc/SECURITY.md:
- Sprawdź XSS protection
- Sprawdź input sanitization
- Sprawdź CSRF tokens
- Sprawdź secure storage
- Zgłoś podatności

Pamiętaj:
- Tylko audit
- Zero implementacji
```

---

## 🔹 Security Implementation

### Prompt 3: Input sanitization

```
Działaj zgodnie z .ai/agents/security-agent.md.

Dodaj input sanitization do [KOMPONENT/ENDPOINT] zgodnie z doc/SECURITY.md:
- Sanitize user input
- Validate input format
- Prevent XSS
- Prevent SQL injection

Pamiętaj:
- Tylko security improvements
- Zero nowych feature'ów
- Zgodnie z doc/SECURITY.md
```

### Prompt 4: Security headers

```
Działaj zgodnie z .ai/agents/security-agent.md.

Dodaj security headers do aplikacji zgodnie z doc/SECURITY.md:
- X-Content-Type-Options
- X-Frame-Options
- X-XSS-Protection
- Strict-Transport-Security
- Content-Security-Policy

Pamiętaj:
- Tylko security headers
- Zero innych zmian
- Zgodnie z dokumentacją
```

---

## 🔹 OWASP Top 10

### Prompt 5: OWASP compliance check

```
Działaj zgodnie z .ai/agents/security-agent.md.

Sprawdź zgodność aplikacji z OWASP Top 10 zgodnie z doc/SECURITY.md:
- A01: Broken Access Control
- A02: Cryptographic Failures
- A03: Injection
- A04: Insecure Design
- A05: Security Misconfiguration
- A06: Vulnerable Components
- A07: Authentication Failures
- A08: Software and Data Integrity
- A09: Security Logging Failures
- A10: Server-Side Request Forgery

Zgłoś wszystkie niezgodności.

Pamiętaj:
- Tylko audit
- Zero implementacji
- Szczegółowy raport
```

---

## 📌 Template uniwersalny

```
Działaj zgodnie z .ai/agents/security-agent.md.

Przeczytaj:
- doc/SECURITY.md
- doc/decisions.md (sekcja Security)
- Kod do audytu: [PLIKI]

Zaimplementuj security:
[TUTAJ KONKRETNY KOD/ENDPOINT]

Pamiętaj:
- Tylko security improvements
- Zero nowych feature'ów
- Zero zmian w logice biznesowej
```

