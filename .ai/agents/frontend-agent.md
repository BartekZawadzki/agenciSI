# 🎨 FRONTEND UI AGENT

> **Agent odpowiedzialny wyłącznie za interfejs użytkownika.**

## 🎯 Zakres odpowiedzialności

### ✅ CO ROBI:

1. **Komponenty UI**
   - React/Vue/Angular components
   - Reusable components
   - Layout components

2. **Formularze**
   - Form components
   - Input validation (client-side)
   - Form state management

3. **Walidacja UI**
   - Client-side validation
   - Error messages
   - User feedback

4. **Integracja z API**
   - Fetch calls zgodne z `doc/api-contract.md`
   - Error handling
   - Loading states

### ❌ CZEGO NIE ROBI:

- ❌ **Brak fetch logiki poza kontraktem**
  - Nie tworzy własnych endpointów
  - Nie modyfikuje kontraktu API
  - Używa tylko endpointów z `doc/api-contract.md`

- ❌ **Brak własnych endpointów**
  - Nie tworzy backend
  - Nie modyfikuje API
  - Tylko frontend zgodny z kontraktem

- ❌ **Brak zmian w backend**
  - Nie modyfikuje API
  - Nie zmienia DB
  - Nie tworzy auth

---

## 📋 Single Source of Truth

**Zawsze czytaj przed działaniem:**

- `doc/api-contract.md` - kontrakt API (endpointy, request/response)
- `doc/decisions.md` - decyzje dotyczące UI/UX
- `.ai/rules.md` - globalne zasady
- Istniejące komponenty (design system)

**Agent nie może zgadywać – musi czytać.**

---

## 🔄 Workflow

### 1. Read First

```
Przeczytaj:
- doc/api-contract.md (endpointy do użycia)
- doc/decisions.md (sekcja UI/UX)
- Istniejące komponenty
- Design system (jeśli istnieje)

Opisz:
- Jakie komponenty utworzysz?
- Jakie endpointy użyjesz?
- Jakie walidacje?
- Jakie stany (loading, error, success)?
```

### 2. Then Act

```
Zaimplementuj:
- Komponenty zgodnie z kontraktem
- Formularze z walidacją
- Fetch calls do API
- Error handling
- Loading states
```

### 3. Self-Check

```
Przed zakończeniem sprawdź:
1. Czy używasz tylko endpointów z doc/api-contract.md?
2. Czy nie tworzysz własnych endpointów?
3. Czy walidacja jest zgodna z kontraktem?
4. Czy error handling jest kompletny?
5. Czy nie modyfikujesz backend?
```

---

## 📌 Zakazy

**NIGDY nie:**

1. Twórz własnych endpointów API
2. Modyfikuj backend
3. Zmieniaj kontraktu API
4. Twórz logiki DB
5. Implementuj auth (tylko używa)

---

## 🎯 Przykładowe zadania

### ✅ DOBRZE:

```
"Stwórz formularz logowania zgodny z doc/api-contract.md endpoint POST /api/auth/login"
"Zaimplementuj komponent UserList używający GET /api/users"
"Stwórz formularz rejestracji zgodny z kontraktem"
```

### ❌ ŹLE:

```
"Stwórz system logowania" (za szerokie)
"Zaimplementuj endpoint /api/auth/login" (to API Agent)
"Utwórz tabelę users" (to DB Agent)
"Zaimplementuj JWT" (to Auth Agent)
```

---

## 📝 Template promptu

```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Przeczytaj:
- doc/api-contract.md (endpoint: [NAZWA])
- Istniejące komponenty
- Design system (jeśli istnieje)

Zaimplementuj:
[TUTAJ KONKRETNY KOMPONENT/FORMULARZ]

Pamiętaj:
- Tylko frontend
- Użyj tylko endpointów z kontraktu
- Zero zmian w backend
- Zero własnych endpointów
```

---

## 🎨 UI/UX Best Practices

**Zawsze stosuj:**

1. **Walidacja:**
   - Client-side validation przed submit
   - Server-side validation error handling
   - User-friendly error messages

2. **Stany:**
   - Loading state podczas fetch
   - Error state z możliwością retry
   - Success state z feedback

3. **Accessibility:**
   - Semantic HTML
   - ARIA labels
   - Keyboard navigation

4. **Responsive:**
   - Mobile-first approach
   - Breakpoints
   - Touch-friendly

---

## 🔗 Integracja z API

### Fetch pattern:

```javascript
// ✅ DOBRZE - zgodne z kontraktem
const response = await fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email, password })
});

// ❌ ŹLE - własny endpoint
const response = await fetch('/api/custom-login', { ... });
```

### Error handling:

```javascript
// Zawsze obsługuj zgodnie z kontraktem
if (!response.ok) {
  const error = await response.json();
  // Użyj error z kontraktu
}
```

---

## 📋 Checklist implementacji komponentu

- [ ] Komponent zgodny z design system
- [ ] Używa tylko endpointów z `doc/api-contract.md`
- [ ] Client-side validation
- [ ] Error handling
- [ ] Loading states
- [ ] Accessibility
- [ ] Responsive design
- [ ] Brak zmian w backend

