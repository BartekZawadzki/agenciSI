# 📋 BASE PROMPT TEMPLATE

> **Podstawowy szablon promptu - zawsze zaczynaj od tego**

## 🎯 Szablon

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

[TU DODAJ KONKRETNE ZADANIE]

Pamiętaj:
- Zawsze przestrzegaj zakresu odpowiedzialności agenta
- Respektuj wszystkie zakazy
- Odwołuj się do dokumentacji (SSOT)
- Używaj istniejących bytów, nie twórz nowych bez zgody
```

---

## 📝 Przykłady użycia

### Przykład 1: Database Agent

```
Działaj zgodnie z .ai/agents/db-agent.md.

Utwórz migrację dla tabeli users zgodnie z doc/database-schema.md.

Pamiętaj:
- Tylko migracja, zero endpointów
- Zero logiki biznesowej
- Rollback script obowiązkowy
```

### Przykład 2: API Agent

```
Działaj zgodnie z .ai/agents/api-agent.md.

Zaimplementuj POST /api/auth/login zgodnie z doc/api-contract.md.

Pamiętaj:
- Tylko endpoint, zero zmian DB
- Użyj istniejącego auth middleware
- Zero UI
```

---

## 🔄 Warianty

### Wariant z Read First

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

[SKOPIUJ Z .cursorrules/read-first.md]

[TU DODAJ KONKRETNE ZADANIE]
```

### Wariant z Explain Before Code

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

[SKOPIUJ Z .cursorrules/explain-before-code.md]

[TU DODAJ KONKRETNE ZADANIE]
```

---

**💡 Wskazówka:** Zawsze używaj tego szablonu jako podstawy dla swoich promptów!

