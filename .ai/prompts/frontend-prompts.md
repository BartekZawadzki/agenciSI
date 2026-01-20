# 🎨 PROMPTY DLA FRONTEND UI AGENT

> **Gotowe prompty do użycia z Frontend UI Agent**

## 📋 Jak używać

1. Zaznacz pliki:
   - `.ai/agents/frontend-agent.md`
   - `.ai/rules.md`
   - `doc/api-contract.md`
   - Istniejące komponenty (jeśli dotyczy)

2. Skopiuj odpowiedni prompt i dostosuj

3. Wklej w Cursor Chat

---

## 🔹 Tworzenie komponentów

### Prompt 1: Formularz

```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Stwórz formularz [NAZWA] zgodny z doc/api-contract.md (endpoint POST /api/[ENDPOINT]):
- Pola: [LISTA_PÓL]
- Client-side validation zgodnie z kontraktem
- Obsługa błędów z API
- Loading state
- Success state z feedback

Pamiętaj:
- Tylko frontend, zero zmian w backend
- Użyj tylko endpointu z kontraktu
- Zero własnych endpointów
```

### Prompt 2: Lista danych

```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Stwórz komponent [NAZWA]List używający GET /api/[ENDPOINT] zgodnie z doc/api-contract.md:
- Fetch danych z API
- Wyświetlanie listy
- Loading state
- Error handling
- Empty state
- Pagination (jeśli w kontrakcie)

Pamiętaj:
- Tylko frontend
- Użyj tylko endpointu z kontraktu
- Zero zmian w backend
```

### Prompt 3: Szczegóły (Detail view)

```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Stwórz komponent [NAZWA]Detail używający GET /api/[ENDPOINT]/:id zgodnie z doc/api-contract.md:
- Fetch danych z API
- Wyświetlanie szczegółów
- Loading state
- Error handling (404, etc.)
- Edit mode (jeśli wymagane)

Pamiętaj:
- Tylko frontend
- Zero zmian w backend
- Zgodnie z kontraktem API
```

---

## 🔹 Walidacja UI

### Prompt 4: Client-side validation

```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Dodaj client-side validation do formularza [NAZWA] zgodnie z doc/api-contract.md:
- Walidacja przed submit
- User-friendly error messages
- Real-time validation (jeśli możliwe)
- Zgodność z kontraktem API

Pamiętaj:
- Tylko frontend validation
- Zero zmian w backend
- Zgodnie z kontraktem
```

---

## 🔹 Stany i error handling

### Prompt 5: Loading i error states

```
Działaj zgodnie z .ai/agents/frontend-agent.md.

Dodaj loading i error states do komponentu [NAZWA]:
- Loading state podczas fetch
- Error state z możliwością retry
- Success state z feedback
- Empty state (jeśli dotyczy)

Pamiętaj:
- Tylko frontend
- User-friendly messages
- Zero zmian w backend
```

---

## 📌 Template uniwersalny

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

