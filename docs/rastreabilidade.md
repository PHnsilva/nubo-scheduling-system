# Rastreabilidade do modelo

A [especificação de requisitos](especificacao-requisitos.md) é a referência de RF, RN e RNF. A [documentação de projeto](documentacao-projeto.md) contém US e UC; os contratos detalhados estão em [contratos-operacao.md](contratos-operacao.md). A tabela mostra a cobertura documental atual.

| Requisito | Caso de uso / história | Regras e contratos relacionados |
| --- | --- | --- |
| RF01–RF03: cadastro, autenticação e perfis | UC01–UC03 / US01–US03 | Casos de uso e modelo de dados; contratos detalhados ainda não descritos. |
| RF04: criar solicitação | UC04 / US04 | RN01, RN02, RN07, RN10; CO01 |
| RF05: consultar solicitações compatíveis | UC06 / US06 | RN03; caso de uso e modelo de domínio |
| RF06: enviar proposta | UC07 / US07 | RN03, RN04, RN07, RN10; CO02 |
| RF07: visualizar propostas recebidas | UC08 / US08 | RN04; comparação integra a seleção, sem contrato próprio |
| RF08–RF09: selecionar proposta e gerar agendamento | UC08–UC09 / US08–US09 | RN05, RN06, RN07, RN10; CO03 |
| RF10: cancelar solicitação ou agendamento | UC10, UC17 / US10 | RN08, RN15; CO04 e CO06. |
| RF11: concluir atendimento | UC11 / US11 | RN07, RN09, RN10; CO05 |
| RF12: avaliar atendimento concluído | UC12 / US12 | RN09, RN17; CO07 |
| RF13–RF14: histórico e notificações | UC16 e fluxos de UC04, UC07, UC08, UC10, UC11 | RN07, RN10; efeitos de CO01–CO05 |
| RF15: acompanhamento administrativo | UC13–UC15 / US13–US15 | Casos de uso; RNF08 exige controle de perfil |
| Sem RF próprio: consultar solicitações próprias | UC05 / US05 | A consulta aparece na documentação de projeto; avaliar se merece um RF específico. |
| RF16: rascunho privado e publicação | UC04 / US04 | RN12; estado RASCUNHO no diagrama de solicitação. |
| RF17: início e ausência | UC11 / US11 | RN16; CO05 e CO08. |
| RF18: retirada e expiração de proposta | UC07 / US07 | RN13; diagrama de estados de proposta. |

## Decisões de domínio

- **Confirmação:** a seleção confirma automaticamente o agendamento. O prestador recebe a notificação e acompanha a execução. UC09 representa essa confirmação dentro de UC08.
- **Estados:** RASCUNHO é privado até a publicação. CRIADO é transitório na seleção. NAO_COMPARECEU encerra o agendamento e cancela a solicitação. A especificação descreve também retirada e expiração de propostas.
- **Cancelamento:** CO04 cobre o agendamento e CO06 a solicitação antes da seleção. O motivo é obrigatório, o histórico é preservado e a outra parte é notificada. A solicitação cancelada não é reaberta.
- **Avaliação:** CO07 permite uma nota de 1 a 5 por atendimento concluído, com comentário opcional. Cancelamentos e ausências não podem ser avaliados.

## Revisão visual pendente

A sequência de seleção ainda traz UC07 no título, embora a tabela identifique a seleção como UC08. O diagrama revisado inclui a confirmação automática em UC08 e separa o cancelamento de solicitação em UC17. A versão PlantUML original foi preservada como registro. O diagrama de estados da solicitação não mostra o efeito de NAO_COMPARECEU. As regras acima orientam a leitura até a revisão das fontes e imagens. O Nodiagranm instalado não oferece notação UML de estados ou sequência. A atualização dessas imagens depende de orientação explícita sobre o renderizador alternativo.

Os vínculos descrevem o modelo acadêmico. A plataforma e a verificação de suas regras em execução continuam fora desta entrega.
