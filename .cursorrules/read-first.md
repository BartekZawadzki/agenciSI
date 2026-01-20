# 📖 READ FIRST FRAGMENT

> **Fragment promptu wymuszający czytanie dokumentacji przed działaniem**

## 🎯 Szablon

```
Przeczytaj najpierw następujące pliki:
- .ai/rules.md
- doc/[ODPOWIEDNIA_DOKUMENTACJA].md
- [INNE_RELEVANTNE_PLIKI]

Opisz:
1. Co zrozumiałeś z dokumentacji?
2. Jakie pliki będziesz modyfikował?
3. Jakie założenia przyjmujesz?
4. Jakie ograniczenia widzisz?

Dopiero po opisie przejdź do implementacji.
```

---

## 📝 Przykłady użycia

### Przykład 1: Z Database Agent

```
Przeczytaj najpierw:
- .ai/rules.md
- doc/database-schema.md
- doc/decisions.md (sekcja Database)

Opisz:
1. Co zrozumiałeś z schematu bazy danych?
2. Jakie migracje będziesz tworzył?
3. Jakie założenia przyjmujesz?
4. Jakie ograniczenia widzisz?

Dopiero po opisie utwórz migrację.
```

### Przykład 2: Z API Agent

```
Przeczytaj najpierw:
- .ai/rules.md
- doc/api-contract.md (endpoint POST /api/auth/login)
- Istniejący auth middleware

Opisz:
1. Co zrozumiałeś z kontraktu API?
2. Jakie pliki będziesz modyfikował?
3. Jakie założenia przyjmujesz?
4. Jakie ograniczenia widzisz?

Dopiero po opisie zaimplementuj endpoint.
```

---

## 🔄 Pełny przykład

```
Działaj zgodnie z .ai/agents/db-agent.md.

Przeczytaj najpierw:
- .ai/rules.md
- doc/database-schema.md
- doc/decisions.md (sekcja Database)

Opisz:
1. Co zrozumiałeś z schematu bazy danych?
2. Jakie migracje będziesz tworzył?
3. Jakie założenia przyjmujesz?
4. Jakie ograniczenia widzisz?

Dopiero po opisie utwórz migrację dla tabeli users.
```

---

**💡 Wskazówka:** Ten fragment drastycznie zmniejsza halucynacje - zawsze go używaj!

