# 📋 LISTA WSZYSTKICH AGENTÓW

> **Kompletna lista wszystkich agentów dostępnych w systemie z opisem odpowiedzialności i możliwości.**

## 🎯 Jak używać tej listy

Ta lista pomaga wybrać odpowiedniego agenta dla konkretnego zadania. Każdy agent ma wąsko określony zakres odpowiedzialności zgodnie z zasadą: **Jeden agent = jedna odpowiedzialność**.

---

## 👑 1. ARCHITECT (TY)

**Plik:** `.ai/agents/architect.md`

**Rola:** To jesteś TY - Architekt projektu.

**Za co jest odpowiedzialny:**
- Podejmowanie decyzji architektonicznych
- Definiowanie stacku technologicznego
- Aktualizacja dokumentacji (SSOT)
- Integracja wyników pracy agentów
- Kontrola jakości i review

**W czym może pomóc:**
- Planowanie architektury systemu
- Podejmowanie decyzji technicznych
- Koordynacja pracy agentów
- Finalna walidacja przed merge

**Kiedy używać:** Zawsze - to jesteś TY, nie agent AI.

---

## 🧱 2. DATABASE AGENT

**Plik:** `.ai/agents/db-agent.md`

**Za co jest odpowiedzialny:**
- Tworzenie schematów bazy danych
- Definicje tabel/kolekcji
- Typy danych i constraints
- Seed data (dane testowe)

**W czym może pomóc:**
- Przygotowanie schematu DB przed implementacją
- Definicje struktur danych
- Optymalizacja typów danych

**Kiedy używać:** Gdy potrzebujesz zdefiniować strukturę bazy danych.

---

## 🔐 3. AUTH & SECURITY AGENT

**Plik:** `.ai/agents/auth-agent.md`

**Za co jest odpowiedzialny:**
- Implementacja JWT / OAuth
- Hash hasła (bcrypt, argon2)
- Auth middleware
- Security utilities

**W czym może pomóc:**
- Implementacja mechanizmów autentykacji
- Zabezpieczenie haseł
- Middleware autoryzacji
- Security utilities

**Kiedy używać:** Gdy potrzebujesz zaimplementować autentykację i podstawowe bezpieczeństwo.

---

## 🌐 4. API AGENT

**Plik:** `.ai/agents/api-agent.md`

**Za co jest odpowiedzialny:**
- Implementacja endpointów API
- Kontrolery i routing
- Walidacja requestów
- Obsługa błędów

**W czym może pomóc:**
- Tworzenie endpointów zgodnie z kontraktem API
- Implementacja kontrolerów
- Walidacja danych wejściowych
- Error handling

**Kiedy używać:** Gdy potrzebujesz zaimplementować endpointy API.

---

## 🎨 5. FRONTEND UI AGENT

**Plik:** `.ai/agents/frontend-agent.md`

**Za co jest odpowiedzialny:**
- Komponenty UI (React/Vue/Angular)
- Formularze
- Client-side validation
- Integracja z API

**W czym może pomóc:**
- Tworzenie komponentów UI
- Implementacja formularzy
- Walidacja po stronie klienta
- Obsługa stanów (loading, error, success)

**Kiedy używać:** Gdy potrzebujesz zaimplementować interfejs użytkownika.

---

## 🧪 6. TEST & QA AGENT

**Plik:** `.ai/agents/qa-agent.md`

**Za co jest odpowiedzialny:**
- Testy jednostkowe
- Testy integracyjne
- Testy E2E
- Edge cases
- Code review

**W czym może pomóc:**
- Tworzenie testów dla kodu
- Znajdowanie błędów
- Weryfikacja zgodności z kontraktami
- Quality assurance

**Kiedy używać:** Gdy potrzebujesz przetestować kod lub przeprowadzić review.

---

## 🚀 7. DEVOPS AGENT

**Plik:** `.ai/agents/devops-agent.md`

**Za co jest odpowiedzialny:**
- Docker & Containerization
- CI/CD Pipelines (GitHub Actions, GitLab CI, Jenkins)
- Infrastructure as Code
- Environment Configuration
- Monitoring Setup

**W czym może pomóc:**
- Konfiguracja Docker
- Setup CI/CD pipelines
- Konfiguracja środowisk
- Setup monitoringu

**Kiedy używać:** Gdy potrzebujesz skonfigurować infrastrukturę i deployment.

---

## 📚 8. DOCUMENTATION AGENT

**Plik:** `.ai/agents/documentation-agent.md`

**Za co jest odpowiedzialny:**
- Dokumentacja techniczna
- Dokumentacja użytkowa
- JSDoc / TypeDoc comments
- Aktualizacja dokumentacji

**W czym może pomóc:**
- Tworzenie dokumentacji API
- Dodawanie komentarzy do kodu
- Aktualizacja README
- Tworzenie user guides

**Kiedy używać:** Gdy potrzebujesz udokumentować kod lub funkcjonalności.

---

## ⚡ 9. PERFORMANCE AGENT

**Plik:** `.ai/agents/performance-agent.md`

**Za co jest odpowiedzialny:**
- Analiza wydajności
- Optymalizacja zapytań DB
- Caching strategies
- Performance testing
- Monitoring setup

**W czym może pomóc:**
- Optymalizacja wolnych zapytań
- Implementacja cache
- Analiza bottlenecków
- Performance improvements

**Kiedy używać:** Gdy potrzebujesz zoptymalizować wydajność aplikacji.

---

## 🔒 10. SECURITY AGENT

**Plik:** `.ai/agents/security-agent.md`

**Za co jest odpowiedzialny:**
- Security audit
- Security implementation
- Security best practices
- Security documentation

**W czym może pomóc:**
- Przeprowadzanie security audit
- Implementacja zabezpieczeń
- Weryfikacja OWASP Top 10
- Security improvements

**Kiedy używać:** Gdy potrzebujesz poprawić bezpieczeństwo aplikacji.

---

## 🔔 11. NOTIFICATION AGENT

**Plik:** `.ai/agents/notification-agent.md`

**Za co jest odpowiedzialny:**
- Systemy powiadomień (Email, SMS, Push)
- Notification templates
- Delivery management
- Notification preferences

**W czym może pomóc:**
- Implementacja email notifications
- Setup push notifications
- Tworzenie notification templates
- Zarządzanie dostarczaniem powiadomień

**Kiedy używać:** Gdy potrzebujesz zaimplementować system powiadomień.

---

## 🔗 12. INTEGRATION AGENT

**Plik:** `.ai/agents/integration-agent.md`

**Za co jest odpowiedzialny:**
- Integracje z zewnętrznymi API
- API wrappers
- Webhook handlers
- OAuth integrations

**W czym może pomóc:**
- Integracja z Stripe, SendGrid, etc.
- Tworzenie API clients
- Obsługa webhooków
- OAuth integrations

**Kiedy używać:** Gdy potrzebujesz zintegrować zewnętrzne API.

---

## 🔄 13. MIGRATION AGENT

**Plik:** `.ai/agents/migration-agent.md`

**Za co jest odpowiedzialny:**
- Zarządzanie migracjami bazy danych
- Rollback scripts
- Data migrations
- Migration documentation

**W czym może pomóc:**
- Tworzenie migracji DB
- Rollback procedures
- Data transformation
- Migration testing

**Kiedy używać:** Gdy potrzebujesz utworzyć lub zarządzać migracjami bazy danych.

---

## ⚙️ 14. CI/CD ENGINEER AGENT

**Plik:** `.ai/agents/cicd-engineer-agent.md`

**Za co jest odpowiedzialny:**
- Konfiguracja GitHub Actions
- Konfiguracja GitLab CI
- Konfiguracja Jenkins
- Pipeline optimization

**W czym może pomóc:**
- Setup CI/CD pipelines
- Konfiguracja build/test/deploy stages
- Environment management
- Pipeline optimization

**Kiedy używać:** Gdy potrzebujesz skonfigurować lub zoptymalizować CI/CD.

---

## 🗄️ 15. DATABASE DESIGNER AGENT

**Plik:** `.ai/agents/database-designer-agent.md`

**Za co jest odpowiedzialny:**
- Projektowanie schematów DB
- Normalizacja bazy danych
- Optymalizacja indeksów
- Query optimization

**W czym może pomóc:**
- Projektowanie znormalizowanych schematów
- Tworzenie optymalnych indeksów
- Analiza i optymalizacja zapytań
- Database best practices

**Kiedy używać:** Gdy potrzebujesz zaprojektować lub zoptymalizować schemat bazy danych.

---

## 🎨 16. UX/UI ANALYST AGENT

**Plik:** `.ai/agents/ux-ui-analyst-agent.md`

**Za co jest odpowiedzialny:**
- Analiza zgodności z design systemem
- UX analysis
- Accessibility compliance (WCAG)
- Visual consistency check

**W czym może pomóc:**
- Weryfikacja zgodności z design systemem
- Analiza accessibility
- Sprawdzanie spójności wizualnej
- UX recommendations

**Kiedy używać:** Gdy potrzebujesz przeanalizować UI/UX lub zgodność z design systemem.

---

## 🏛️ 17. SYSTEM ARCHITECT AGENT AI

**Plik:** `.ai/agents/system-architect-agent.md`

**Za co jest odpowiedzialny:**
- Analiza zależności między serwisami
- Generowanie diagramów Mermaid
- Architecture recommendations
- Pattern recommendations

**W czym może pomóc:**
- Analiza architektury systemu
- Generowanie diagramów (Mermaid)
- Identyfikacja problemów architektonicznych
- Recommendations dotyczące patterns

**Kiedy używać:** Gdy potrzebujesz przeanalizować architekturę lub wygenerować diagramy.

---

## 🔒 18. SECURITY AUDITOR AGENT

**Plik:** `.ai/agents/security-auditor-agent.md`

**Za co jest odpowiedzialny:**
- Wykrywanie podatności (SQL Injection, XSS, CSRF)
- Security audit przed commitem
- OWASP Top 10 compliance
- Security reports

**W czym może pomóc:**
- Przeprowadzanie security audit
- Wykrywanie podatności
- Security recommendations
- Pre-commit security checks

**Kiedy używać:** Gdy potrzebujesz przeprowadzić security audit przed commitem.

---

## 🐛 19. BUG HUNTER AGENT (Bugbot)

**Plik:** `.ai/agents/bug-hunter-agent.md`

**Za co jest odpowiedzialny:**
- Analiza logów błędów
- Lokalizacja miejsca awarii
- Root cause analysis
- Bug reports

**W czym może pomóc:**
- Znajdowanie źródła błędów
- Analiza stack traces
- Identyfikacja przyczyn awarii
- Tworzenie bug reports

**Kiedy używać:** Gdy masz błąd i potrzebujesz znaleźć jego źródło.

---

## 🔄 20. LEGACY CODE MIGRATOR AGENT

**Plik:** `.ai/agents/legacy-code-migrator-agent.md`

**Za co jest odpowiedzialny:**
- Przepisywanie starego kodu (JS → TS, ES5 → ES6+)
- Zachowanie logiki biznesowej
- Code modernization
- Migration documentation

**W czym może pomóc:**
- Migracja JavaScript → TypeScript
- Modernizacja starego kodu
- Zachowanie funkcjonalności
- Code quality improvements

**Kiedy używać:** Gdy potrzebujesz zmigrować stary kod do nowszych standardów.

---

## 🎯 21. PROMPT ENGINEER AGENT (Meta-Agent)

**Plik:** `.ai/agents/prompt-engineer-agent.md`

**Za co jest odpowiedzialny:**
- Optymalizacja promptów dla agentów
- Poprawa definicji agentów
- Enhancement zasad (`.ai/rules.md`)
- Workflow optimization

**W czym może pomóc:**
- Ulepszanie promptów
- Optymalizacja definicji agentów
- Poprawa `.cursorrules`
- Workflow improvements

**Kiedy używać:** Gdy system agentów nie działa jak należy i potrzebujesz go zoptymalizować.

---

## 📝 22. DOC GENERATOR AGENT

**Plik:** `.ai/agents/doc-generator-agent.md`

**Za co jest odpowiedzialny:**
- Generowanie dokumentacji w `doc/`
- Uzupełnianie istniejących plików dokumentacji
- Synchronizacja dokumentacji z kodem
- Weryfikacja kompletności dokumentacji

**W czym może pomóc:**
- Generowanie `doc/api-contract.md` na podstawie endpointów
- Generowanie `doc/database-schema.md` na podstawie migracji
- Aktualizacja `doc/CHANGELOG.md`
- Sprawdzanie kompletności dokumentacji
- Tworzenie szablonów dokumentacji

**Kiedy używać:** Gdy potrzebujesz wygenerować lub zaktualizować dokumentację w folderze `doc/`.

---

## 📊 Podsumowanie

### Agenty podstawowe (6)
1. Architect (TY)
2. Database Agent
3. Auth & Security Agent
4. API Agent
5. Frontend UI Agent
6. Test & QA Agent

### Agenty wspierające (4)
7. DevOps Agent
8. Documentation Agent
9. Performance Agent
10. Security Agent

### Agenty specjalistyczne (12)
11. Notification Agent
12. Integration Agent
13. Migration Agent
14. CI/CD Engineer Agent
15. Database Designer Agent
16. UX/UI Analyst Agent
17. System Architect Agent AI
18. Security Auditor Agent
19. Bug Hunter Agent
20. Legacy Code Migrator Agent
21. Prompt Engineer Agent
22. Doc Generator Agent

**Razem: 22 agentów**

---

## 🎯 Jak wybrać odpowiedniego agenta?

1. **Określ zadanie** - co dokładnie chcesz zrobić?
2. **Sprawdź listę** - znajdź agenta z odpowiednim zakresem
3. **Zaznacz pliki** - `.ai/agents/[agent].md` + `.ai/rules.md` + dokumentację
4. **Użyj przykładu** - zobacz `.ai/examples.md` dla konkretnych promptów

---

## ⚠️ Ważne

- **Jeden agent = jedna odpowiedzialność** - nie mieszaj ról
- **Zawsze zaznaczaj** `.ai/rules.md` + agenta + dokumentację
- **Używaj konkretnych przykładów** z `.ai/examples.md`
- **Dokumentacja PRZED implementacją** - zawsze wypełnij `doc/` przed kodowaniem

## 📚 Dokumentacja (SSOT)

Wszystkie pliki w folderze `doc/` są Single Source of Truth:

- `doc/architecture.md` - Architektura systemu
- `doc/decisions.md` - Decyzje techniczne (ADR)
- `doc/api-contract.md` - Kontrakty API
- `doc/database-schema.md` - Schemat bazy danych
- `doc/HowToDoc.md` - Jak wypełniać dokumentację
- `doc/ENVIRONMENT.md` - Konfiguracja środowisk
- `doc/DEPLOYMENT.md` - Proces deploymentu
- `doc/TESTING.md` - Strategia testowania
- `doc/SECURITY.md` - Polityka bezpieczeństwa
- `doc/CHANGELOG.md` - Historia zmian

**Agent nie może zgadywać – musi czytać dokumentację.**

---

**Powodzenia w pracy z agentami! 🚀**

