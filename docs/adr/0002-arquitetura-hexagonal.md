# ADR-0002: Arquitetura hexagonal em módulo Maven único

- Status: Aceita
- Responsável: Allana
- Data: 2026-12-11

## Contexto
Decisão herdada do helpdesk-api e registrada para o ferrovia-api.
A ferrovia-api terá regras de negócio importantes. Por exemplo: um vagão
bloqueado na inspeção não pode ser alocado, um vagão só ocupa uma linha do
pátio por vez e uma linha não recebe mais vagões do que comporta.
No modelo em camadas tradicional, essas regras ficam acopladas ao Spring e
ao banco (entidades JPA, repositórios), o que dificulta testar e trocar
tecnologia.

Escolhida a arquitetura hexagonal, ela pode ser organizada em um único
módulo Maven com pacotes ou em vários módulos Maven (domain, application,
adapters, app). A ferrovia-api tem uma pessoa desenvolvendo e um único
deploy.

## Opções consideradas
Arquitetura:
1. Camadas tradicionais (controller → service → repository com entidades
   JPA): é o formato mais conhecido e tem menos classes; as regras do vagão
   ficam misturadas com JPA e só são testadas com banco ou mocks.
2. Arquitetura hexagonal (domain, application, adapters): as regras ficam
   testáveis sem Spring e sem banco; custa mais classes, interfaces e o
   mapeamento entre domínio e entidade JPA.
3. Clean Architecture completa (entities, use cases, interface adapters,
   frameworks, com presenters e DTOs entre cada camada): isola ainda mais;
   é cerimônia demais para o tamanho do projeto.

Organização no Maven:
1. Um único módulo Maven, com as camadas separadas por pacote: estrutura
   simples, um pom.xml, gerada direto pelo Spring Initializr; o compilador
   não impede o domain de importar Spring ou JPA.
2. Vários módulos Maven (domain, application, adapters, app): o compilador
   garante a direção das dependências; mais pom.xml, build mais lento e mais
   configuração.

## Decisão
Arquitetura hexagonal em um único módulo Maven.
- domain: modelo e regras do negócio (vagão, linha do pátio, inspeção), sem
  dependência de Spring ou banco;
- application: casos de uso e portas (interfaces de entrada e saída);
- adapters: implementações de tecnologia (REST, JPA/PostgreSQL, agendador).

As dependências sempre apontam para dentro: adapters → application → domain.
As camadas ficam nos pacotes `domain`, `application`, `adapters.in.web`,
`adapters.out.persistence` e `config`, cada um documentado com
`package-info.java`. A ADR-0007 detalha como esses pacotes se repetem dentro
de cada área de negócio (pátio, inspeção, programação de carga).

Motivo decisivo: as regras de vagão e pátio ficam testáveis com testes
unitários puros, sem subir Spring nem banco; e um módulo único é o mais
simples para um projeto pequeno e de uma pessoa.

## Consequências
- Fica mais fácil: testar regras sem banco e sem Spring; trocar tecnologia
  sem mexer no núcleo; ler o código pelo negócio; um único pom.xml e um
  único build.
- Custo ou responsabilidade que aceitamos: mais classes e interfaces;
  mapeamento entre o modelo de domínio e as entidades JPA (ADR-0005); curva
  de aprendizado inicial. O compilador não impede o `domain` de importar
  Spring ou JPA: a regra depende de disciplina e de um teste ArchUnit.
- O que ainda é incerto e quem acompanha: quando o teste ArchUnit entra no
  projeto (a completar).

## Revisar quando
As fronteiras entre camadas forem furadas com frequência mesmo com teste de
arquitetura, ou parte do código precisar ser publicada ou implantada
separadamente.

## Referências
- Herdada do helpdesk-api (junta as antigas ADR-002, arquitetura hexagonal,
  e ADR-003, hexagonal em módulo único).
- ADR-0003 (domínio rico), ADR-0005 (MapStruct), ADR-0007 (monólito modular).

## Notas para agentes de IA
- Padrão recomendado: regra de negócio nova vai para domain/; orquestração
  e portas para application/; Spring, JPA e HTTP só em adapters/ e config/.
  Pacote novo ganha `package-info.java`.
- Anti-padrão: importar Spring, JPA ou classes de adapters/ em domain/ ou
  application/; criar módulo Maven novo sem uma ADR.
