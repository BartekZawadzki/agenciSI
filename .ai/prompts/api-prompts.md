# 🌐 PROMPTY DLA API AGENT

> **Gotowe prompty do użycia z API Agent**

## 📋 Jak używać

1. Zaznacz pliki:
   - `.ai/agents/api-agent.md`
   - `.ai/rules.md`
   - `doc/api-contract.md`
   - Istniejący auth middleware (jeśli dotyczy)

2. Skopiuj odpowiedni prompt i dostosuj

3. Wklej w Cursor Chat

---

## 🔹 Tworzenie endpointów

### Prompt 1: POST endpoint

```
Działaj zgodnie z .ai/agents/api-agent.md.

Przeczytaj doc/api-contract.md (endpoint POST /api/[ENDPOINT]) i zaimplementuj:
- Controller dla [OPIS]
- Walidację inputu zgodnie z kontraktem
- Obsługę błędów zgodnie z kontraktem
- Użyj istniejącego auth middleware (jeśli wymagane)

Pamiętaj:
- Tylko endpoint, zero zmian DB
- Zero UI
- Zgodnie z kontraktem API
- Użyj istniejących modeli DB
```

### Prompt 2: GET endpoint

```
Działaj zgodnie z .ai/agents/api-agent.md.

Zaimplementuj GET /api/[ENDPOINT] zgodnie z doc/api-contract.md:
- Controller z walidacją parametrów
- Użyj istniejącego auth middleware (jeśli wymagane)
- Zwróć dane zgodnie z kontraktem
- Obsługa błędów (404, 401, etc.)

Pamiętaj:
- Tylko endpoint, zero zmian DB
- Użyj istniejących modeli DB
- Zero UI
```

### Prompt 3: PUT endpoint

```
Działaj zgodnie z .ai/agents/api-agent.md.

Zaimplementuj PUT /api/[ENDPOINT] zgodnie z doc/api-contract.md:
- Walidacja inputu zgodnie z kontraktem
- Sprawdzenie uprawnień (jeśli wymagane)
- Aktualizacja danych
- Zwróć zaktualizowane dane

Pamiętaj:
- Tylko endpoint, zero zmian w schemacie DB
- Użyj istniejących modeli
- Zero UI
```

### Prompt 4: DELETE endpoint

```
Działaj zgodnie z .ai/agents/api-agent.md.

Zaimplementuj DELETE /api/[ENDPOINT] zgodnie z doc/api-contract.md:
- Walidacja parametrów
- Sprawdzenie uprawnień
- Soft delete lub hard delete (zgodnie z kontraktem)
- Zwróć odpowiedni status code

Pamiętaj:
- Tylko endpoint
- Zero zmian w schemacie DB
- Zero UI
```

---

## 🔹 Walidacja i error handling

### Prompt 5: Dodanie walidacji

```
Działaj zgodnie z .ai/agents/api-agent.md.

Dodaj walidację inputu do endpoint POST /api/[ENDPOINT] zgodnie z doc/api-contract.md:
- Walidacja wszystkich wymaganych pól
- Walidacja typów danych
- Walidacja formatów (email, etc.)
- Zwróć błędy zgodnie z kontraktem

Pamiętaj:
- Tylko walidacja
- Zero zmian w logice biznesowej
- Zgodnie z kontraktem
```

---

## 📌 Template uniwersalny

```
Działaj zgodnie z .ai/agents/api-agent.md.

Przeczytaj:
- doc/api-contract.md (endpoint: [NAZWA])
- Istniejący auth middleware
- Istniejące modele DB

Zaimplementuj:
[TUTAJ KONKRETNY ENDPOINT Z KONTRAKTU]

Pamiętaj:
- Tylko controller i routing
- Użyj istniejącego auth
- Użyj istniejących modeli
- Zero UI
- Zero zmian DB
```

