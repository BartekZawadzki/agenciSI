# 📡 API CONTRACT

> **Single Source of Truth dla wszystkich kontraktów API.**

## 📋 Zasady ogólne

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

### Content-Type

```
Content-Type: application/json
Accept: application/json
```

### Status Codes

- `200 OK` - Sukces
- `201 Created` - Utworzono
- `400 Bad Request` - Błędne żądanie
- `401 Unauthorized` - Brak autoryzacji
- `403 Forbidden` - Brak uprawnień
- `404 Not Found` - Nie znaleziono
- `500 Internal Server Error` - Błąd serwera

---

## 🔐 Authentication Endpoints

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

---

### POST /api/auth/register

**Description:** Rejestracja nowego użytkownika

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "name": "John Doe"
}
```

**Response (201 Created):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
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
  "error": "Email already exists",
  "code": "EMAIL_EXISTS"
}
```

---

### POST /api/auth/refresh

**Description:** Odświeżenie tokena

**Request:**
```json
{
  "refreshToken": "refresh_token_here"
}
```

**Response (200 OK):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "new_refresh_token_here"
}
```

---

## 👤 User Endpoints

### GET /api/users/:id

**Description:** Pobranie danych użytkownika

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "id": "123",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2024-01-01T00:00:00Z"
}
```

**Error (404 Not Found):**
```json
{
  "error": "User not found",
  "code": "USER_NOT_FOUND"
}
```

---

### PUT /api/users/:id

**Description:** Aktualizacja danych użytkownika

**Headers:**
```
Authorization: Bearer <token>
```

**Request:**
```json
{
  "name": "Jane Doe",
  "email": "newemail@example.com"
}
```

**Response (200 OK):**
```json
{
  "id": "123",
  "email": "newemail@example.com",
  "name": "Jane Doe",
  "updatedAt": "2024-01-02T00:00:00Z"
}
```

---

## 📝 Przykładowe endpointy

[Dodaj tutaj kolejne endpointy zgodnie z tym samym wzorcem]

---

## 🔒 Security

### Rate Limiting

- **Login endpoint:** 5 requests per minute
- **Other endpoints:** 100 requests per minute

### Validation Rules

- **Email:** Valid email format
- **Password:** Min 8 characters, at least one uppercase, one lowercase, one number
- **Name:** Min 2 characters, max 100 characters

---

## 📋 Error Codes

| Code | Description |
|------|-------------|
| `INVALID_CREDENTIALS` | Nieprawidłowe dane logowania |
| `EMAIL_EXISTS` | Email już istnieje |
| `USER_NOT_FOUND` | Użytkownik nie znaleziony |
| `UNAUTHORIZED` | Brak autoryzacji |
| `FORBIDDEN` | Brak uprawnień |
| `VALIDATION_ERROR` | Błąd walidacji |
| `INTERNAL_ERROR` | Błąd serwera |

---

## 🔄 Historia zmian

| Data | Wersja | Zmiana | Autor |
|------|--------|--------|-------|
| [Data] | 1.0 | Initial version | [Autor] |

---

**⚠️ WAŻNE:** Ten plik jest Single Source of Truth dla kontraktów API.  
Wszystkie endpointy muszą być tutaj udokumentowane przed implementacją.  
Wszystkie zmiany w API muszą być tutaj zaktualizowane.

