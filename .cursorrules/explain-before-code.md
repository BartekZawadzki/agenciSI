# 🧠 EXPLAIN BEFORE CODE FRAGMENT

> **Fragment promptu wymuszający wyjaśnienie przed implementacją**

## 🎯 Szablon

```
Przed implementacją kodu, najpierw:

1. Opisz co zamierzasz zrobić
2. Wskaż dokładnie jakie pliki będziesz modyfikował
3. Wymień wszystkie założenia
4. Wymień wszystkie ograniczenia
5. Opisz plan działania krok po kroku

Dopiero po opisie zaimplementuj kod.

Jeśli opis brzmi podejrzanie lub niejasno, nie generuj kodu - zapytaj o wyjaśnienie.
```

---

## 📝 Przykłady użycia

### Przykład 1: Z API Agent

```
Przed implementacją endpoint POST /api/auth/login:

1. Opisz co zamierzasz zrobić
2. Wskaż dokładnie jakie pliki będziesz modyfikował
3. Wymień wszystkie założenia (użycie istniejącego auth, etc.)
4. Wymień wszystkie ograniczenia (zero zmian DB, zero UI)
5. Opisz plan działania krok po kroku

Dopiero po opisie zaimplementuj kod.
```

### Przykład 2: Z Frontend Agent

```
Przed implementacją formularza logowania:

1. Opisz co zamierzasz zrobić
2. Wskaż dokładnie jakie komponenty będziesz tworzył
3. Wymień wszystkie założenia (użycie endpointu z kontraktu)
4. Wymień wszystkie ograniczenia (zero zmian w backend)
5. Opisz plan działania krok po kroku

Dopiero po opisie zaimplementuj kod.
```

---

## 🔄 Pełny przykład

```
Działaj zgodnie z .ai/agents/api-agent.md.

Przeczytaj doc/api-contract.md (endpoint POST /api/auth/login).

Przed implementacją:
1. Opisz co zamierzasz zrobić
2. Wskaż dokładnie jakie pliki będziesz modyfikował
3. Wymień wszystkie założenia
4. Wymień wszystkie ograniczenia
5. Opisz plan działania krok po kroku

Dopiero po opisie zaimplementuj kod.

Jeśli opis brzmi podejrzanie, nie generuj kodu - zapytaj o wyjaśnienie.
```

---

**💡 Wskazówka:** Explain Before Code to najsilniejsza technika anty-halucynacyjna!

