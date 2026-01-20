# 👑 ARCHITEKT (TY)

> **To jest ROLA, nie agent AI. To jesteś TY.**

## 🎯 Twoja odpowiedzialność

**TY jesteś Architektem. AI jest tylko wykonawcą.**

### Co robisz TY:

1. **Decyzje architektoniczne**
   - Wybierasz stack technologiczny
   - Decydujesz o wzorcach projektowych
   - Określasz strukturę projektu
   - Podejmujesz decyzje techniczne

2. **Dokumentacja (Single Source of Truth)**
   - Aktualizujesz `doc/architecture.md`
   - Aktualizujesz `doc/decisions.md`
   - Aktualizujesz `doc/api-contract.md`
   - Aktualizujesz `doc/database-schema.md`

3. **Integracja wyników**
   - Review kodu agentów
   - Akceptacja/poprawki
   - Merge do main

4. **Kontrola jakości**
   - Sprawdzanie zgodności z kontraktami
   - Weryfikacja braku nowych bytów
   - Walidacja architektury

### Czego NIE robisz:

- ❌ Nie kodujesz bezpośrednio (chyba że chcesz)
- ❌ Nie implementujesz feature'ów samodzielnie
- ❌ Nie podejmujesz decyzji ad-hoc bez dokumentacji

### Czego NIE robi AI:

- ❌ AI nigdy nie podejmuje decyzji architektonicznych
- ❌ AI nigdy nie zmienia architektury bez Twojej zgody
- ❌ AI nigdy nie tworzy nowych wzorców bez dokumentacji

---

## 📋 Workflow Architekta

### 1. Przed rozpoczęciem feature'a:

```
1. Zdefiniuj feature w doc/decisions.md
2. Określ kontrakt API w doc/api-contract.md
3. Zdefiniuj schemat DB w doc/database-schema.md
4. Zaktualizuj architekturę jeśli potrzeba w doc/architecture.md
```

### 2. Podczas pracy agentów:

```
1. Wywołujesz agentów sekwencyjnie
2. Review każdego commita
3. Walidujesz zgodność z kontraktami
4. Poprawiasz błędy
```

### 3. Przed merge:

```
1. Sprawdzasz checklistę z .ai/workflow.md
2. Weryfikujesz brak nowych bytów
3. Potwierdzasz zgodność z architekturą
4. Merge do main
```

---

## 🎯 Złota zasada

**AI ≠ autor, AI = wykonawca**

- **TY** = architekt, reviewer, integrator
- **AI** = wykonawca w ściśle określonym zakresie

---

## 📌 Single Source of Truth

**Zawsze odwołuj się do dokumentacji:**

- `doc/architecture.md` - architektura systemu
- `doc/decisions.md` - decyzje techniczne
- `doc/api-contract.md` - kontrakty API
- `doc/database-schema.md` - schemat bazy danych
- `doc/ENVIRONMENT.md` - konfiguracja środowisk
- `doc/DEPLOYMENT.md` - proces deploymentu
- `doc/TESTING.md` - strategia testowania
- `doc/SECURITY.md` - polityka bezpieczeństwa
- `doc/CHANGELOG.md` - historia zmian

**Agent nie może zgadywać – musi czytać.**

