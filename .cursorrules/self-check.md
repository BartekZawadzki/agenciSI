# ✅ SELF-CHECK FRAGMENT

> **Fragment promptu wymuszający self-check przed zakończeniem**

## 🎯 Szablon

```
Przed zakończeniem zadania, wykonaj self-check:

1. Czy nie stworzyłeś nowych bytów bez zgody architekta?
2. Czy działasz zgodnie z SSOT (odwołujesz się do dokumentacji)?
3. Czy nie przekroczyłeś zakresu odpowiedzialności agenta?
4. Czy kod jest zgodny z kontraktami z doc/?
5. Czy wszystkie zakazy są respektowane?
6. Czy nie zmodyfikowałeś plików poza zakresem?

Zgłoś wszystkie problemy przed zakończeniem.
```

---

## 📝 Przykłady użycia

### Przykład 1: Z Database Agent

```
Przed zakończeniem, wykonaj self-check:

1. Czy nie stworzyłeś endpointów?
2. Czy nie dodałeś logiki biznesowej?
3. Czy migracja jest zgodna z doc/database-schema.md?
4. Czy rollback script jest gotowy?
5. Czy nie zmodyfikowałeś plików poza DB?

Zgłoś wszystkie problemy.
```

### Przykład 2: Z API Agent

```
Przed zakończeniem, wykonaj self-check:

1. Czy endpoint jest zgodny z doc/api-contract.md?
2. Czy używasz istniejącego auth middleware?
3. Czy nie modyfikujesz schematu DB?
4. Czy nie tworzysz UI?
5. Czy walidacja jest kompletna?

Zgłoś wszystkie problemy.
```

---

## 🔄 Pełny przykład

```
Działaj zgodnie z .ai/agents/api-agent.md.

[ZADANIE]

Przed zakończeniem, wykonaj self-check:
1. Czy nie stworzyłeś nowych bytów?
2. Czy działasz zgodnie z SSOT?
3. Czy nie przekroczyłeś zakresu odpowiedzialności?
4. Czy kod jest zgodny z kontraktami?
5. Czy wszystkie zakazy są respektowane?

Zgłoś wszystkie problemy przed zakończeniem.
```

---

**💡 Wskazówka:** Self-check zapobiega błędom i halucynacjom - zawsze go używaj!

