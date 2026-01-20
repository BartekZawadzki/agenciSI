# ✅ CHECKLIST PRZED IMPLEMENTACJĄ

> **Checklista do wypełnienia przed rozpoczęciem implementacji feature'a**

## 📋 Dokumentacja (SSOT)

### Decyzje techniczne
- [ ] `doc/decisions.md` - wszystkie decyzje techniczne udokumentowane
- [ ] ADR dla każdej ważnej decyzji
- [ ] Status decyzji: Accepted (nie Proposed)

### Architektura
- [ ] `doc/architecture.md` - architektura opisana
- [ ] Stack technologiczny zdefiniowany
- [ ] Struktura projektu opisana

### API Contract
- [ ] `doc/api-contract.md` - kontrakty API zdefiniowane (jeśli dotyczy)
- [ ] Wszystkie endpointy z przykładami request/response
- [ ] Error codes zdefiniowane

### Database Schema
- [ ] `doc/database-schema.md` - schemat bazy zdefiniowany (jeśli dotyczy)
- [ ] Wszystkie tabele/kolekcje opisane
- [ ] Relacje zdefiniowane
- [ ] Indeksy zaplanowane

### Environment
- [ ] `doc/ENVIRONMENT.md` - konfiguracja środowisk (jeśli dotyczy)
- [ ] Environment variables zdefiniowane
- [ ] Secrets management zaplanowany

### Security
- [ ] `doc/SECURITY.md` - polityka bezpieczeństwa (jeśli dotyczy)
- [ ] Security requirements zdefiniowane
- [ ] OWASP Top 10 compliance sprawdzony

---

## 🎯 Feature Definition

### Scope
- [ ] Feature scope jasno zdefiniowany
- [ ] User stories / requirements opisane
- [ ] Acceptance criteria zdefiniowane

### Dependencies
- [ ] Wszystkie zależności zidentyfikowane
- [ ] Zewnętrzne API zidentyfikowane (jeśli dotyczy)
- [ ] Integracje zaplanowane

---

## 🔧 Technical Preparation

### Code Structure
- [ ] Struktura folderów zaplanowana
- [ ] Nowe pliki zidentyfikowane (jeśli potrzeba)
- [ ] Modyfikacje istniejących plików zidentyfikowane

### Testing Strategy
- [ ] `doc/TESTING.md` - strategia testowania (jeśli dotyczy)
- [ ] Test cases zaplanowane
- [ ] Coverage requirements znane

---

## ✅ Final Check

- [ ] Wszystkie pliki w `doc/` są aktualne
- [ ] Wszystkie pliki są zgodne ze sobą
- [ ] Brak konfliktów w dokumentacji
- [ ] Gotowy do rozpoczęcia implementacji

---

## 🚨 Jeśli czegoś brakuje

**NIE ZACZYNAJ implementacji!**

1. Uzupełnij brakującą dokumentację
2. Zaktualizuj odpowiednie pliki w `doc/`
3. Dopiero potem rozpocznij implementację

---

**Pamiętaj:** Dokumentacja PRZED implementacją, nie po!

