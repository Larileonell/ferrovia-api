# AGENTS.md — ferrovia-api

## Projeto
API ferroviária: pátio, inspeção e programação de carga. Java 21, Spring Boot 4.2, Maven, PostgreSQL 17, Flyway.

## Comandos
- Build e testes: `./mvnw verify` (precisa do Docker ligado: Testcontainers)
- Rodar local: `./mvnw spring-boot:run` (sobe o Postgres pelo compose.yaml)

## Arquitetura (leia antes de mudar código)
- Hexagonal: domain → application (portas in/out e services) → adapters (web, persistence) → config.
- domain e application não importam Spring nem JPA. Os beans são criados em config/BeanConfig.
- Decisões: índice em docs/adr/README.md. Leia as ADRs da área antes de mudar código e cite no PR quais ADRs você seguiu.

## Convenções
- Domínio rico: sem setters públicos; criação por método de fábrica estático e carga do banco por `reconstituir`.
- Datas sempre com Clock injetado; nunca LocalDateTime.now() sem clock.
- Mapper de persistência com MapStruct; DTOs web são records com Bean Validation.
- Migrations: nunca edite uma já aplicada; crie V<n>__descricao.sql.
- Testes: JUnit 5, um comportamento por teste, nome do teste descreve o comportamento.



## Não faça
- Não altere migrations aplicadas.
- Não adicione dependência sem justificar no PR.
- Não coloque segredos no código nem dados pessoais em logs.

## Git e PR (Git Flow)
- feature/FER-x-descricao a partir da develop; PR para develop com squash.
- release/x.y.0 a partir da develop; PR para main + tag vX.Y.0; depois main → develop.
- hotfix/x.y.z a partir da main; PR para main + tag; depois main → develop.
- Commit: Conventional Commits com a chave do Jira, ex.: feat(patio): FER-12 cadastra pátios.
- Nada faz merge sem code review aprovado.


## Rodar localmente
1. `cp .env.example .env` e defina `POSTGRES_PASSWORD`.
2. Docker ligado → `./mvnw spring-boot:run`
3. Testes: `./mvnw verify`
