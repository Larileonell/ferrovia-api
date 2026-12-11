# ADR-0007: Monólito modular, um módulo por área de negócio

- Status: Proposta
- Responsável: Allana
- Data: 2026-12-11

## Contexto
A ferrovia-api cobre três áreas de negócio: pátio, inspeção e programação
de carga. As regras de uma área dependem do estado das outras. Por exemplo,
um vagão bloqueado na inspeção não pode ser alocado na programação de carga,
e a programação precisa saber em que linha do pátio o vagão está.

Por isso a checagem "este vagão pode ser alocado?" tem de ver um estado
atual e consistente da inspeção no momento da alocação. Uma resposta
atrasada pode deixar alocar um vagão que já foi bloqueado.

O projeto tem uma pessoa desenvolvendo, um banco PostgreSQL e um único
deploy. Já está decidido usar arquitetura hexagonal em um único módulo
Maven (ADR-0002), com domínio rico (ADR-0003).

## Opções consideradas
1. Tudo junto, sem separação por área. O `domain` e a `application` têm as
   classes das três áreas misturadas.
   - Benefício: é o mais rápido para começar, porque não exige decidir
     fronteiras.
   - Custo: qualquer classe pode usar qualquer outra, como a programação
     lendo direto o repositório da inspeção. As regras de uma área se
     espalham pelas outras, e separar depois exige reescrever.
2. Monólito modular: uma aplicação, um deploy e um banco, divididos em três
   módulos (pátio, inspeção, programação de carga). Cada módulo esconde o
   próprio domínio e a própria persistência e só oferece portas de entrada
   (casos de uso e consultas) aos outros.
   - Benefício: a checagem entre áreas é uma chamada em memória, na mesma
     transação, e por isso consistente. As fronteiras ficam explícitas e um
     módulo pode virar serviço depois sem reescrever o domínio.
   - Custo: é preciso desenhar as portas entre módulos e vigiar as
     fronteiras com teste, porque o compilador sozinho não impede o acesso.
3. Um serviço por área, com três aplicações, três deploys e um banco por
   serviço.
   - Benefício: as áreas têm deploy e escala independentes, o que permite
     ter um time por serviço.
   - Custo: a checagem "vagão bloqueado?" vira uma chamada de rede ou um
     evento, com falha parcial e consistência eventual. Há três pipelines,
     três bancos e observabilidade distribuída para uma pessoa manter.

## Decisão
Escolhemos a opção 2, monólito modular. O motivo decisivo é que as regras
entre áreas precisam de consistência no momento da decisão. No monólito
modular, a programação de carga consulta a porta da inspeção na mesma
transação. Com serviços separados, a mesma regra passa a depender da rede
e de dados que podem estar atrasados.

Cada módulo é um pacote por área: `br.com.allana.ferrovia.patio`,
`.inspecao` e `.programacaocarga`. Dentro de cada um ficam as camadas da
ADR-0002 (`domain`, `application`, `adapters`). Um módulo só usa outro pela
porta de entrada dele (`application.port.in`), nunca pelo domínio, pelo
repositório ou pelas tabelas do outro. O pacote `config` continua único.

Esta decisão detalha a organização de pacotes da ADR-0002. O módulo Maven
continua único.

## Consequências
- Fica mais fácil:
  - garantir regras entre áreas com consistência forte, na mesma transação;
  - testar fluxos que atravessam áreas sem subir mais de um serviço;
  - ter um único deploy e um único pipeline de CI;
  - extrair um módulo para serviço no futuro, porque a fronteira já é uma
    porta.
- Custo ou responsabilidade que aceitamos:
  - as três áreas sobem e escalam juntas;
  - um erro grave em uma área derruba a aplicação inteira;
  - as fronteiras dependem de disciplina e de teste de arquitetura
    (ArchUnit ou Spring Modulith, decisão em aberto);
  - mesmo com um banco só, cada módulo só acessa as próprias tabelas.
- O que ainda é incerto e quem acompanha (Allana):
  - onde ficam conceitos usados por todas as áreas, como o identificador do
    vagão (um módulo compartilhado pequeno ou cópia em cada área);
  - se a comunicação entre módulos fica só em chamadas síncronas pelas
    portas ou se alguns casos passam a usar eventos internos;
  - se as fronteiras serão verificadas com ArchUnit ou com Spring Modulith,
    que exigiria uma dependência nova justificada no PR.

## Revisar quando
- Uma área precisar escalar ou ficar no ar de forma diferente das outras,
  por exemplo a programação de carga com cálculo pesado afetando o pátio.
- Times diferentes passarem a cuidar de áreas diferentes e precisarem de
  deploy independente.
- Uma área precisar de tecnologia ou banco que não cabe na aplicação atual.
- O teste de arquitetura mostrar que as fronteiras estão sendo furadas com
  frequência. Nesse caso, reavaliar se a divisão em módulos está certa,
  antes de pensar em serviços.

## Referências
- ADR-0002 (arquitetura hexagonal em módulo Maven único)
- ADR-0003 (domínio rico)
- ADR-0006 (beans em config/BeanConfig)
- FER-10

## Notas para agentes de IA
- Padrão recomendado: código novo entra no pacote da sua área. Para usar
  outra área, injete a porta de entrada dela (`<area>.application.port.in`).
- Anti-padrão: importar `domain`, entidade JPA ou repositório de outra área,
  ou fazer join SQL com tabelas de outro módulo.
