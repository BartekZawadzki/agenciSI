# 📖 JAK WYPEŁNIAĆ DOKUMENTACJĘ W FOLDERZE doc/

> **Szczegółowa instrukcja jak wprowadzać informacje do plików dokumentacji (Single Source of Truth).**

## 🎯 Cel dokumentacji

Folder `doc/` to **Single Source of Truth (SSOT)** dla całego projektu.  
Wszystkie decyzje, kontrakty i schematy muszą być tutaj udokumentowane **PRZED** implementacją.

---

## 📋 Kolejność wypełniania dokumentacji

### 1️⃣ `doc/decisions.md` - DECYZJE TECHNICZNE (PIERWSZE!)

**Kiedy wypełniać:** Na samym początku projektu, przed jakąkolwiek implementacją.

**Co wprowadzać:**

#### ADR-001: Authentication Mechanism

```markdown
### ADR-001: JWT vs Sessions

**Data:** 2024-01-20
**Status:** Accepted
**Context:** Wybór mechanizmu autentykacji

**Decision:**
Używamy JWT (JSON Web Tokens) dla autentykacji.

**Rationale:**
- Stateless authentication
- Łatwa skalowalność
- Dobra integracja z frontend

**Consequences:**
- Token expiration: 15 minut
- Refresh token expiration: 7 dni
- Token przechowywany w localStorage (frontend)
```

**Jak wypełniać:**
1. Dla każdej decyzji technicznej utwórz nowy ADR (Architecture Decision Record)
2. Numeruj sekwencyjnie: ADR-001, ADR-002, etc.
3. Zawsze podaj: Data, Status, Context, Decision, Rationale, Consequences
4. Status: `Proposed` → `Accepted` → `Deprecated`

**Przykładowe decyzje do udokumentowania:**
- Authentication (JWT/Sessions/OAuth)
- Database choice (PostgreSQL/MongoDB/MySQL)
- API style (REST/GraphQL/gRPC)
- Frontend framework (React/Vue/Angular)
- State management (Redux/Zustand/Context)
- Testing framework (Jest/Vitest/Mocha)
- Deployment strategy (Docker/Kubernetes/Serverless)
- CI/CD tool (GitHub Actions/GitLab CI/Jenkins)

---

### 2️⃣ `doc/architecture.md` - ARCHITEKTURA SYSTEMU

**Kiedy wypełniać:** Po podjęciu decyzji technicznych, przed implementacją.

**Co wprowadzać:**

#### Stack technologiczny

```markdown
### Stack technologiczny

- **Frontend:** React 18.2.0, TypeScript 5.0.0
- **Backend:** Node.js 20.11.1, Express 4.18.2
- **Database:** PostgreSQL 15.0
- **Auth:** JWT (jsonwebtoken 9.0.0)
```

**Jak wypełniać:**
1. Wpisz dokładne wersje technologii (nie "latest")
2. Uzasadnij wybór każdej technologii
3. Opisz wzorce architektoniczne (MVC, Clean Architecture, etc.)

#### Struktura projektu

```markdown
### Struktura projektu

```
projekt/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── utils/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── models/
│   │   └── middleware/
└── doc/
```
```

**Jak wypełniać:**
1. Opisz rzeczywistą strukturę folderów
2. Wyjaśnij przeznaczenie każdego folderu
3. Zaktualizuj po zmianach w strukturze

#### Przepływ danych

```markdown
### Request Flow

```
User → Frontend → API → Backend → Database
                ↓
            Auth Middleware
                ↓
            Business Logic
                ↓
            Response
```
```

**Jak wypełniać:**
1. Opisz jak dane przepływają przez system
2. Wskaż miejsca autoryzacji
3. Opisz proces przetwarzania requestów

---

### 3️⃣ `doc/database-schema.md` - SCHEMAT BAZY DANYCH

**Kiedy wypełniać:** Po podjęciu decyzji o bazie danych, przed migracjami.

**Co wprowadzać:**

#### Informacje ogólne

```markdown
### Database Type

- **Type:** PostgreSQL
- **Version:** 15.0
- **Naming Convention:** snake_case
```

#### Definicja tabeli

```markdown
### users

**Description:** Tabela użytkowników

**Columns:**

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | UUID | PRIMARY KEY, NOT NULL | Unikalny identyfikator |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Email użytkownika |
| `password_hash` | VARCHAR(255) | NOT NULL | Zahashowane hasło |
| `name` | VARCHAR(100) | NULL | Imię i nazwisko |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Data utworzenia |
| `updated_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Data aktualizacji |

**Indexes:**

```sql
CREATE INDEX idx_users_email ON users(email);
```

**Relations:**

- `sessions.user_id` → `users.id` (ON DELETE CASCADE)
```

**Jak wypełniać:**
1. Dla każdej tabeli utwórz sekcję z opisem
2. Wypełnij tabelę kolumn z typami i constraints
3. Opisz wszystkie indeksy
4. Opisz relacje z innymi tabelami
5. **WAŻNE:** Ten schemat jest źródłem prawdy - migracje muszą być zgodne!

#### Przykład dla MongoDB

```markdown
### users

**Description:** Kolekcja użytkowników

**Schema:**

```javascript
{
  _id: ObjectId,
  email: String (unique, required),
  passwordHash: String (required),
  name: String,
  createdAt: Date (default: Date.now),
  updatedAt: Date (default: Date.now)
}
```

**Indexes:**

```javascript
db.users.createIndex({ email: 1 }, { unique: true });
```
```

---

### 4️⃣ `doc/api-contract.md` - KONTRAKTY API

**Kiedy wypełniać:** Po zdefiniowaniu endpointów, przed implementacją.

**Co wprowadzać:**

#### Base URL i zasady

```markdown
### Base URL

```
Development: http://localhost:3000/api
Production:  https://api.example.com/api
```

### Authentication

Wszystkie endpointy (oprócz publicznych) wymagają autoryzacji:

```
Authorization: Bearer <token>
```
```

#### Definicja endpointu

```markdown
### POST /api/auth/login

**Description:** Logowanie użytkownika

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (200 OK):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "refresh_token_here",
  "user": {
    "id": "123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

**Error (400 Bad Request):**
```json
{
  "error": "Invalid credentials",
  "code": "INVALID_CREDENTIALS"
}
```

**Error (401 Unauthorized):**
```json
{
  "error": "Unauthorized",
  "code": "UNAUTHORIZED"
}
```
```

**Jak wypełniać:**
1. Dla każdego endpointu utwórz sekcję
2. Opisz: Description, Request, Response (sukces), Response (błędy)
3. Użyj dokładnych przykładów JSON
4. Wskaż wszystkie możliwe status codes
5. **WAŻNE:** Ten kontrakt jest źródłem prawdy - implementacja musi być zgodna!

#### Error Codes

```markdown
### Error Codes

| Code | Description |
|------|-------------|
| `INVALID_CREDENTIALS` | Nieprawidłowe dane logowania |
| `EMAIL_EXISTS` | Email już istnieje |
| `USER_NOT_FOUND` | Użytkownik nie znaleziony |
| `UNAUTHORIZED` | Brak autoryzacji |
| `FORBIDDEN` | Brak uprawnień |
| `VALIDATION_ERROR` | Błąd walidacji |
```

**Jak wypełniać:**
1. Utwórz tabelę wszystkich error codes
2. Opisz każdy kod
3. Używaj tych samych kodów w całym API

---

## 🔄 Proces aktualizacji dokumentacji

### Kiedy aktualizować:

1. **Przed implementacją:**
   - Zawsze aktualizuj dokumentację PRZED kodowaniem
   - Jeśli coś się zmienia w planach, najpierw dokumentacja

2. **Po zmianach:**
   - Jeśli zmieniłeś decyzję → aktualizuj `decisions.md`
   - Jeśli zmieniłeś schemat DB → aktualizuj `database-schema.md`
   - Jeśli zmieniłeś API → aktualizuj `api-contract.md`
   - Jeśli zmieniłeś architekturę → aktualizuj `architecture.md`

3. **Po merge:**
   - Zawsze sprawdź czy dokumentacja jest aktualna
   - Jeśli nie, zaktualizuj przed następnym feature'em

### Jak aktualizować:

1. **Otwórz odpowiedni plik w `doc/`**
2. **Znajdź sekcję do aktualizacji**
3. **Zaktualizuj informacje**
4. **Dodaj wpis w "Historia zmian"** na końcu pliku:

```markdown
## 🔄 Historia zmian

| Data | Wersja | Zmiana | Autor |
|------|--------|--------|-------|
| 2024-01-20 | 1.0 | Initial version | [Autor] |
| 2024-01-21 | 1.1 | Dodano endpoint PUT /api/users/:id | [Autor] |
```

---

## ✅ Checklist przed rozpoczęciem implementacji

- [ ] `doc/decisions.md` - wszystkie decyzje techniczne udokumentowane
- [ ] `doc/architecture.md` - architektura opisana
- [ ] `doc/database-schema.md` - schemat bazy zdefiniowany
- [ ] `doc/api-contract.md` - kontrakty API zdefiniowane
- [ ] Wszystkie pliki są aktualne i zgodne ze sobą

---

## 🚨 WAŻNE ZASADY

### 1. Dokumentacja PRZED implementacją

**❌ ŹLE:**
```
1. Implementujesz kod
2. Potem dokumentujesz
```

**✅ DOBRZE:**
```
1. Dokumentujesz decyzje/kontrakty/schematy
2. Potem implementujesz zgodnie z dokumentacją
```

### 2. Jeden plik = jedno źródło prawdy

- `doc/decisions.md` - jedyne źródło decyzji technicznych
- `doc/api-contract.md` - jedyne źródło kontraktów API
- `doc/database-schema.md` - jedyne źródło schematu DB
- `doc/architecture.md` - jedyne źródło architektury

**Nie duplikuj informacji w innych miejscach!**

### 3. Aktualizuj na bieżąco

- Jeśli zmieniasz coś w kodzie, najpierw zaktualizuj dokumentację
- Jeśli dokumentacja nie jest aktualna, agent może halucynować

### 4. Używaj konkretnych przykładów

**❌ ŹLE:**
```
"Endpoint zwraca dane użytkownika"
```

**✅ DOBRZE:**
```json
{
  "id": "123",
  "email": "user@example.com",
  "name": "John Doe"
}
```

---

## 📝 Przykładowy workflow

### Scenariusz: Dodanie nowego endpointu

1. **Aktualizuj `doc/api-contract.md`:**
   ```markdown
   ### GET /api/users/:id
   
   **Description:** Pobranie danych użytkownika
   [szczegóły...]
   ```

2. **Sprawdź `doc/database-schema.md`:**
   - Czy tabela `users` istnieje?
   - Czy ma potrzebne pola?

3. **Sprawdź `doc/decisions.md`:**
   - Czy decyzje o auth są podjęte?
   - Czy decyzje o API style są podjęte?

4. **Teraz możesz wywołać agentów:**
   - API Agent do implementacji endpointu
   - Frontend Agent do UI (jeśli potrzeba)
   - QA Agent do testów

---

## 🎯 Quick Reference

| Plik | Kiedy wypełniać | Co zawiera |
|------|-----------------|------------|
| `decisions.md` | Na początku projektu | Wszystkie decyzje techniczne (ADR) |
| `architecture.md` | Po decyzjach | Architektura, stack, struktura |
| `database-schema.md` | Przed migracjami | Schemat wszystkich tabel |
| `api-contract.md` | Przed implementacją API | Wszystkie endpointy z przykładami |
| `ENVIRONMENT.md` | Przed pierwszym deploymentem | Konfiguracja środowisk (dev/staging/prod) |
| `DEPLOYMENT.md` | Przed pierwszym deploymentem | Proces deploymentu |
| `TESTING.md` | Na początku projektu | Strategia testowania |
| `SECURITY.md` | Na początku projektu | Polityka bezpieczeństwa |
| `CHANGELOG.md` | Przed każdym release | Historia zmian projektu |

---

## 📄 Dodatkowe pliki dokumentacji

### ENVIRONMENT.md

**Kiedy wypełniać:** Przed pierwszym deploymentem

**Co zawiera:**
- Konfiguracja środowisk (Development, Staging, Production)
- Environment variables
- Secrets management
- Porównanie środowisk

**Jak wypełniać:**
1. Opisz każde środowisko
2. Wypisz wszystkie environment variables
3. Opisz secrets management
4. Dodaj instrukcje uruchomienia

---

### DEPLOYMENT.md

**Kiedy wypełniać:** Przed pierwszym deploymentem

**Co zawiera:**
- Proces deploymentu
- Docker/Kubernetes configs
- Health checks
- Rollback procedures

**Jak wypełniać:**
1. Opisz proces deploymentu dla każdego środowiska
2. Dodaj przykłady Docker/Kubernetes
3. Opisz health checks
4. Dodaj rollback procedures

---

### TESTING.md

**Kiedy wypełniać:** Na początku projektu

**Co zawiera:**
- Strategia testowania
- Frameworki testowe
- Coverage requirements
- Test execution

**Jak wypełniać:**
1. Opisz poziomy testowania (Unit, Integration, E2E)
2. Wypisz frameworki testowe
3. Określ coverage requirements
4. Opisz proces wykonywania testów

---

### SECURITY.md

**Kiedy wypełniać:** Na początku projektu

**Co zawiera:**
- Polityka bezpieczeństwa
- Security best practices
- Common vulnerabilities
- Incident response

**Jak wypełniać:**
1. Opisz authentication & authorization
2. Wypisz security best practices
3. Opisz common vulnerabilities i jak ich unikać
4. Dodaj incident response procedure

---

### CHANGELOG.md

**Kiedy wypełniać:** Przed każdym release

**Co zawiera:**
- Historia zmian projektu
- Wersjonowanie (Semantic Versioning)
- Kategorie zmian (Added, Changed, Fixed, etc.)

**Jak wypełniać:**
1. Przed każdym release dodaj nową wersję
2. Kategoryzuj zmiany (Added, Changed, Fixed, etc.)
3. Używaj Semantic Versioning (MAJOR.MINOR.PATCH)
4. Aktualizuj "Unreleased" sekcję

---

**💡 Pamiętaj:** Dokumentacja to inwestycja w przyszłość. Im lepsza dokumentacja, tym mniej halucynacji agentów!

