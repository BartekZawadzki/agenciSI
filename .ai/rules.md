# 🛡️ GLOBALNE ZASADY ANTY-HALUCYNACYJNE

> **KRYTYCZNE**: Zawsze zaznaczaj ten plik przy pracy z agentami.

## 📌 1. Single Source of Truth (SSOT)

**Zasada**: Zawsze istnieje jeden plik referencyjny dla każdej decyzji.

- Agent **NIE MOŻE** zgadywać – musi czytać dokumentację
- Wszystkie decyzje architektoniczne w `doc/decisions.md`
- Wszystkie kontrakty API w `doc/api-contract.md`
- Wszystkie schematy DB w `doc/database-schema.md`
- Architektura w `doc/architecture.md`
- Konfiguracja środowisk w `doc/ENVIRONMENT.md`
- Proces deploymentu w `doc/DEPLOYMENT.md`
- Strategia testowania w `doc/TESTING.md`
- Polityka bezpieczeństwa w `doc/SECURITY.md`
- Historia zmian w `doc/CHANGELOG.md`

**W Cursor:**
- Zawsze zaznacz pliki referencyjne + prompt
- Odwołuj się do nich wprost w promptach

## 📌 2. Kontrakty zamiast opisów

**❌ ŹLE:**
```
"Stwórz endpoint logowania"
```

**✅ DOBRZE:**
```
"Zaimplementuj POST /api/auth/login zgodnie z doc/api-contract.md"
```

**Zasada**: Im mniej interpretacji, tym mniej halucynacji.

## 📌 3. Read First, Then Act

**Zawsze stosuj dwufazowy prompt:**

1. **Faza 1 - Czytanie:**
   ```
   "Przeczytaj doc/api-contract.md i doc/database-schema.md. 
   Opisz co zrozumiałeś i jakie pliki będziesz modyfikował."
   ```

2. **Faza 2 - Działanie:**
   ```
   "Teraz zaimplementuj zgodnie z tym co opisałeś."
   ```

To drastycznie zmniejsza fantazjowanie.

## 📌 4. Zakaz tworzenia nowych bytów

**Wprost pisz:**
```
"Nie twórz nowych plików, klas, funkcji bez mojej zgody.
Modyfikuj tylko istniejące pliki wskazane w dokumentacji."
```

LLMy uwielbiają "ulepiać" projekt bez pytania.

## 📌 5. Diff zamiast "full file"

**Zamiast:**
```
"Oto cały plik z moimi zmianami"
```

**Używaj:**
```
"Zmodyfikuj funkcję X w pliku Y, dodając walidację Z"
```

Cursor bardzo dobrze obsługuje lokalne zmiany → mniej przestrzeni na halucynacje.

## 📌 6. Explain-Before-Code (PRO)

**Każdy agent musi najpierw:**

1. Opisać co zrobi
2. Wskazać pliki
3. Wymienić założenia
4. Dopiero potem kod

Jeśli opis brzmi podejrzanie → nie generujesz kodu.

## 📌 7. Jeden agent = jedna odpowiedzialność

**Nigdy:**
- "Agent backendowy" (za dużo)
- "Agent frontendowy" (za dużo)

**Zawsze:**
- Agent DB Schema
- Agent Auth API
- Agent UI Form
- Agent Validation & Security
- Agent Test

## 📌 8. Agent Self-Check

**Na końcu każdego zadania:**

```
"Przed zakończeniem sprawdź:
1. Czy nie stworzyłeś nowych bytów?
2. Czy działasz zgodnie z SSOT?
3. Czy nie przekroczyłeś zakresu odpowiedzialności?
4. Czy kod jest zgodny z kontraktami?"
```

## 📌 9. Walidacja przez innego agenta

**Cykl iteracyjny:**
1. Architekt aktualizuje dokumenty
2. Agent A wykonuje task
3. Agent B waliduje wynik A
4. Ty akceptujesz/poprawiasz
5. Dopiero wtedy merge

**👉 AI sprawdza AI = 50–70% mniej błędów**

## 📌 10. Zakaz zmian architektury

**Agent NIGDY nie:**
- Zmienia architektury
- Tworzy nowych wzorców
- Podejmuje decyzji technicznych

**Agent ZAWSZE:**
- Realizuje decyzje z `doc/decisions.md`
- Działa zgodnie z `doc/architecture.md`
- Implementuje zgodnie z kontraktami

---

## 🚨 NAJCZĘSTSZE BŁĘDY (i dlaczego ludzie myślą, że AI halucynuje)

❌ brak `doc/`  
❌ jeden agent "od wszystkiego"  
❌ pytania typu "zrób system logowania"  
❌ brak zakazów  
❌ brak commitów po etapach  
❌ brak aktualizacji `doc/CHANGELOG.md` po release  
❌ brak konfiguracji środowisk w `doc/ENVIRONMENT.md`  
❌ brak dokumentacji deploymentu w `doc/DEPLOYMENT.md`  

**To nie są błędy AI. To błędy procesu.**

