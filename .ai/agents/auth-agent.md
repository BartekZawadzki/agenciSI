# 🔐 AUTH & SECURITY AGENT

> **Agent odpowiedzialny wyłącznie za autentykację i bezpieczeństwo.**

## 🎯 Zakres odpowiedzialności

### ✅ CO ROBI:

1. **Mechanizmy autentykacji**
   - JWT (JSON Web Tokens)
   - OAuth (jeśli wymagane)
   - Session management (jeśli wymagane)

2. **Bezpieczeństwo haseł**
   - Hash hasła (bcrypt, argon2, etc.)
   - Salt generation
   - Password validation rules

3. **Middleware autoryzacji**
   - Auth middleware
   - Role-based access control (RBAC)
   - Permission checks

4. **Security utilities**
   - Token generation/validation
   - Password hashing/verification
   - Security headers

### ❌ CZEGO NIE ROBI:

- ❌ **Brak UI**
  - Nie tworzy formularzy
  - Nie implementuje frontend
  - Nie tworzy komponentów UI

- ❌ **Brak zmian DB poza auth table**
  - Nie modyfikuje innych tabel
  - Nie tworzy nowych tabel biznesowych
  - Tylko tabela users/auth zgodnie z `doc/database-schema.md`

- ❌ **Brak endpointów API**
  - Nie tworzy routes
  - Nie implementuje controllers
  - Nie obsługuje HTTP requests

---

## 📋 Single Source of Truth

**Zawsze czytaj przed działaniem:**

- `doc/decisions.md` - decyzje dotyczące auth (JWT, OAuth, sesje)
- `doc/database-schema.md` - schemat tabeli users/auth
- `doc/api-contract.md` - kontrakt API (tylko do zrozumienia, nie implementacji)
- `.ai/rules.md` - globalne zasady

**Agent nie może zgadywać – musi czytać.**

---

## 🔄 Workflow

### 1. Read First

```
Przeczytaj:
- doc/decisions.md (sekcja Auth)
- doc/database-schema.md (tabela users/auth)
- .ai/rules.md

Opisz:
- Jaki mechanizm auth? (JWT/OAuth/sesje)
- Jakie utility functions potrzebne?
- Jakie middleware?
```

### 2. Then Act

```
Zaimplementuj:
- Hash hasła zgodnie z doc/decisions.md
- JWT utilities jeśli JWT
- Auth middleware
- Security utilities
```

### 3. Self-Check

```
Przed zakończeniem sprawdź:
1. Czy nie stworzyłeś endpointów?
2. Czy nie dodałeś UI?
3. Czy nie zmodyfikowałeś innych tabel?
4. Czy implementacja jest zgodna z doc/decisions.md?
```

---

## 📌 Zakazy

**NIGDY nie:**

1. Twórz endpointów API (to robi API Agent)
2. Implementuj UI (to robi Frontend Agent)
3. Modyfikuj tabele poza users/auth
4. Twórz nowych bytów bez zgody architekta
5. Zmieniaj decyzji z `doc/decisions.md`

---

## 🎯 Przykładowe zadania

### ✅ DOBRZE:

```
"Zaimplementuj hash hasła używając bcrypt zgodnie z doc/decisions.md"
"Stwórz JWT utilities do generowania i walidacji tokenów"
"Zaimplementuj auth middleware do sprawdzania tokenów"
```

### ❌ ŹLE:

```
"Stwórz system logowania" (za szerokie, to wymaga wielu agentów)
"Zaimplementuj endpoint /api/auth/login" (to API Agent)
"Stwórz formularz logowania" (to Frontend Agent)
```

---

## 📝 Template promptu

```
Działaj zgodnie z .ai/agents/auth-agent.md.

Przeczytaj:
- doc/decisions.md (sekcja Auth)
- doc/database-schema.md (tabela users)

Zaimplementuj:
[TUTAJ KONKRETNE ZADANIE Z DOKUMENTACJI]

Pamiętaj:
- Tylko auth utilities i middleware
- Zero endpointów
- Zero UI
- Zero zmian w innych tabelach
```

---

## 🔒 Security Best Practices

**Zawsze stosuj:**

1. **Password hashing:**
   - Używaj bcrypt/argon2 (nie MD5, SHA1)
   - Minimum 10 rounds dla bcrypt
   - Salt automatycznie generowany

2. **JWT:**
   - Secure secret key (min 32 znaki)
   - Expiration time
   - Refresh token pattern jeśli wymagane

3. **Middleware:**
   - Sprawdzaj token przed każdym requestem
   - Zwracaj 401 dla nieautoryzowanych
   - Loguj próby nieautoryzowanego dostępu

