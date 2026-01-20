# 📝 PRZYKŁADY PYTAŃ DO AGENTÓW

> **Konkretne przykłady jak formułować pytania do różnych agentów w Cursor IDE.**

## 🎯 Jak używać tego pliku

1. **Zaznacz odpowiednie pliki:**
   - `.ai/agents/[nazwa-agenta].md`
   - `.ai/rules.md`
   - Dokumentację z `doc/` (jeśli dotyczy)

2. **Skopiuj odpowiedni przykład i dostosuj do swojego przypadku**

3. **Wklej w Cursor Chat i wyślij**

---

## 🧱 DATABASE AGENT

### Przykład 1: Tworzenie migracji

**Zaznacz:**
- `.ai/agents/db-agent.md`
- `.ai/rules.md`
- `doc/database-schema.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/db-agent.md.

Przeczytaj doc/database-schema.md i utwórz migrację dla tabeli users.

Pamiętaj:
- Tylko migracja, zero endpointów
- Zero logiki biznesowej
- Zgodnie z schematem z dokumentacji
```

---

### Przykład 2: Dodawanie indeksu

**Zaznacz:**
- `.ai/agents/db-agent.md`
- `.ai/rules.md`
- `doc/database-schema.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/db-agent.md.

Dodaj indeks na pole email w tabeli users zgodnie z doc/database-schema.md.

Pamiętaj:
- Tylko indeks, zero innych zmian
- Zero endpointów
```

---

### Przykład 3: Aktualizacja schematu

**Zaznacz:**
- `.ai/agents/db-agent.md`
- `.ai/rules.md`
- `doc/database-schema.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/db-agent.md.

Przeczytaj doc/database-schema.md i zaktualizuj schemat dodając pole phone_number do tabeli users.

Pamiętaj:
- Tylko migracja schematu
- Zero zmian w kodzie aplikacji
- Zero endpointów
```

---

## 🔐 AUTH & SECURITY AGENT

### Przykład 1: Implementacja JWT

**Zaznacz:**
- `.ai/agents/auth-agent.md`
- `.ai/rules.md`
- `doc/decisions.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/auth-agent.md.

Przeczytaj doc/decisions.md (sekcja Auth) i zaimplementuj JWT utilities:
- generateToken(userId, email)
- verifyToken(token)
- refreshToken(refreshToken)

Pamiętaj:
- Tylko utilities, zero endpointów
- Zero UI
- Zgodnie z decyzjami z dokumentacji
```

---

### Przykład 2: Hash hasła

**Zaznacz:**
- `.ai/agents/auth-agent.md`
- `.ai/rules.md`
- `doc/decisions.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/auth-agent.md.

Zaimplementuj funkcję hashPassword używając bcrypt zgodnie z doc/decisions.md.

Pamiętaj:
- Tylko funkcja hash, zero endpointów
- Minimum 10 rounds
- Zero UI
```

---

### Przykład 3: Auth Middleware

**Zaznacz:**
- `.ai/agents/auth-agent.md`
- `.ai/rules.md`
- `doc/decisions.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/auth-agent.md.

Stwórz auth middleware do sprawdzania JWT tokenów zgodnie z doc/decisions.md.

Pamiętaj:
- Tylko middleware, zero endpointów
- Zero UI
- Użyj istniejących JWT utilities
```

---

## 🌐 API AGENT

### Przykład 1: Endpoint logowania

**Zaznacz:**
- `.ai/agents/api-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`
- Istniejący auth middleware

**Prompt:**
```
Działaj zgodnie z .ai/agents/api-agent.md.

Przeczytaj doc/api-contract.md (endpoint POST /api/auth/login) i zaimplementuj:
- Controller dla logowania
- Walidację inputu (email, password)
- Obsługę błędów zgodnie z kontraktem
- Użyj istniejącego auth middleware i hashPassword

Pamiętaj:
- Tylko endpoint, zero zmian DB
- Zero UI
- Zgodnie z kontraktem API
```

---

### Przykład 2: Endpoint pobierania użytkownika

**Zaznacz:**
- `.ai/agents/api-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`
- Istniejący auth middleware

**Prompt:**
```
Działaj zgodnie z .ai/agents/api-agent.md.

Zaimplementuj GET /api/users/:id zgodnie z doc/api-contract.md:
- Controller z walidacją ID
- Użyj istniejącego auth middleware
- Zwróć dane zgodnie z kontraktem
- Obsługa błędów (404, 401)

Pamiętaj:
- Tylko endpoint, zero zmian DB
- Użyj istniejących modeli DB
- Zero UI
```

---

### Przykład 3: Endpoint aktualizacji użytkownika

**Zaznacz:**
- `.ai/agents/api-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/api-agent.md.

Zaimplementuj PUT /api/users/:id zgodnie z doc/api-contract.md:
- Walidacja inputu (name, email)
- Sprawdzenie uprawnień (tylko właściciel)
- Aktualizacja danych
- Zwróć zaktualizowane dane

Pamiętaj:
- Tylko endpoint, zero zmian w schemacie DB
- Użyj istniejących modeli
- Zero UI
```

---

## 🎨 FRONTEND UI AGENT

### Przykład 1: Formularz logowania

**Zaznacz:**
- `.ai/agents/frontend-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Stwórz formularz logowania zgodny z doc/api-contract.md (POST /api/auth/login):
- Pola: email, password
- Client-side validation
- Obsługa błędów z API
- Loading state
- Redirect po sukcesie

Pamiętaj:
- Tylko frontend, zero zmian w backend
- Użyj tylko endpointu z kontraktu
- Zero własnych endpointów
```

---

### Przykład 2: Lista użytkowników

**Zaznacz:**
- `.ai/agents/frontend-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Stwórz komponent UserList używający GET /api/users zgodnie z doc/api-contract.md:
- Fetch danych z API
- Wyświetlanie listy
- Loading state
- Error handling
- Empty state

Pamiętaj:
- Tylko frontend
- Użyj tylko endpointu z kontraktu
- Zero zmian w backend
```

---

### Przykład 3: Formularz rejestracji

**Zaznacz:**
- `.ai/agents/frontend-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Stwórz formularz rejestracji zgodny z doc/api-contract.md (POST /api/auth/register):
- Pola: email, password, name
- Walidacja (email format, password strength)
- Obsługa błędów
- Success message
- Redirect do logowania

Pamiętaj:
- Tylko frontend
- Zero zmian w backend
- Zgodnie z kontraktem API
```

---

## 🧪 TEST & QA AGENT

### Przykład 1: Testy endpointu logowania

**Zaznacz:**
- `.ai/agents/qa-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`
- Kod endpointu

**Prompt:**
```
Działaj zgodnie z .ai/agents/qa-agent.md.

Przetestuj endpoint POST /api/auth/login zgodnie z doc/api-contract.md:
- Test sukcesu (valid credentials)
- Test błędu (invalid credentials)
- Test walidacji (empty fields)
- Test edge cases (SQL injection attempt)

Pamiętaj:
- Tylko testy, zero implementacji
- Zero zmian w kodzie produkcyjnym
- Raportuj błędy, nie poprawiaj
```

---

### Przykład 2: Testy funkcji hashPassword

**Zaznacz:**
- `.ai/agents/qa-agent.md`
- `.ai/rules.md`
- Kod funkcji hashPassword

**Prompt:**
```
Działaj zgodnie z .ai/agents/qa-agent.md.

Stwórz testy jednostkowe dla funkcji hashPassword:
- Test poprawnego hashowania
- Test weryfikacji hasła
- Test różnych haseł
- Test edge cases (empty string, special characters)

Pamiętaj:
- Tylko testy
- Zero zmian w kodzie produkcyjnym
```

---

### Przykład 3: E2E test flow logowania

**Zaznacz:**
- `.ai/agents/qa-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`
- Frontend i backend

**Prompt:**
```
Działaj zgodnie z .ai/agents/qa-agent.md.

Stwórz E2E test dla flow logowania:
- Otwarcie formularza
- Wypełnienie danych
- Submit
- Sprawdzenie redirect
- Sprawdzenie tokena w storage

Pamiętaj:
- Tylko testy
- Zero implementacji
- Test pełnego flow
```

---

## 🚀 DEVOPS AGENT

### Przykład 1: Dockerfile

**Zaznacz:**
- `.ai/agents/devops-agent.md`
- `.ai/rules.md`
- `doc/decisions.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/devops-agent.md.

Utwórz Dockerfile dla aplikacji zgodnie z doc/decisions.md:
- Multi-stage build
- Minimalny rozmiar obrazu
- Proper layer caching
- Security best practices

Pamiętaj:
- Tylko Dockerfile, zero zmian w kodzie
- Zero decyzji architektonicznych
```

---

### Przykład 2: CI/CD Pipeline

**Zaznacz:**
- `.ai/agents/devops-agent.md`
- `.ai/rules.md`
- `doc/decisions.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/devops-agent.md.

Zaimplementuj GitHub Actions pipeline zgodnie z doc/decisions.md:
- Build
- Test
- Lint
- Deploy do staging

Pamiętaj:
- Tylko pipeline, zero zmian w kodzie
- Zero decyzji technicznych
```

---

## 📚 DOCUMENTATION AGENT

### Przykład 1: Dokumentacja endpointu

**Zaznacz:**
- `.ai/agents/documentation-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`
- Kod endpointu

**Prompt:**
```
Działaj zgodnie z .ai/agents/documentation-agent.md.

Udokumentuj endpoint POST /api/auth/login:
- Opis funkcjonalności
- Przykłady request/response
- Error codes
- Use cases

Pamiętaj:
- Tylko dokumentacja, zero implementacji
- Zgodnie z doc/api-contract.md
```

---

### Przykład 2: JSDoc comments

**Zaznacz:**
- `.ai/agents/documentation-agent.md`
- `.ai/rules.md`
- Kod funkcji

**Prompt:**
```
Działaj zgodnie z .ai/agents/documentation-agent.md.

Dodaj JSDoc comments do funkcji hashPassword:
- Opis funkcji
- Parametry
- Return value
- Przykłady użycia
- Error handling

Pamiętaj:
- Tylko komentarze, zero zmian w kodzie produkcyjnym
```

---

## ⚡ PERFORMANCE AGENT

### Przykład 1: Optymalizacja zapytań

**Zaznacz:**
- `.ai/agents/performance-agent.md`
- `.ai/rules.md`
- Kod z zapytaniami DB

**Prompt:**
```
Działaj zgodnie z .ai/agents/performance-agent.md.

Zoptymalizuj zapytania do bazy danych w endpoint GET /api/users:
- Dodaj brakujące indeksy
- Optymalizuj JOIN queries
- Dodaj query caching jeśli potrzeba

Pamiętaj:
- Tylko optymalizacja, zero nowych feature'ów
- Zero zmian architektury
```

---

### Przykład 2: Caching

**Zaznacz:**
- `.ai/agents/performance-agent.md`
- `.ai/rules.md`
- `doc/architecture.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/performance-agent.md.

Dodaj caching dla endpoint GET /api/users/:id:
- Redis cache
- Cache invalidation
- TTL configuration

Pamiętaj:
- Tylko caching, zero nowych endpointów
- Zgodnie z architekturą
```

---

## 🔒 SECURITY AGENT

### Przykład 1: Security Audit

**Zaznacz:**
- `.ai/agents/security-agent.md`
- `.ai/rules.md`
- Kod do audytu

**Prompt:**
```
Działaj zgodnie z .ai/agents/security-agent.md.

Przeprowadź security audit endpoint POST /api/auth/login:
- Sprawdź SQL injection
- Sprawdź XSS
- Sprawdź CSRF protection
- Sprawdź input validation
- Zgłoś znalezione podatności

Pamiętaj:
- Tylko audit, zero implementacji
- Raportuj, nie poprawiaj
```

---

### Przykład 2: Input Sanitization

**Zaznacz:**
- `.ai/agents/security-agent.md`
- `.ai/rules.md`
- Kod z inputami

**Prompt:**
```
Działaj zgodnie z .ai/agents/security-agent.md.

Dodaj input sanitization do formularza logowania:
- Sanitize email
- Sanitize password
- Validate input format
- Prevent XSS

Pamiętaj:
- Tylko security improvements
- Zero nowych feature'ów
```

---

## 🎯 Wzorce do zapamiętania

### ✅ DOBRY Prompt:

```
Działaj zgodnie z .ai/agents/[nazwa-agenta].md.

Przeczytaj:
- doc/[odpowiednia-dokumentacja].md
- Istniejący kod (jeśli dotyczy)

Zaimplementuj:
[KONKRETNE, SZCZEGÓŁOWE ZADANIE]

Pamiętaj:
- [Zakres odpowiedzialności agenta]
- [Zakazy]
- [Zgodność z dokumentacją]
```

### ❌ ZŁY Prompt:

```
"Zrób system logowania"  // Za szerokie, brak kontekstu
"Popraw błąd"  // Nieprecyzyjne
"Zaimplementuj coś"  // Brak szczegółów
```

---

## 📝 DOC GENERATOR AGENT

### Przykład 1: Generowanie API Contract

**Zaznacz:**
- `.ai/agents/doc-generator-agent.md`
- `.ai/rules.md`
- `doc/HowToDoc.md`
- Endpointy do udokumentowania

**Prompt:**
```
Działaj zgodnie z .ai/agents/doc-generator-agent.md.

Wygeneruj doc/api-contract.md na podstawie endpointów w backend/src/routes/auth.js.

Format zgodny z doc/HowToDoc.md sekcja API Contract.

Pamiętaj:
- Tylko dokumentacja
- Zero implementacji
- Zgodnie z formatem
```

---

### Przykład 2: Aktualizacja Database Schema

**Zaznacz:**
- `.ai/agents/doc-generator-agent.md`
- `.ai/rules.md`
- `doc/HowToDoc.md`
- Migracje do udokumentowania

**Prompt:**
```
Działaj zgodnie z .ai/agents/doc-generator-agent.md.

Zaktualizuj doc/database-schema.md na podstawie migracji w backend/migrations/.

Format zgodny z doc/HowToDoc.md sekcja Database Schema.

Pamiętaj:
- Tylko dokumentacja
- Zero zmian w kodzie
```

---

### Przykład 3: Weryfikacja kompletności

**Zaznacz:**
- `.ai/agents/doc-generator-agent.md`
- `.ai/rules.md`
- `doc/api-contract.md`
- Kod endpointów

**Prompt:**
```
Działaj zgodnie z .ai/agents/doc-generator-agent.md.

Sprawdź czy wszystkie endpointy z backend/src/routes/ są udokumentowane w doc/api-contract.md.

Zgłoś:
- Brakujące endpointy
- Niezgodności między kodem a dokumentacją
- Przestarzałe wpisy w dokumentacji
```

---

## 📌 Checklist przed wysłaniem promptu

- [ ] Zaznaczyłem odpowiedniego agenta z `.ai/agents/`
- [ ] Zaznaczyłem `.ai/rules.md`
- [ ] Zaznaczyłem odpowiednią dokumentację z `doc/`
- [ ] Zaznaczyłem szablony z `.cursorrules/` (jeśli używasz)
- [ ] Prompt jest konkretny i szczegółowy
- [ ] Wskazałem konkretne pliki do modyfikacji
- [ ] Uwzględniłem zakazy agenta
- [ ] Odwołuję się do dokumentacji (SSOT)

---

**💡 Wskazówka:** Im bardziej szczegółowy prompt, tym lepsze wyniki!

