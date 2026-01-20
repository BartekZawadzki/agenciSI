# 🔄 WSPÓLNE PROMPTY DLA WSZYSTKICH AGENTÓW

> **Uniwersalne prompty używane przez wszystkich agentów**

## 📋 Jak używać

Te prompty są wspólne dla wszystkich agentów. Używaj ich jako podstawy i dostosuj do konkretnego agenta.

---

## 🔹 Read First Pattern

### Prompt 1: Read First

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

Przeczytaj:
- doc/[ODPOWIEDNIA_DOKUMENTACJA].md
- Istniejący kod (jeśli dotyczy)

Opisz:
- Co zrozumiałeś z dokumentacji?
- Jakie pliki będziesz modyfikował?
- Jakie założenia?
- Jakie ograniczenia?

Dopiero po opisie przejdź do implementacji.
```

---

## 🔹 Explain Before Code

### Prompt 2: Explain Before Code

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

Przed implementacją:
1. Opisz co zrobisz
2. Wskaż pliki które zmodyfikujesz
3. Wymień założenia
4. Wymień ograniczenia

Dopiero potem zaimplementuj kod.

Jeśli opis brzmi podejrzanie, nie generuj kodu - zapytaj o wyjaśnienie.
```

---

## 🔹 Self-Check Pattern

### Prompt 3: Self-Check

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

Po zakończeniu zadania, przed zakończeniem sprawdź:
1. Czy nie stworzyłeś nowych bytów?
2. Czy działasz zgodnie z SSOT?
3. Czy nie przekroczyłeś zakresu odpowiedzialności?
4. Czy kod jest zgodny z kontraktami?
5. Czy wszystkie zakazy są respektowane?

Zgłoś wszystkie problemy.
```

---

## 🔹 Validation Pattern

### Prompt 4: Validation Request

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

Przeczytaj kod w plikach [PLIKI] i zweryfikuj:
- Zgodność z doc/[DOKUMENTACJA].md
- Zgodność z .ai/rules.md
- Zgodność z zakresem odpowiedzialności agenta
- Brak nowych bytów
- Brak przekroczenia zakazów

Zgłoś wszystkie niezgodności.
```

---

## 🔹 Documentation Update

### Prompt 5: Documentation Update Request

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

Przeanalizuj kod w plikach [PLIKI] i sprawdź:
- Czy dokumentacja w doc/ jest aktualna?
- Czy brakuje jakichś informacji w dokumentacji?
- Czy są niezgodności między kodem a dokumentacją?

Zgłoś wszystkie problemy (nie aktualizuj dokumentacji - to robi Architect).
```

---

## 🔹 Code Review Pattern

### Prompt 6: Code Review

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

Przeprowadź code review kodu w plikach [PLIKI]:
- Zgodność z .ai/rules.md
- Zgodność z zakresem odpowiedzialności
- Zgodność z kontraktami
- Quality issues
- Security issues
- Performance issues

Zgłoś wszystkie problemy z priorytetami.
```

---

## 📌 Template uniwersalny

```
Działaj zgodnie z .ai/agents/[NAZWA-AGENTA].md.

Przeczytaj:
- .ai/rules.md
- doc/[ODPOWIEDNIA_DOKUMENTACJA].md
- Istniejący kod (jeśli dotyczy)

[OPISZ KONKRETNE ZADANIE]

Pamiętaj:
- [Zakres odpowiedzialności agenta]
- [Zakazy]
- [Zgodność z dokumentacją]
- Read First, Then Act
- Explain Before Code
- Self-Check przed zakończeniem
```

