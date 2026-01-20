# 🧠 DECISIONS (Architecture Decision Records)

> **Single Source of Truth dla wszystkich decyzji technicznych i architektonicznych.**

## 📋 Zasady

Wszystkie decyzje techniczne muszą być tutaj udokumentowane przed implementacją.

Format każdej decyzji:
- **Data:** Data podjęcia decyzji
- **Status:** Proposed / Accepted / Deprecated
- **Context:** Kontekst decyzji
- **Decision:** Podjęta decyzja
- **Consequences:** Konsekwencje decyzji

---

## 🔐 Authentication

### ADR-001: JWT vs Sessions

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór mechanizmu autentykacji

**Decision:**  
Używamy JWT (JSON Web Tokens) dla autentykacji.

**Rationale:**
- Stateless authentication
- Łatwa skalowalność
- Dobra integracja z frontend

**Consequences:**
- Token musi być przechowywany bezpiecznie po stronie klienta
- Refresh token pattern dla długotrwałych sesji
- Token expiration: 15 minut
- Refresh token expiration: 7 dni

---

### ADR-002: Password Hashing

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór algorytmu hashowania haseł

**Decision:**  
Używamy bcrypt do hashowania haseł.

**Rationale:**
- Sprawdzone i bezpieczne
- Automatyczne salt generation
- Konfigurowalna złożoność

**Consequences:**
- Minimum 10 rounds
- Password validation: min 8 znaków, 1 wielka litera, 1 mała litera, 1 cyfra

---

## 🗄️ Database

### ADR-003: Database Choice

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór bazy danych

**Decision:**  
Używamy [PostgreSQL / MongoDB / MySQL / etc.].

**Rationale:**
- [Uzasadnienie wyboru]

**Consequences:**
- [Konsekwencje wyboru]

---

### ADR-004: Migration System

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór systemu migracji

**Decision:**  
Używamy [Prisma / TypeORM / Knex / etc.] do zarządzania migracjami.

**Rationale:**
- [Uzasadnienie]

**Consequences:**
- [Konsekwencje]

---

## 🌐 API

### ADR-005: API Style

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór stylu API

**Decision:**  
Używamy REST API.

**Rationale:**
- Standardowy i dobrze znany
- Łatwa integracja z frontend
- Dobra dokumentacja

**Consequences:**
- Wszystkie endpointy zgodne z REST conventions
- JSON jako format danych
- Standardowe HTTP status codes

---

### ADR-006: API Versioning

**Data:** [Data]  
**Status:** Accepted  
**Context:** Strategia wersjonowania API

**Decision:**  
Używamy URL versioning: `/api/v1/...`

**Rationale:**
- Proste i czytelne
- Łatwe do zarządzania

**Consequences:**
- Wszystkie endpointy w formacie `/api/v1/...`
- Możliwość dodania `/api/v2/...` w przyszłości

---

## 🎨 Frontend

### ADR-007: Frontend Framework

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór frameworka frontend

**Decision:**  
Używamy [React / Vue / Angular / etc.].

**Rationale:**
- [Uzasadnienie]

**Consequences:**
- [Konsekwencje]

---

### ADR-008: State Management

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór narzędzia do zarządzania stanem

**Decision:**  
Używamy [Redux / Zustand / Context API / etc.].

**Rationale:**
- [Uzasadnienie]

**Consequences:**
- [Konsekwencje]

---

## 🧪 Testing

### ADR-009: Testing Framework

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wybór frameworka testowego

**Decision:**  
Używamy [Jest / Vitest / Mocha / etc.].

**Rationale:**
- [Uzasadnienie]

**Consequences:**
- [Konsekwencje]

---

### ADR-010: Test Coverage

**Data:** [Data]  
**Status:** Accepted  
**Context:** Wymagany poziom pokrycia testami

**Decision:**  
Wymagamy minimum 80% test coverage dla krytycznych ścieżek.

**Rationale:**
- Balans między jakością a czasem rozwoju

**Consequences:**
- CI/CD blokuje merge jeśli coverage < 80%
- Priorytet na testy krytycznych funkcji

---

## 🔒 Security

### ADR-011: CORS Policy

**Data:** [Data]  
**Status:** Accepted  
**Context:** Polityka CORS

**Decision:**  
CORS pozwala tylko na domeny z whitelist.

**Rationale:**
- Bezpieczeństwo przed CSRF

**Consequences:**
- Konfiguracja CORS w backend
- Whitelist domen w environment variables

---

## 📦 Deployment

### ADR-012: Deployment Strategy

**Data:** [Data]  
**Status:** Accepted  
**Context:** Strategia wdrażania

**Decision:**  
Używamy [Docker / Kubernetes / Serverless / etc.].

**Rationale:**
- [Uzasadnienie]

**Consequences:**
- [Konsekwencje]

---

## 🔄 Historia zmian

| Data | ADR | Zmiana | Autor |
|------|-----|--------|-------|
| [Data] | ADR-001 | Initial decisions | [Autor] |

---

**⚠️ WAŻNE:** Ten plik jest Single Source of Truth dla decyzji technicznych.  
Wszystkie decyzje muszą być tutaj udokumentowane przed implementacją.  
Wszystkie zmiany decyzji muszą być tutaj zaktualizowane z uzasadnieniem.

