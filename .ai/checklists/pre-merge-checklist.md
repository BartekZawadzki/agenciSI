# ✅ CHECKLIST PRZED MERGE

> **Checklista do wypełnienia przed merge do main**

## 📋 Code Quality

### Zgodność z kontraktami
- [ ] API zgodne z `doc/api-contract.md`
- [ ] Database schema zgodne z `doc/database-schema.md`
- [ ] Architecture zgodna z `doc/architecture.md`

### Nowe byty
- [ ] Brak nowych bytów bez zgody architekta
- [ ] Wszystkie nowe pliki są uzasadnione
- [ ] Brak duplikacji kodu

### Architektura
- [ ] Brak zmian architektury bez dokumentacji
- [ ] Wszystkie zmiany architektoniczne w `doc/architecture.md`
- [ ] Wszystkie decyzje w `doc/decisions.md`

---

## 🧪 Testing

### Testy
- [ ] Wszystkie testy przechodzą (zgodnie z `doc/TESTING.md`)
- [ ] Coverage requirements spełnione
- [ ] Testy jednostkowe dodane
- [ ] Testy integracyjne dodane (jeśli dotyczy)
- [ ] E2E testy dodane (jeśli dotyczy)

### QA
- [ ] QA Agent zatwierdził
- [ ] Wszystkie znalezione błędy naprawione
- [ ] Edge cases przetestowane

---

## 🔒 Security

### Security Audit
- [ ] Security Auditor Agent passed (zgodnie z `doc/SECURITY.md`)
- [ ] Brak znanych podatności
- [ ] Input validation zaimplementowane
- [ ] Output encoding zaimplementowane
- [ ] Security headers skonfigurowane

### OWASP Top 10
- [ ] A01: Broken Access Control - sprawdzone
- [ ] A02: Cryptographic Failures - sprawdzone
- [ ] A03: Injection - sprawdzone
- [ ] A04: Insecure Design - sprawdzone
- [ ] A05: Security Misconfiguration - sprawdzone
- [ ] A06: Vulnerable Components - sprawdzone
- [ ] A07: Authentication Failures - sprawdzone
- [ ] A08: Software and Data Integrity - sprawdzone
- [ ] A09: Security Logging Failures - sprawdzone
- [ ] A10: Server-Side Request Forgery - sprawdzone

---

## 📚 Documentation

### Aktualizacja dokumentacji
- [ ] `doc/CHANGELOG.md` zaktualizowany (po merge)
- [ ] `doc/api-contract.md` zaktualizowany (jeśli zmieniono API)
- [ ] `doc/database-schema.md` zaktualizowany (jeśli zmieniono DB)
- [ ] `doc/architecture.md` zaktualizowany (jeśli zmieniono architekturę)
- [ ] README.md zaktualizowany (jeśli potrzeba)

### Code Comments
- [ ] Kompleksowe funkcje udokumentowane
- [ ] JSDoc/TypeDoc comments dodane (jeśli dotyczy)
- [ ] Inline comments dla złożonej logiki

---

## 🔄 Commits

### Commit Messages
- [ ] Commit messages są opisowe
- [ ] Używają odpowiednich prefixów (feat, fix, etc.)
- [ ] Odwołują się do ticketów/issues (jeśli dotyczy)

### Commit History
- [ ] Commity są logicznie pogrupowane
- [ ] Brak commitów z debug code
- [ ] Brak commitów z komentarzami TODO/FIXME

---

## 🚀 Deployment

### Environment
- [ ] `doc/ENVIRONMENT.md` zaktualizowany (jeśli dotyczy)
- [ ] Environment variables skonfigurowane
- [ ] Secrets w Key Manager (nie w kodzie)

### Deployment
- [ ] `doc/DEPLOYMENT.md` zaktualizowany (jeśli dotyczy)
- [ ] Deployment procedure przetestowany (staging)
- [ ] Rollback plan gotowy

---

## ✅ Final Check

- [ ] Wszystkie checkpoints spełnione
- [ ] Code review wykonany
- [ ] Wszystkie błędy naprawione
- [ ] Dokumentacja aktualna
- [ ] Gotowy do merge

---

## 🚨 Jeśli czegoś brakuje

**NIE MERGUJ!**

1. Napraw wszystkie problemy
2. Przetestuj ponownie
3. Zaktualizuj dokumentację
4. Dopiero potem merge

---

**Pamiętaj:** Jakość przed szybkością!

