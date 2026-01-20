# 🔁 WORKFLOW PRACY Z WIELOMA AGENTAMI

## 🧠 POZIOM 0 – MODEL MYŚLOWY

### Jak naprawdę pracuje się z agentami w Cursorze

- Cursor **nie uruchamia** agentów równolegle
- Ty **sekwencyjnie** wywołujesz różne role
- Każdy agent:
  - czyta te same dokumenty
  - ma inne zakazy
  - wykonuje jedną wąską pracę

**To jest symulacja zespołu, a nie automatyzacja zespołu.**

---

## 🏗️ POZIOM 1 – SETUP PROJEKTU (robi się raz)

### Struktura repozytorium (MUST HAVE)

```
projekt/
├── .ai/
│   ├── rules.md          # Globalne zasady
│   ├── workflow.md        # Ten plik
│   ├── examples.md        # Przykłady pytań
│   ├── agentList.md       # Lista agentów
│   ├── prompts/           # Biblioteka promptów
│   ├── checklists/        # Biblioteka checklistów
│   └── agents/            # 22 agentów
│       ├── architect.md
│       ├── db-agent.md
│       ├── auth-agent.md
│       ├── api-agent.md
│       ├── frontend-agent.md
│       ├── qa-agent.md
│       └── ... (16 więcej)
├── .cursorrules/          # Szablony promptów
│   ├── README.md
│   ├── base-prompt.md
│   ├── read-first.md
│   ├── explain-before-code.md
│   ├── self-check.md
│   ├── ssot-references.md
│   ├── agent-context.md
│   └── complete-template.md
└── doc/
    ├── architecture.md
    ├── api-contract.md
    ├── database-schema.md
    ├── decisions.md
    ├── HowToDoc.md
    ├── ENVIRONMENT.md
    ├── DEPLOYMENT.md
    ├── TESTING.md
    ├── SECURITY.md
    └── CHANGELOG.md
```

**👉 `.ai/` = mózg projektu**  
**👉 `doc/` = prawo projektu**

### Co robi TY (rola ARCHITEKTA)

**Tylko Ty:**
- decydujesz o architekturze
- decydujesz o stacku
- aktualizujesz `doc/`

**AI:**
- nigdy nie podejmuje decyzji
- tylko je realizuje

---

## 🔁 POZIOM 2 – CYKL PRACY NAD JEDNYM FEATUREM

### 🔹 ETAP A – DEFINICJA FEATURE'A (bez AI)

**Ty tworzysz/aktualizujesz:**

#### 📄 `doc/decisions.md`
- czy JWT
- czy refresh token
- czy sesje
- itp.

#### 📄 `doc/api-contract.md`
- endpointy
- request/response
- status codes
- error handling

#### 📄 `doc/database-schema.md`
- tabela user
- pola auth
- relacje

**❗ Bez tego AI nie rusza**

---

### 🔹 ETAP B – AGENT DB

**🎯 Cel:** Przygotować bazę danych pod feature.

**Co zaznaczasz w Cursorze:**
- `.ai/agents/db-agent.md`
- `.ai/rules.md`
- `doc/database-schema.md`
- pliki migracji

**Prompt:**
```
Działaj zgodnie z .ai/agents/db-agent.md.
Przeczytaj doc/database-schema.md i zaimplementuj migrację.
```

**Wynik:**
- migracja
- indeksy
- zero endpointów

**👉 Commit:** `feat(db): user auth schema`

---

### 🔹 ETAP C – AGENT AUTH

**🎯 Cel:** Zaimplementować mechanizmy bezpieczeństwa.

**Kontekst:**
- schema już istnieje
- API jeszcze nie

**Co zaznaczasz:**
- `.ai/agents/auth-agent.md`
- `doc/`
- `backend/auth/`

**Prompt:**
```
Działaj zgodnie z .ai/agents/auth-agent.md.
Zaimplementuj JWT i hashowanie haseł zgodnie z doc/decisions.md.
```

**Wynik:**
- hash hasła
- JWT util
- middleware

**👉 Commit:** `feat(auth): jwt and password hashing`

---

### 🔹 ETAP D – AGENT API

**🎯 Cel:** Połączyć DB + AUTH w endpoint.

**Co zaznaczasz:**
- `.ai/agents/api-agent.md`
- auth code
- `doc/api-contract.md`

**Prompt:**
```
Działaj zgodnie z .ai/agents/api-agent.md.
Zaimplementuj endpoint POST /api/auth/login zgodnie z doc/api-contract.md.
```

**Wynik:**
- controller
- walidacja
- obsługa błędów

**👉 Commit:** `feat(api): login endpoint`

---

### 🔹 ETAP E – AGENT FRONTEND

**🎯 Cel:** UI zgodne z kontraktem.

**Co zaznaczasz:**
- `.ai/agents/frontend-agent.md`
- `doc/api-contract.md`
- `frontend/`

**Prompt:**
```
Działaj zgodnie z .ai/agents/frontend-agent.md.
Stwórz formularz logowania zgodny z doc/api-contract.md.
```

**Wynik:**
- form
- walidacja
- obsługa błędów

**👉 Commit:** `feat(ui): login form`

---

### 🔹 ETAP F – AGENT QA

**🎯 Cel:** Złapać błędy, edge case.

**Co zaznaczasz:**
- `.ai/agents/qa-agent.md`
- całość feature'a

**Prompt:**
```
Działaj zgodnie z .ai/agents/qa-agent.md.
Przetestuj cały feature logowania i znajdź błędy.
```

**👉 Poprawki → nowe commity**

---

## 🔄 POZIOM 3 – WALIDACJA I MERGE

### Checklista przed merge:

- [ ] API zgodne z kontraktem (`doc/api-contract.md`)
- [ ] brak nowych bytów
- [ ] brak zmiany architektury
- [ ] testy przechodzą (zgodnie z `doc/TESTING.md`)
- [ ] Security audit passed (zgodnie z `doc/SECURITY.md`)
- [ ] QA zatwierdził
- [ ] Dokumentacja zaktualizowana (jeśli potrzeba)

**👉 Merge do main**

**Po merge:**
- Zaktualizuj `doc/CHANGELOG.md` z nowymi zmianami

---

## 🧪 POZIOM 4 – AI REVIEW (opcjonalnie PRO)

**Po merge:**
- odpala się QA Agenta jeszcze raz
- ale już na main
- jako audyt

---

## ⚠️ NAJCZĘSTSZE BŁĘDY

❌ brak `doc/`  
❌ jeden agent "od wszystkiego"  
❌ pytania typu "zrób system logowania"  
❌ brak zakazów  
❌ brak commitów po etapach  
❌ brak aktualizacji `doc/CHANGELOG.md` po release  
❌ brak konfiguracji środowisk w `doc/ENVIRONMENT.md`  
❌ brak dokumentacji deploymentu w `doc/DEPLOYMENT.md`  

**To nie są błędy AI. To błędy procesu.**

---

## 🧩 JAK TO SKALOWAĆ (duży projekt)

- więcej agentów
- mniejsze zadania
- twardsze kontrakty
- częstsze review

**AI uwielbia małe, zamknięte problemy.**

