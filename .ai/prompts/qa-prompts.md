# 🧪 PROMPTY DLA TEST & QA AGENT

> **Gotowe prompty do użycia z Test & QA Agent**

## 📋 Jak używać

1. Zaznacz pliki:
   - `.ai/agents/qa-agent.md`
   - `.ai/rules.md`
   - `doc/api-contract.md` (jeśli dotyczy)
   - Kod do przetestowania

2. Skopiuj odpowiedni prompt i dostosuj

3. Wklej w Cursor Chat

---

## 🔹 Testy jednostkowe

### Prompt 1: Test funkcji

```
Działaj zgodnie z .ai/agents/qa-agent.md.

Stwórz testy jednostkowe dla funkcji [NAZWA_FUNKCJI]:
- Test poprawnego działania
- Test z różnymi parametrami
- Test edge cases
- Test error handling

Pamiętaj:
- Tylko testy, zero implementacji
- Zero zmian w kodzie produkcyjnym
- Użyj odpowiedniego frameworka testowego
```

### Prompt 2: Test komponentu

```
Działaj zgodnie z .ai/agents/qa-agent.md.

Stwórz testy jednostkowe dla komponentu [NAZWA_KOMPONENTU]:
- Test renderowania
- Test interakcji użytkownika
- Test props
- Test states

Pamiętaj:
- Tylko testy
- Zero zmian w kodzie produkcyjnym
```

---

## 🔹 Testy integracyjne

### Prompt 3: Test endpointu

```
Działaj zgodnie z .ai/agents/qa-agent.md.

Przetestuj endpoint POST /api/[ENDPOINT] zgodnie z doc/api-contract.md:
- Test sukcesu (valid data)
- Test błędu (invalid data)
- Test walidacji (empty fields, wrong types)
- Test edge cases
- Test security (SQL injection attempt, XSS)

Pamiętaj:
- Tylko testy, zero implementacji
- Zero zmian w kodzie produkcyjnym
- Raportuj błędy, nie poprawiaj
```

### Prompt 4: Test integracji DB

```
Działaj zgodnie z .ai/agents/qa-agent.md.

Przetestuj integrację z bazą danych dla [OPIS]:
- Test zapisu danych
- Test odczytu danych
- Test aktualizacji
- Test usuwania
- Test transakcji

Pamiętaj:
- Tylko testy
- Użyj test database
- Cleanup po testach
```

---

## 🔹 Testy E2E

### Prompt 5: E2E flow

```
Działaj zgodnie z .ai/agents/qa-agent.md.

Stwórz E2E test dla flow [OPIS_FLOW]:
- [KROK_1]
- [KROK_2]
- [KROK_3]
- Sprawdzenie końcowego stanu

Pamiętaj:
- Tylko testy
- Test pełnego flow
- Zero implementacji
```

---

## 🔹 Edge cases

### Prompt 6: Edge cases

```
Działaj zgodnie z .ai/agents/qa-agent.md.

Znajdź i przetestuj edge cases dla [FUNKCJONALNOŚĆ]:
- Empty inputs
- Null values
- Very long strings
- Special characters
- Boundary values

Pamiętaj:
- Tylko testy
- Raportuj znalezione edge cases
- Zero implementacji
```

---

## 📌 Template uniwersalny

```
Działaj zgodnie z .ai/agents/qa-agent.md.

Przeczytaj:
- Kod do przetestowania: [PLIKI]
- doc/api-contract.md (jeśli dotyczy)
- doc/database-schema.md (jeśli dotyczy)

Przetestuj:
[TUTAJ KONKRETNY KOD/FUNKCJONALNOŚĆ]

Pamiętaj:
- Tylko testy i review
- Zero implementacji
- Zero zmian w kodzie produkcyjnym
- Raportuj błędy, nie poprawiaj
```

