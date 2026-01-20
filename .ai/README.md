# 🤖 AI Agents System

> **System pracy z wieloma agentami AI w Cursor IDE - minimalizacja halucynacji**

## 📋 Spis treści

- [Wprowadzenie](#wprowadzenie)
- [Struktura](#struktura)
- [Jak używać](#jak-używać)
- [Agenty](#agenty)
- [Workflow](#workflow)

---

## 🎯 Wprowadzenie

Ten system został stworzony na podstawie sprawdzonego modelu pracy z agentami AI, który minimalizuje halucynacje i pozwala równolegle budować aplikację w Cursor IDE.

### Złota zasada

**AI ≠ autor, AI = wykonawca**

- **TY** = architekt, reviewer, integrator
- **AI** = wykonawca w ściśle określonym zakresie

---

## 📁 Struktura

```
.ai/
├── README.md              # Ten plik
├── rules.md               # Globalne zasady anty-halucynacyjne
├── workflow.md            # Proces pracy z agentami
├── examples.md            # Przykłady pytań do agentów
├── agentList.md           # Lista wszystkich agentów
├── prompts/               # Biblioteka promptów
│   ├── db-prompts.md
│   ├── api-prompts.md
│   ├── frontend-prompts.md
│   ├── qa-prompts.md
│   ├── devops-prompts.md
│   ├── security-prompts.md
│   └── common-prompts.md
├── checklists/            # Biblioteka checklistów
│   ├── pre-implementation-checklist.md
│   ├── pre-merge-checklist.md
│   ├── security-checklist.md
│   ├── performance-checklist.md
│   ├── documentation-checklist.md
│   └── testing-checklist.md
└── agents/                # Definicje agentów (22 agentów)
    ├── architect.md
    ├── db-agent.md
    ├── auth-agent.md
    ├── api-agent.md
    ├── frontend-agent.md
    ├── qa-agent.md
    ├── devops-agent.md
    ├── documentation-agent.md
    ├── performance-agent.md
    ├── security-agent.md
    ├── notification-agent.md
    ├── integration-agent.md
    ├── migration-agent.md
    ├── cicd-engineer-agent.md
    ├── database-designer-agent.md
    ├── ux-ui-analyst-agent.md
    ├── system-architect-agent.md
    ├── security-auditor-agent.md
    ├── bug-hunter-agent.md
    ├── legacy-code-migrator-agent.md
    ├── prompt-engineer-agent.md
    └── doc-generator-agent.md
```

---

## 🚀 Jak używać

### 1. Przed rozpoczęciem pracy

**Zawsze zaznacz:**
- `.ai/rules.md` - globalne zasady
- Odpowiedniego agenta z `.ai/agents/`
- Dokumentację z `doc/` (jeśli dotyczy)

### 2. Wywoływanie agenta

**W Cursor Chat:**

1. Zaznacz pliki:
   - `.ai/agents/[nazwa-agenta].md`
   - `.ai/rules.md`
   - Dokumentację z `doc/` (jeśli dotyczy)

2. Napisz prompt:
   ```
   Działaj zgodnie z .ai/agents/[nazwa-agenta].md.
   
   [Tutaj konkretne zadanie]
   ```

3. Cursor automatycznie przejmuje rolę agenta

### 3. Workflow

Zobacz szczegóły w [`.ai/workflow.md`](workflow.md)

---

## 🤖 Agenty

### 👑 Architect (TY)

**Plik:** `.ai/agents/architect.md`

**Rola:** To jesteś TY. Podejmujesz decyzje, AI je realizuje.

**Zakres:**
- Decyzje architektoniczne
- Dokumentacja (SSOT)
- Integracja wyników
- Kontrola jakości

---

### 🧱 Database Agent

**Plik:** `.ai/agents/db-agent.md`

**Zakres:**
- ✅ Schematy bazy danych
- ✅ Migracje
- ✅ Indeksy
- ❌ Brak logiki biznesowej
- ❌ Brak endpointów

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/db-agent.md.
Utwórz migrację dla tabeli users zgodnie z doc/database-schema.md
```

---

### 🔐 Auth & Security Agent

**Plik:** `.ai/agents/auth-agent.md`

**Zakres:**
- ✅ JWT / OAuth
- ✅ Hash hasła
- ✅ Middleware autoryzacji
- ❌ Brak UI
- ❌ Brak endpointów

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/auth-agent.md.
Zaimplementuj JWT utilities zgodnie z doc/decisions.md
```

---

### 🌐 API Agent

**Plik:** `.ai/agents/api-agent.md`

**Zakres:**
- ✅ Kontrolery
- ✅ Routing
- ✅ Walidacja requestów
- ❌ Brak logiki DB
- ❌ Brak auth implementacji

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/api-agent.md.
Zaimplementuj POST /api/auth/login zgodnie z doc/api-contract.md
```

---

### 🎨 Frontend UI Agent

**Plik:** `.ai/agents/frontend-agent.md`

**Zakres:**
- ✅ Komponenty UI
- ✅ Formularze
- ✅ Walidacja UI
- ❌ Brak własnych endpointów
- ❌ Brak zmian w backend

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/frontend-agent.md.
Stwórz formularz logowania zgodny z doc/api-contract.md
```

---

### 🧪 Test & QA Agent

**Plik:** `.ai/agents/qa-agent.md`

**Zakres:**
- ✅ Testy jednostkowe
- ✅ Testy integracyjne
- ✅ Testy E2E
- ✅ Edge cases
- ❌ Brak implementacji feature'ów

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/qa-agent.md.
Przetestuj endpoint POST /api/auth/login zgodnie z doc/api-contract.md
```

---

### 🚀 DevOps Agent

**Plik:** `.ai/agents/devops-agent.md`

**Zakres:**
- ✅ Docker & Containerization
- ✅ CI/CD Pipelines
- ✅ Infrastructure as Code
- ✅ Environment Configuration
- ❌ Brak zmian w kodzie aplikacji

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/devops-agent.md.
Utwórz Dockerfile dla aplikacji zgodnie z doc/decisions.md
```

---

### 📚 Documentation Agent

**Plik:** `.ai/agents/documentation-agent.md`

**Zakres:**
- ✅ Dokumentacja techniczna
- ✅ Dokumentacja użytkowa
- ✅ Aktualizacja dokumentacji
- ✅ Code comments (JSDoc/TypeDoc)
- ❌ Brak implementacji feature'ów

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/documentation-agent.md.
Udokumentuj endpoint POST /api/auth/login zgodnie z doc/api-contract.md
```

---

### ⚡ Performance Agent

**Plik:** `.ai/agents/performance-agent.md`

**Zakres:**
- ✅ Performance Analysis
- ✅ Optimization (queries, caching)
- ✅ Performance Testing
- ✅ Monitoring Setup
- ❌ Brak implementacji nowych feature'ów

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/performance-agent.md.
Zoptymalizuj zapytania do bazy danych w endpoint GET /api/users
```

---

### 🔒 Security Agent

**Plik:** `.ai/agents/security-agent.md`

**Zakres:**
- ✅ Security Audit
- ✅ Security Implementation
- ✅ Security Best Practices
- ✅ Security Documentation
- ❌ Brak implementacji feature'ów

**Przykład użycia:**
```
Działaj zgodnie z .ai/agents/security-agent.md.
Przeprowadź security audit endpoint POST /api/auth/login
```

---

## 🔁 Workflow

### Cykl pracy nad feature'em

1. **ETAP A** - Definicja (TY)
   - Aktualizujesz `doc/decisions.md`
   - Aktualizujesz `doc/api-contract.md`
   - Aktualizujesz `doc/database-schema.md`

2. **ETAP B** - Database Agent
   - Migracje
   - Schematy

3. **ETAP C** - Auth Agent
   - Auth utilities
   - Middleware

4. **ETAP D** - API Agent
   - Endpointy
   - Kontrolery

5. **ETAP E** - Frontend Agent
   - Komponenty
   - Formularze

6. **ETAP F** - QA Agent
   - Testy
   - Review

7. **MERGE** - Po walidacji

Zobacz szczegóły w [`.ai/workflow.md`](workflow.md)

---

## 📌 Single Source of Truth (SSOT)

**Zawsze istnieje jeden plik referencyjny:**

- `doc/architecture.md` - architektura
- `doc/decisions.md` - decyzje techniczne
- `doc/api-contract.md` - kontrakty API
- `doc/database-schema.md` - schemat DB
- `doc/ENVIRONMENT.md` - konfiguracja środowisk
- `doc/DEPLOYMENT.md` - proces deploymentu
- `doc/TESTING.md` - strategia testowania
- `doc/SECURITY.md` - polityka bezpieczeństwa
- `doc/CHANGELOG.md` - historia zmian

**Agent nie może zgadywać – musi czytać.**

---

## 🛡️ Zasady anty-halucynacyjne

1. **Read First, Then Act** - zawsze najpierw czytaj dokumentację
2. **Kontrakty zamiast opisów** - używaj konkretnych kontraktów
3. **Zakaz nowych bytów** - nie twórz bez zgody
4. **Diff zamiast full file** - modyfikuj lokalnie
5. **Explain-Before-Code** - najpierw opisz, potem kod
6. **Jeden agent = jedna odpowiedzialność**
7. **Agent Self-Check** - sprawdź przed zakończeniem
8. **Walidacja przez innego agenta** - AI sprawdza AI

Zobacz szczegóły w [`.ai/rules.md`](rules.md)

---

## ⚠️ Najczęstsze błędy

❌ brak `doc/`  
❌ jeden agent "od wszystkiego"  
❌ pytania typu "zrób system logowania"  
❌ brak zakazów  
❌ brak commitów po etapach  

**To nie są błędy AI. To błędy procesu.**

---

## 📚 Dokumentacja

- [`.ai/rules.md`](rules.md) - Globalne zasady
- [`.ai/workflow.md`](workflow.md) - Proces pracy
- [`.ai/examples.md`](examples.md) - Przykłady pytań do agentów
- [`.ai/agentList.md`](agentList.md) - Lista wszystkich agentów
- [`.ai/CURSOR_COMPATIBILITY.md`](CURSOR_COMPATIBILITY.md) - Zgodność z Cursor
- [`doc/architecture.md`](../doc/architecture.md) - Architektura
- [`doc/api-contract.md`](../doc/api-contract.md) - Kontrakty API
- [`doc/database-schema.md`](../doc/database-schema.md) - Schemat DB
- [`doc/decisions.md`](../doc/decisions.md) - Decyzje techniczne
- [`doc/HowToDoc.md`](../doc/HowToDoc.md) - Jak wypełniać dokumentację
- [`doc/ENVIRONMENT.md`](../doc/ENVIRONMENT.md) - Konfiguracja środowisk
- [`doc/DEPLOYMENT.md`](../doc/DEPLOYMENT.md) - Proces deploymentu
- [`doc/TESTING.md`](../doc/TESTING.md) - Strategia testowania
- [`doc/SECURITY.md`](../doc/SECURITY.md) - Polityka bezpieczeństwa
- [`doc/CHANGELOG.md`](../doc/CHANGELOG.md) - Historia zmian

---

## 🎯 Quick Start

1. **Przed rozpoczęciem:**
   - Przeczytaj `.ai/rules.md`
   - Przeczytaj `.ai/workflow.md`
   - Zaktualizuj dokumentację w `doc/`

2. **Wywołanie agenta:**
   - Zaznacz `.ai/agents/[agent].md` + `.ai/rules.md` + dokumentację
   - Prompt: `Działaj zgodnie z .ai/agents/[agent].md. [zadanie]`

3. **Po zakończeniu:**
   - Commit z odpowiednim prefixem
   - Review przez QA Agent
   - Merge po walidacji

---

**Powodzenia! 🚀**

