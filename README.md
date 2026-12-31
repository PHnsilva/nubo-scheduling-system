# Nubo — Agendamento de serviços locais

Projeto acadêmico de **modelagem e arquitetura de software** para uma plataforma que conecta clientes e prestadores. A entrega descreve o fluxo de solicitação, propostas, agendamento, atendimento e avaliação.

**Estado:** documentação e modelos concluídos no escopo da disciplina. A plataforma proposta ainda não possui frontend, API ou banco executáveis neste repositório.

## Comece por aqui

| Quero conhecer | Abra |
| --- | --- |
| Problema, atores, regras e requisitos | [Especificação de requisitos](docs/especificacao-requisitos.md) |
| Histórias, casos de uso e decisões de projeto | [Documentação de projeto](docs/documentacao-projeto.md) |
| Pré-condições, pós-condições e efeitos | [Contratos de operação](docs/contratos-operacao.md) |
| Os 23 diagramas e suas fontes | [Índice de diagramas](docs/indice-diagramas.md) |
| Relação entre requisitos e modelos | [Rastreabilidade](docs/rastreabilidade.md) |
| Decisões e pontos para revisão | [Manutenção e decisões](docs/manutencao.md) |

Os PDFs em [docs](docs/) registram a entrega acadêmica anterior. Os arquivos Markdown são a referência editável desta revisão.

## Proposta de arquitetura

A proposta é um monólito modular com arquitetura hexagonal: interface web, API REST e domínio com portas para persistência e notificações. React/TypeScript, Spring Boot/Java e PostgreSQL são tecnologias propostas na documentação. O processamento financeiro real, chat e emissão fiscal ficam fora do escopo.

| Área | Tecnologia proposta |
| --- | --- |
| Interface | React, TypeScript, Vite, Tailwind CSS, React Router e Axios |
| API | Java 17, Spring Boot, Spring Web, Spring Security com JWT e OpenAPI |
| Persistência | Spring Data JPA, Hibernate, PostgreSQL e Flyway |
| Operação | Docker e Docker Compose para ambiente local; GitHub Actions e hospedagem são propostas |

As vistas de [arquitetura](imagens/diagrama-de-arquitetura.png) e de [casos de uso revisados](imagens/diagrama-de-caso-de-uso-revisado.png) apresentam a estrutura e os atores do modelo.

## Consultar e renderizar

As imagens em [imagens/](imagens/) podem ser abertas diretamente. As fontes editáveis estão em [codigos/](codigos/). O caso de uso revisado usa [Nodiagranm](https://github.com/PHnsilva/nodiagranm) e mantém a versão PlantUML anterior como registro. Com Java e o JAR versionado, a partir da raiz:

```powershell
java -jar tools/plantuml.jar -charset UTF-8 -checkonly codigos
java -jar tools/plantuml.jar -charset UTF-8 -tpng -o ../imagens codigos
```

Para regenerar o caso de uso revisado, instale o [Nodiagranm](https://github.com/PHnsilva/nodiagranm) conforme o guia do projeto. Com o comando disponível no PATH, execute

```powershell
nodiagranm.cmd codigos/diagrama-de-caso-de-uso.json -o imagens/diagrama-de-caso-de-uso-revisado.png
```

Algumas notações podem exigir Graphviz. O exemplo Python em [Projeto PlantUML API](tools/Projeto%20PlantUML%20API/README.md) é material de apoio do professor e envia o código ao servidor configurado; a renderização local acima é a opção para modelos que não devem sair do computador.

## Autoria e licença

Projeto acadêmico de Pedro Henrique Silva Vargas, na disciplina Projeto de Software. Os créditos do material de apoio estão em seu [README](tools/Projeto%20PlantUML%20API/README.md). Consulte [LICENSE](LICENSE) para a licença do projeto e os termos próprios dos materiais de terceiros.
