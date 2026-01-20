# 🤖 AI Agents System - Template Repository

> **Gotowy template do pracy z wieloma agentami AI w Cursor IDE - minimalizacja halucynacji**

## 🎯 O projekcie

Ten repozytorium zawiera kompletną strukturę do pracy z wieloma agentami AI w Cursor IDE, opartą na sprawdzonym modelu minimalizującym halucynacje.

## 📁 Struktura

```
.
├── .ai/                    # System agentów AI
│   ├── README.md           # Wprowadzenie do systemu
│   ├── rules.md            # Globalne zasady anty-halucynacyjne
│   ├── workflow.md         # Proces pracy z agentami
│   ├── examples.md         # Przykłady pytań do agentów
│   ├── agentList.md        # Lista wszystkich agentów
│   ├── prompts/            # Biblioteka promptów
│   ├── checklists/         # Biblioteka checklistów
│   └── agents/             # Definicje agentów (21 agentów)
│       ├── architect.md
│       ├── db-agent.md
│       ├── auth-agent.md
│       ├── api-agent.md
│       ├── frontend-agent.md
│       ├── qa-agent.md
│       ├── devops-agent.md
│       ├── documentation-agent.md
│       ├── performance-agent.md
│       └── security-agent.md
└── doc/                    # Dokumentacja (Single Source of Truth)
    ├── architecture.md     # Architektura systemu
    ├── api-contract.md     # Kontrakty API
    ├── database-schema.md  # Schemat bazy danych
    ├── decisions.md        # Decyzje techniczne (ADR)
    ├── HowToDoc.md         # Jak wypełniać dokumentację
    ├── ENVIRONMENT.md      # Konfiguracja środowisk
    ├── DEPLOYMENT.md       # Proces deploymentu
    ├── TESTING.md          # Strategia testowania
    ├── SECURITY.md         # Polityka bezpieczeństwa
    └── CHANGELOG.md        # Historia zmian
```

## 🚀 Quick Start

### 1. Sklonuj lub skopiuj strukturę

```bash
# Jeśli używasz jako template
git clone <this-repo> your-project
cd your-project

# Lub skopiuj foldery .ai/ i doc/ do swojego projektu
```

### 2. Przeczytaj dokumentację

- [`.ai/README.md`](.ai/README.md) - Wprowadzenie do systemu
- [`.ai/rules.md`](.ai/rules.md) - Zasady anty-halucynacyjne
- [`.ai/workflow.md`](.ai/workflow.md) - Proces pracy
- [`.ai/examples.md`](.ai/examples.md) - Przykłady pytań
- [`doc/HowToDoc.md`](doc/HowToDoc.md) - Jak wypełniać dokumentację

### 3. Wypełnij dokumentację

Zacznij od `doc/decisions.md` - zobacz [`doc/HowToDoc.md`](doc/HowToDoc.md) dla szczegółów.

### 4. Rozpocznij pracę z agentami

Zobacz [`.ai/examples.md`](.ai/examples.md) dla konkretnych przykładów.

## 🤖 Dostępni agenty (21 agentów)

### Agenty podstawowe (6)
1. **👑 Architect** - Ty (decyzje, dokumentacja)
2. **🧱 Database Agent** - Schematy, migracje
3. **🔐 Auth & Security Agent** - Autentykacja, bezpieczeństwo
4. **🌐 API Agent** - Endpointy, routing
5. **🎨 Frontend UI Agent** - Komponenty, formularze
6. **🧪 Test & QA Agent** - Testy, review

### Agenty wspierające (4)
7. **🚀 DevOps Agent** - Docker, CI/CD, infrastruktura
8. **📚 Documentation Agent** - Dokumentacja techniczna
9. **⚡ Performance Agent** - Optymalizacja wydajności
10. **🔒 Security Agent** - Security audit, improvements

### Agenty specjalistyczne (12)
11. **🔔 Notification Agent** - Systemy powiadomień
12. **🔗 Integration Agent** - Integracje z zewnętrznymi API
13. **🔄 Migration Agent** - Zarządzanie migracjami DB
14. **⚙️ CI/CD Engineer Agent** - GitHub Actions, GitLab CI
15. **🗄️ Database Designer Agent** - Projektowanie schematów DB
16. **🎨 UX/UI Analyst Agent** - Analiza zgodności z design systemem
17. **🏛️ System Architect Agent AI** - Analiza architektury, diagramy Mermaid
18. **🔒 Security Auditor Agent** - Wykrywanie podatności
19. **🐛 Bug Hunter Agent** - Analiza logów błędów
20. **🔄 Legacy Code Migrator Agent** - Migracja starego kodu
21. **🎯 Prompt Engineer Agent** - Optymalizacja promptów (Meta-Agent)
22. **📝 Doc Generator Agent** - Generowanie dokumentacji w doc/

**Zobacz pełną listę:** [`.ai/agentList.md`](.ai/agentList.md)

## 📚 Dokumentacja

### System agentów
- [`.ai/README.md`](.ai/README.md) - Wprowadzenie
- [`.ai/rules.md`](.ai/rules.md) - Zasady
- [`.ai/workflow.md`](.ai/workflow.md) - Workflow
- [`.ai/examples.md`](.ai/examples.md) - Przykłady pytań
- [`.ai/agentList.md`](.ai/agentList.md) - Lista wszystkich agentów
- [`.ai/CURSOR_COMPATIBILITY.md`](.ai/CURSOR_COMPATIBILITY.md) - Zgodność z Cursor
- [`.ai/prompts/`](.ai/prompts/) - Biblioteka promptów
- [`.ai/checklists/`](.ai/checklists/) - Biblioteka checklistów

### Dokumentacja projektu
- [`doc/HowToDoc.md`](doc/HowToDoc.md) - Jak wypełniać doc/
- [`doc/architecture.md`](doc/architecture.md) - Architektura
- [`doc/decisions.md`](doc/decisions.md) - Decyzje techniczne
- [`doc/api-contract.md`](doc/api-contract.md) - Kontrakty API
- [`doc/database-schema.md`](doc/database-schema.md) - Schemat DB
- [`doc/ENVIRONMENT.md`](doc/ENVIRONMENT.md) - Konfiguracja środowisk
- [`doc/DEPLOYMENT.md`](doc/DEPLOYMENT.md) - Proces deploymentu
- [`doc/TESTING.md`](doc/TESTING.md) - Strategia testowania
- [`doc/SECURITY.md`](doc/SECURITY.md) - Polityka bezpieczeństwa
- [`doc/CHANGELOG.md`](doc/CHANGELOG.md) - Historia zmian

## 🎯 Złota zasada

**AI ≠ autor, AI = wykonawca**

- **TY** = architekt, reviewer, integrator
- **AI** = wykonawca w ściśle określonym zakresie

## 📌 Single Source of Truth (SSOT)

Wszystkie decyzje, kontrakty i schematy w folderze `doc/`:
- `doc/decisions.md` - decyzje techniczne
- `doc/architecture.md` - architektura
- `doc/api-contract.md` - kontrakty API
- `doc/database-schema.md` - schemat DB
- `doc/ENVIRONMENT.md` - konfiguracja środowisk
- `doc/DEPLOYMENT.md` - proces deploymentu
- `doc/TESTING.md` - strategia testowania
- `doc/SECURITY.md` - polityka bezpieczeństwa
- `doc/CHANGELOG.md` - historia zmian

**Agent nie może zgadywać – musi czytać.**

## 🔄 Jak używać jako template

### Opcja 1: GitHub Template

1. Kliknij "Use this template" na GitHub
2. Utwórz nowe repozytorium
3. Sklonuj do swojego projektu

### Opcja 2: Submodule

```bash
git submodule add <this-repo> .ai-template
# Skopiuj .ai/ i doc/ do głównego projektu
```

### Opcja 3: Kopiowanie

Po prostu skopiuj foldery `.ai/` i `doc/` do każdego nowego projektu.

## ⚠️ Ważne

- Dokumentacja PRZED implementacją
- Jeden agent = jedna odpowiedzialność
- Zawsze zaznaczaj `.ai/rules.md` + agenta + dokumentację
- Używaj konkretnych przykładów z `.ai/examples.md`

## 📝 Licencja

Użyj zgodnie z potrzebami - to template do pracy z AI agentami.

---

**Powodzenia! 🚀**

