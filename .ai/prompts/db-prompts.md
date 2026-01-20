# 🧱 PROMPTY DLA DATABASE AGENT

> **Gotowe prompty do użycia z Database Agent**

## 📋 Jak używać

1. Zaznacz pliki:
   - `.ai/agents/db-agent.md`
   - `.ai/rules.md`
   - `doc/database-schema.md`

2. Skopiuj odpowiedni prompt i dostosuj

3. Wklej w Cursor Chat

---

## 🔹 Tworzenie migracji

### Prompt 1: Nowa tabela

```
Działaj zgodnie z .ai/agents/db-agent.md.

Przeczytaj doc/database-schema.md i utwórz migrację dla tabeli [NAZWA_TABELI].

Pamiętaj:
- Tylko migracja, zero endpointów
- Zero logiki biznesowej
- Zgodnie z schematem z dokumentacji
- Rollback script obowiązkowy
```

### Prompt 2: Dodanie kolumny

```
Działaj zgodnie z .ai/agents/db-agent.md.

Dodaj kolumnę [NAZWA_KOLUMNY] typu [TYP] do tabeli [NAZWA_TABELI] zgodnie z doc/database-schema.md.

Pamiętaj:
- Tylko migracja
- Zero innych zmian
- Rollback script
```

### Prompt 3: Dodanie indeksu

```
Działaj zgodnie z .ai/agents/db-agent.md.

Dodaj indeks na pole [NAZWA_POLA] w tabeli [NAZWA_TABELI] zgodnie z doc/database-schema.md.

Pamiętaj:
- Tylko indeks
- Zero innych zmian
```

---

## 🔹 Aktualizacja schematu

### Prompt 4: Zmiana typu kolumny

```
Działaj zgodnie z .ai/agents/db-agent.md.

Zmień typ kolumny [NAZWA_KOLUMNY] w tabeli [NAZWA_TABELI] z [STARY_TYP] na [NOWY_TYP] zgodnie z doc/database-schema.md.

Pamiętaj:
- Tylko migracja
- Rollback script
- Zero zmian w kodzie aplikacji
```

### Prompt 5: Dodanie foreign key

```
Działaj zgodnie z .ai/agents/db-agent.md.

Dodaj foreign key [NAZWA_FK] z tabeli [TABELA_1] do tabeli [TABELA_2] zgodnie z doc/database-schema.md.

Pamiętaj:
- Tylko migracja
- ON DELETE/UPDATE zgodnie z dokumentacją
- Rollback script
```

---

## 🔹 Seed data

### Prompt 6: Seed data

```
Działaj zgodnie z .ai/agents/db-agent.md.

Utwórz seed data dla tabeli [NAZWA_TABELI] zgodnie z doc/database-schema.md.

Pamiętaj:
- Tylko seed data
- Zero zmian w schemacie
- Zero endpointów
```

---

## 📌 Template uniwersalny

```
Działaj zgodnie z .ai/agents/db-agent.md.

Przeczytaj:
- doc/database-schema.md
- doc/decisions.md (sekcja Database)

[OPISZ KONKRETNE ZADANIE Z DOKUMENTACJI]

Pamiętaj:
- Tylko DB schema/migracje
- Zero endpointów
- Zero logiki biznesowej
- Rollback script obowiązkowy
```

