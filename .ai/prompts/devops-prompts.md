# 🚀 PROMPTY DLA DEVOPS AGENT

> **Gotowe prompty do użycia z DevOps Agent**

## 📋 Jak używać

1. Zaznacz pliki:
   - `.ai/agents/devops-agent.md`
   - `.ai/rules.md`
   - `doc/decisions.md`
   - `doc/ENVIRONMENT.md`

2. Skopiuj odpowiedni prompt i dostosuj

3. Wklej w Cursor Chat

---

## 🔹 Docker

### Prompt 1: Dockerfile

```
Działaj zgodnie z .ai/agents/devops-agent.md.

Utwórz Dockerfile dla aplikacji zgodnie z doc/decisions.md:
- Multi-stage build
- Minimalny rozmiar obrazu
- Proper layer caching
- Security best practices
- Użyj [BASE_IMAGE]

Pamiętaj:
- Tylko Dockerfile, zero zmian w kodzie
- Zero decyzji architektonicznych
- Zgodnie z doc/decisions.md
```

### Prompt 2: docker-compose

```
Działaj zgodnie z .ai/agents/devops-agent.md.

Utwórz docker-compose.yml dla środowiska development zgodnie z doc/ENVIRONMENT.md:
- Frontend service
- Backend service
- Database service
- Redis (jeśli wymagane)
- Environment variables

Pamiętaj:
- Tylko docker-compose, zero zmian w kodzie
- Zgodnie z doc/ENVIRONMENT.md
```

---

## 🔹 CI/CD

### Prompt 3: GitHub Actions

```
Działaj zgodnie z .ai/agents/devops-agent.md.

Zaimplementuj GitHub Actions workflow dla CI/CD zgodnie z doc/decisions.md:
- Build stage
- Test stage
- Lint stage
- Deploy to staging (jeśli wymagane)

Pamiętaj:
- Tylko pipeline, zero zmian w kodzie
- Zero decyzji technicznych
- Zgodnie z doc/decisions.md
```

### Prompt 4: GitLab CI

```
Działaj zgodnie z .ai/agents/devops-agent.md.

Zaimplementuj GitLab CI pipeline zgodnie z doc/decisions.md:
- Build stage
- Test stage
- Deploy stages
- Environment configuration

Pamiętaj:
- Tylko pipeline
- Zero zmian w kodzie
- Zgodnie z dokumentacją
```

---

## 🔹 Environment Configuration

### Prompt 5: Environment variables

```
Działaj zgodnie z .ai/agents/devops-agent.md.

Skonfiguruj environment variables dla środowiska [ENVIRONMENT] zgodnie z doc/ENVIRONMENT.md:
- Wszystkie wymagane zmienne
- Secrets management
- Default values (jeśli dotyczy)

Pamiętaj:
- Tylko konfiguracja
- Zero zmian w kodzie
- Zgodnie z doc/ENVIRONMENT.md
```

---

## 📌 Template uniwersalny

```
Działaj zgodnie z .ai/agents/devops-agent.md.

Przeczytaj:
- doc/decisions.md (sekcja DevOps/Deployment)
- doc/ENVIRONMENT.md
- doc/architecture.md

Zaimplementuj:
[TUTAJ KONKRETNE ZADANIE Z DOKUMENTACJI]

Pamiętaj:
- Tylko infrastruktura i deployment
- Zero zmian w kodzie aplikacji
- Zero decyzji architektonicznych
```

