# ADR-0004: Injetar Clock em vez de chamar LocalDateTime.now()

- Status: Aceita
- Responsável: Allana
- Data: 2026-12-11

## Contexto
Decisão herdada do helpdesk-api e registrada para o ferrovia-api.
Várias regras da ferrovia-api dependem da hora atual. Por exemplo: a hora de
entrada do vagão no pátio, a data da inspeção e o tempo que o vagão está
parado ou bloqueado. A lista de regras que usam tempo está a completar.
Com LocalDateTime.now() dentro do domínio, o teste não controla a hora e
não dá para verificar essas regras com valores exatos. Em produção o
servidor roda em UTC.

## Opções consideradas
1. LocalDateTime.now() no domínio: menos código; o teste não controla a hora.
2. Clock injetado no caso de uso, e o "agora" passado ao domínio: o teste
   usa Clock.fixed; um parâmetro a mais.
3. Mock estático de tempo: resolve o teste, mas esconde a dependência.

## Decisão
Opção 2. O domínio recebe o `agora` por parâmetro
(ex.: `Vagao.registrarEntrada(linha, agora)`) e o service da application usa
LocalDateTime.now(clock). O bean Clock fica em config/BeanConfig com o fuso
America/Recife.
Motivo decisivo: as regras que dependem de tempo ficam testáveis com hora
exata.

## Consequências
- Fica mais fácil: testes determinísticos com Clock.fixed.
- Custo ou responsabilidade que aceitamos: todo caso de uso que usa tempo
  recebe Clock no construtor.
- O que ainda é incerto e quem acompanha: o fuso fixo não serve se a
  operação cobrir pátios em fusos diferentes (a completar).

## Revisar quando
A operação atender pátios em mais de um fuso, ou alguma regra passar a
considerar turno ou calendário operacional.

## Referências
- Herdada do helpdesk-api.
- ADR-0003 (domínio rico), ADR-0006 (beans em BeanConfig).

## Notas para agentes de IA
- Padrão recomendado: LocalDateTime.now(clock) na application; o domínio
  recebe o horário por parâmetro.
- Anti-padrão: LocalDateTime.now() sem clock em domain/ ou application/.
