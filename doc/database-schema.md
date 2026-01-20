# 🗄️ DATABASE SCHEMA

> **Single Source of Truth dla schematu bazy danych.**

## 📋 Informacje ogólne

### Database Type

- **Type:** [PostgreSQL / MongoDB / MySQL / etc.]
- **Version:** [Wersja]
- **Naming Convention:** [snake_case / camelCase / etc.]

### Migration System

- **Tool:** [Prisma / TypeORM / Knex / etc.]
- **Location:** `backend/migrations/`

---

## 📊 Schemat tabel/kolekcji

### users

**Description:** Tabela użytkowników

**Columns:**

| Column | Type | Constraints | Description |
|--------|------|--------------|-------------|
| `id` | UUID / INT | PRIMARY KEY, NOT NULL | Unikalny identyfikator |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Email użytkownika |
| `password_hash` | VARCHAR(255) | NOT NULL | Zahashowane hasło |
| `name` | VARCHAR(100) | NULL | Imię i nazwisko |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Data utworzenia |
| `updated_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Data aktualizacji |

**Indexes:**

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);
```

**Relations:**

- [Lista relacji z innymi tabelami]

---

### sessions (opcjonalnie, jeśli używamy sesji)

**Description:** Tabela sesji użytkowników

**Columns:**

| Column | Type | Constraints | Description |
|--------|------|--------------|-------------|
| `id` | UUID / INT | PRIMARY KEY, NOT NULL | Unikalny identyfikator |
| `user_id` | UUID / INT | FOREIGN KEY, NOT NULL | ID użytkownika |
| `token` | VARCHAR(255) | UNIQUE, NOT NULL | Token sesji |
| `expires_at` | TIMESTAMP | NOT NULL | Data wygaśnięcia |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Data utworzenia |

**Indexes:**

```sql
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_token ON sessions(token);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
```

**Relations:**

- `user_id` → `users.id` (ON DELETE CASCADE)

---

## 📝 Przykładowe tabele

[Dodaj tutaj kolejne tabele zgodnie z tym samym wzorcem]

---

## 🔗 Relacje między tabelami

### Diagram relacji

```
users
  ├── sessions (1:N)
  ├── posts (1:N)
  └── comments (1:N)
```

---

## 🔒 Constraints

### Foreign Keys

- [Lista foreign keys]

### Unique Constraints

- `users.email` - Email musi być unikalny
- [Inne unique constraints]

### Check Constraints

- [Lista check constraints]

---

## 📈 Indeksy

### Primary Indexes

- [Lista primary indexes]

### Secondary Indexes

- `idx_users_email` - Szybkie wyszukiwanie po email
- [Inne indeksy]

### Composite Indexes

- [Lista composite indexes]

---

## 🔄 Migracje

### Przykładowa migracja

```sql
-- Migration: 001_create_users_table.sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(100),
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
```

---

## 📊 Seed Data

### Przykładowe dane testowe

```sql
-- Seed: 001_seed_users.sql
INSERT INTO users (email, password_hash, name) VALUES
  ('admin@example.com', '$2b$10$...', 'Admin User'),
  ('user@example.com', '$2b$10$...', 'Test User');
```

---

## 🔒 Security

### Password Hashing

- **Algorithm:** bcrypt / argon2
- **Rounds:** 10+ (bcrypt)

### Data Encryption

- [Opis szyfrowania danych jeśli dotyczy]

---

## 📋 Uwagi

[Dodatkowe uwagi dotyczące schematu]

---

## 🔄 Historia zmian

| Data | Wersja | Zmiana | Autor |
|------|--------|--------|-------|
| [Data] | 1.0 | Initial version | [Autor] |

---

**⚠️ WAŻNE:** Ten plik jest Single Source of Truth dla schematu bazy danych.  
Wszystkie zmiany w schemacie muszą być tutaj udokumentowane przed migracją.  
Wszystkie migracje muszą być zgodne z tym schematem.

