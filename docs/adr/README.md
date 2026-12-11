# Decisões de arquitetura (ADRs)

Leia as ADRs da área antes de mudar código e cite no PR quais você seguiu.

| ADR | Decisão | Status | Data |
|---|---|---|---|
| [0001](0001-dois-repositorios.md) | Dois repositórios, ferrovia-api e ferrovia-web | Aceita | 2026-12-11 |
| [0002](0002-arquitetura-hexagonal.md) | Arquitetura hexagonal em módulo Maven único | Aceita | 2026-12-11 |
| [0003](0003-dominio-rico.md) | Domínio rico | Aceita | 2026-12-11 |
| [0004](0004-clock-injetado.md) | Injetar Clock em vez de chamar LocalDateTime.now() | Aceita | 2026-12-11 |
| [0005](0005-mapstruct-persistencia.md) | MapStruct para mapear domínio e entidade JPA | Aceita | 2026-12-11 |
| [0006](0006-beans-em-beanconfig.md) | Casos de uso registrados como beans em config/BeanConfig | Aceita | 2026-12-11 |
| [0007](0007-monolito-modular.md) | Monólito modular, um módulo por área de negócio | Proposta | 2026-12-11 |

As ADRs 0001 a 0006 foram herdadas do helpdesk-api e registradas para o
ferrovia-api, com exemplos de vagão, pátio e linha. Os nomes de classes nos
exemplos são ilustrativos até a modelagem de cada área. Trechos marcados
como "a completar" ainda dependem dessa modelagem.

## Como criar uma ADR
1. Copie o [template](template.md) para `NNNN-nome-curto.md`, com o próximo
   número livre da tabela acima.
2. Preencha todas as seções. Onde faltar informação, escreva "a completar".
3. Comece com Status "Proposta"; ela passa a "Aceita" depois da revisão.
4. Adicione a linha na tabela deste índice.
5. Uma decisão substituída não é apagada: mude o Status para
   "Substituída pela ADR-XXXX".
