# ADR-0006: Casos de uso registrados como beans em config/BeanConfig

- Status: Aceita
- Responsável: Allana
- Data: 2026-12-11

## Contexto
Decisão herdada do helpdesk-api e registrada para o ferrovia-api.
Pela ADR-0002, domain e application não dependem de Spring. Mas os services
da application (ex.: `BloquearVagaoService`) precisam virar beans para o
controller recebê-los por injeção, e eles dependem de portas de saída
implementadas nos adapters e de um `Clock` (ADR-0004).

## Opções consideradas
1. `@Service` nos services da application e component scan: menos código;
   a application passa a importar Spring, quebrando a ADR-0002.
2. Classe `@Configuration` (config/BeanConfig) que cria os services com
   `new` e métodos `@Bean`: a application continua Java puro; uma linha de
   wiring por caso de uso.
3. Anotação própria (ex.: `@UseCase`) na application e filtro no component
   scan: sem wiring manual; a application depende de uma anotação do projeto
   e o scan fica menos óbvio para quem lê.

## Decisão
Opção 2. `BeanConfig` registra o `Clock` e cada caso de uso como bean,
expondo a porta de entrada (ex.: `BloquearVagaoUseCase`) e não a classe
concreta. Adapters continuam com estereótipos do Spring (`@RestController`,
`@Component`, `@Mapper(componentModel = "spring")`), porque eles já são a
camada de framework.
Motivo decisivo: manter a application sem nenhum import do Spring, com o
wiring visível em um só lugar.

## Consequências
- Fica mais fácil: testar services com `new` e fakes das portas, sem
  contexto Spring; ver todo o wiring em um arquivo.
- Custo ou responsabilidade que aceitamos: todo caso de uso novo precisa de
  um método `@Bean` em `BeanConfig`; esquecer gera erro na subida da
  aplicação, não na compilação.
- O que ainda é incerto e quem acompanha: sem Spring na application não há
  `@Transactional` no service. Um caso de uso como alocar vagão na
  programação de carga pode gravar em mais de uma área (ADR-0007), então
  será preciso decidir onde fica a transação (a completar). Também não há
  teste ArchUnit garantindo que a application não importa Spring.

## Revisar quando
BeanConfig ficar grande (dividir por área, como na ADR-0007), surgir um caso
de uso com várias escritas que precise de transação, ou o projeto virar
multi-módulo (ADR-0002).

## Referências
- Herdada do helpdesk-api.
- ADR-0002 (arquitetura hexagonal em módulo único), ADR-0004 (Clock),
  ADR-0007 (monólito modular).

## Notas para agentes de IA
- Padrão recomendado: caso de uso novo = interface em application/port/in,
  service em application/service sem anotações, e um método `@Bean` em
  config/BeanConfig que retorna a interface.
- Anti-padrão: `@Service`, `@Component`, `@Autowired` ou `@Transactional` em
  domain/ ou application/.
