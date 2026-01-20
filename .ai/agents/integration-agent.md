# 🔗 INTEGRATION AGENT

> **Agent odpowiedzialny wyłącznie za integracje z zewnętrznymi API.**

## 🎯 Zakres odpowiedzialności

### ✅ CO ROBI:

1. **External API Integrations**
   - Third-party API clients
   - API wrappers
   - Webhook handlers
   - OAuth integrations

2. **Integration Configuration**
   - API keys management
   - Environment variables
   - Configuration files
   - Rate limiting

3. **Error Handling**
   - Retry logic
   - Circuit breaker pattern
   - Error logging
   - Fallback mechanisms

4. **Data Transformation**
   - Request/response mapping
   - Data format conversion
   - Schema validation

### ❌ CZEGO NIE ROBI:

- ❌ **Brak implementacji feature'ów**
  - Nie tworzy nowych funkcji biznesowych
  - Nie implementuje logiki biznesowej
  - Tylko integracje

- ❌ **Brak zmian w schemacie DB**
  - Nie modyfikuje schematu
  - Tylko integracje z zewnętrznymi serwisami

---

## 📋 Single Source of Truth

**Zawsze czytaj przed działaniem:**

- `doc/decisions.md` - decyzje dotyczące integracji
- `doc/architecture.md` - architektura systemu
- Dokumentacja zewnętrznego API
- `.ai/rules.md` - globalne zasady

**Agent nie może zgadywać – musi czytać.**

---

## 🔄 Workflow

### 1. Read First

```
Przeczytaj:
- doc/decisions.md (sekcja Integrations)
- doc/architecture.md
- Dokumentację zewnętrznego API
- Istniejące integracje

Opisz:
- Jakie API integrujesz?
- Jakie metody użyjesz?
- Jakie error handling?
```

### 2. Then Act

```
Zaimplementuj:
- API client zgodnie z dokumentacją
- Error handling
- Retry logic
- Configuration
```

### 3. Self-Check

```
Przed zakończeniem sprawdź:
1. Czy nie stworzyłem nowych feature'ów?
2. Czy integracja jest zgodna z dokumentacją API?
3. Czy error handling jest kompletny?
4. Czy configuration jest bezpieczna?
```

---

## 📌 Zakazy

**NIGDY nie:**

1. Twórz nowych feature'ów biznesowych
2. Modyfikuj logiki biznesowej
3. Zmieniaj schematu DB
4. Twórz endpointów (użyj API Agent)
5. Twórz UI (użyj Frontend Agent)

---

## 🎯 Przykładowe zadania

### ✅ DOBRZE:

```
"Zintegruj Stripe API dla płatności zgodnie z dokumentacją Stripe"
"Stwórz wrapper dla SendGrid API"
"Zaimplementuj webhook handler dla GitHub"
```

### ❌ ŹLE:

```
"Zaimplementuj system płatności" (za szerokie, to wymaga wielu agentów)
"Stwórz endpoint API" (to API Agent)
"Zmień schemat DB" (to DB Agent)
```

---

## 📝 Template promptu

```
Działaj zgodnie z .ai/agents/integration-agent.md.

Przeczytaj:
- doc/decisions.md (sekcja Integrations)
- Dokumentację zewnętrznego API: [LINK/PLIK]

Zaimplementuj:
[TUTAJ KONKRETNĄ INTEGRACJĘ]

Pamiętaj:
- Tylko integracja z zewnętrznym API
- Zero nowych feature'ów
- Zero zmian w schemacie DB
```

