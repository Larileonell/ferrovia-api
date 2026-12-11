# ADR-0001: Dois repositórios, ferrovia-api e ferrovia-web

- Status: Aceita
- Responsável: Allana
- Data: 2026-12-11

## Contexto
Decisão herdada do helpdesk-api e registrada para o ferrovia-api.
O sistema tem duas partes: a API (ferrovia-api, Java e Spring Boot), que
guarda as regras de pátio, inspeção e programação de carga, e a interface web
(ferrovia-web), usada por quem opera o pátio para ver vagões, linhas e
bloqueios. É preciso decidir se as duas partes ficam no mesmo repositório ou
em repositórios separados. Stack e requisitos do ferrovia-web: a completar.

## Opções consideradas
1. Um repositório só (monorepo com api e web): uma mudança que atravessa API
   e tela entra em um PR só; o CI precisa saber o que mudou para não rodar
   tudo sempre, e ferramentas de Java e de front-end convivem no mesmo lugar.
2. Dois repositórios, ferrovia-api e ferrovia-web: cada um tem o próprio CI,
   ciclo de versão e deploy, com ferramentas separadas; uma mudança no
   contrato da API exige PRs coordenados nos dois repositórios.
3. Web servida pela própria API (templates no Spring Boot): um só deploy;
   acopla a interface ao back-end e mistura tela com a camada de adapters.

## Decisão
Opção 2: dois repositórios, ferrovia-api e ferrovia-web.
Motivo decisivo: a completar.

## Consequências
- Fica mais fácil: CI, build e deploy independentes para API e web; o
  ferrovia-api fica só com Java e Spring.
- Custo ou responsabilidade que aceitamos: o contrato da API (endpoints,
  DTOs) precisa ser mantido compatível entre os dois repositórios, e mudanças
  de contrato pedem PRs coordenados.
- O que ainda é incerto e quem acompanha: como o contrato é documentado e
  versionado (ex.: OpenAPI) e como o ferrovia-web acompanha as mudanças
  (a completar).

## Revisar quando
Quase toda mudança exigir PR nos dois repositórios ao mesmo tempo, ou o
ferrovia-web deixar de ser uma aplicação separada.

## Referências
- Herdada do helpdesk-api.
- ADR-0002 (arquitetura hexagonal): a web é um cliente dos adapters de
  entrada (`adapters.in.web`).

## Notas para agentes de IA
- Padrão recomendado: neste repositório, só código da API. Mudança de
  contrato HTTP deve ser citada no PR, para o ferrovia-web acompanhar.
- Anti-padrão: adicionar código de front-end (HTML, JS, CSS de aplicação)
  em src/main/resources do ferrovia-api.
