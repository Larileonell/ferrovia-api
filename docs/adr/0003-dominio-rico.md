# ADR-0003: Domínio rico

- Status: Aceita
- Responsável: Allana
- Data: 2026-12-11

## Contexto
Decisão herdada do helpdesk-api e registrada para o ferrovia-api.
A ferrovia-api terá regras que não podem ser burladas. Por exemplo:
- um vagão bloqueado na inspeção não pode ser alocado na programação de carga;
- um vagão só pode ser liberado depois de uma inspeção aprovada;
- uma linha do pátio não recebe mais vagões do que a sua capacidade.

A lista completa de regras e situações do vagão está a completar.
Precisamos decidir onde essas regras ficam.

## Opções consideradas
1. Domínio anêmico (classes com getters e setters; regras nos services):
   simples de mapear com JPA; as regras se espalham pelos services, e
   qualquer código pode deixar um vagão bloqueado como alocado.
2. Domínio rico (as classes do domain protegem as próprias regras): regras
   num lugar só e impossíveis de burlar; exige mais código pensado e um
   modelo separado da entidade JPA.

## Decisão
Opção 2, domínio rico: as classes do pacote `domain` protegem as próprias
regras.
- Sem setters livres; mudanças acontecem por métodos de negócio que validam
  antes de alterar (ex.: `Vagao.bloquear(motivo)`, `Vagao.liberar()`,
  `Vagao.alocar(...)`, `LinhaPatio.receber(vagao)`).
- Criação por método de fábrica estático e carga do banco por
  `reconstituir(...)`.
- Enums com comportamento: a situação do vagão (ex.: `SituacaoVagao`) sabe
  as transições permitidas. Os valores exatos estão a completar.
- Regra violada lança exceção de domínio (ex.: `TransicaoInvalidaException`,
  `CapacidadeExcedidaException`).

Os nomes de classes e métodos acima são exemplos; os definitivos saem da
modelagem de cada área (a completar).
Motivo decisivo: nenhuma regra de vagão ou pátio pode ser burlada por código
fora do domínio.

## Consequências
- Fica mais fácil: regras num lugar só; testes unitários puros e rápidos;
  código que fala a língua da operação ferroviária.
- Custo ou responsabilidade que aceitamos: mais código pensado
  (construtores, validações, métodos de negócio); o modelo de domínio fica
  separado da entidade JPA, com um mapeamento entre eles (ADR-0005).
- O que ainda é incerto e quem acompanha: a completar.

## Revisar quando
a completar.

## Referências
- Herdada do helpdesk-api.
- ADR-0002 (arquitetura hexagonal), ADR-0005 (MapStruct), ADR-0007 (monólito modular).

## Notas para agentes de IA
- Padrão recomendado: alterar estado só por método de negócio que valida a
  regra e lança exceção de domínio.
- Anti-padrão: setters públicos em domain/, ou regra de vagão/pátio escrita
  em service, controller ou adapter.
