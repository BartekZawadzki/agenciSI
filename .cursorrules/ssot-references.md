# 📚 SSOT REFERENCES FRAGMENT

> **Fragment promptu z odwołaniami do Single Source of Truth**

## 🎯 Szablon

```
Zawsze odwołuj się do dokumentacji (Single Source of Truth):

- doc/architecture.md - dla architektury
- doc/decisions.md - dla decyzji technicznych
- doc/api-contract.md - dla kontraktów API
- doc/database-schema.md - dla schematu DB
- doc/ENVIRONMENT.md - dla konfiguracji środowisk
- doc/DEPLOYMENT.md - dla procesu deploymentu
- doc/TESTING.md - dla strategii testowania
- doc/SECURITY.md - dla polityki bezpieczeństwa

Agent nie może zgadywać – musi czytać dokumentację.
```

---

## 📝 Przykłady użycia

### Przykład 1: Dla API

```
Zawsze odwołuj się do:
- doc/api-contract.md - kontrakt API jest źródłem prawdy
- doc/decisions.md - decyzje techniczne są źródłem prawdy

Nie zgaduj - czytaj dokumentację.
```

### Przykład 2: Dla Database

```
Zawsze odwołuj się do:
- doc/database-schema.md - schemat DB jest źródłem prawdy
- doc/decisions.md (sekcja Database) - decyzje są źródłem prawdy

Nie zgaduj - czytaj dokumentację.
```

---

## 🔄 Pełny przykład

```
Działaj zgodnie z .ai/agents/db-agent.md.

Zawsze odwołuj się do dokumentacji (SSOT):
- doc/database-schema.md - schemat DB jest źródłem prawdy
- doc/decisions.md (sekcja Database) - decyzje są źródłem prawdy

Agent nie może zgadywać – musi czytać dokumentację.

[ZADANIE]
```

---

**💡 Wskazówka:** SSOT to fundament systemu - zawsze o nim pamiętaj!

