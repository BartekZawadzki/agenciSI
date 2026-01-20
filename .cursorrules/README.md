# 📋 CURSOR RULES - Szablony Promptów

> **Uniwersalne fragmenty promptów, które są zawsze używane w pytaniach do agentów**

## 🎯 Cel

Ten folder zawiera gotowe szablony i fragmenty promptów, które można używać w każdym pytaniu do agentów. Zapewnia to spójność i zgodność z zasadami systemu.

## 📁 Struktura

```
.cursorrules/
├── README.md              # Ten plik
├── base-prompt.md         # Podstawowy szablon promptu
├── read-first.md          # Fragment "Read First"
├── explain-before-code.md # Fragment "Explain Before Code"
├── self-check.md          # Fragment "Self-Check"
├── ssot-references.md     # Odwołania do SSOT
└── agent-context.md       # Kontekst agenta
```

## 🚀 Jak używać

### Opcja 1: Kopiuj i wklej fragmenty

Skopiuj odpowiedni fragment z pliku i użyj w swoim promptcie.

### Opcja 2: Użyj jako kontekst

Zaznacz odpowiednie pliki z `.cursorrules/` w Cursor Chat przed wysłaniem promptu.

---

## 📝 Przykład użycia

```
1. Zaznacz pliki:
   - .cursorrules/base-prompt.md
   - .cursorrules/read-first.md
   - .ai/agents/db-agent.md
   - .ai/rules.md
   - doc/database-schema.md

2. Napisz prompt używając fragmentów:
   "[Skopiuj z base-prompt.md]
   [Skopiuj z read-first.md]
   [Twoje konkretne zadanie]"
```

---

**💡 Wskazówka:** Te szablony zapewniają spójność i zgodność z zasadami systemu!

