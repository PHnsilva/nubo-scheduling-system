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
| RF10: cancelar solicitação ou agendamento | UC10 / US10 | RN08; CO04 cobre o agendamento. Cancelamento de solicitação requer detalhamento. |
| RF11: concluir atendimento | UC11 / US11 | RN07, RN09, RN10; CO05 |
| RF12: avaliar atendimento concluído | UC12 / US12 | RN09; caso de uso e modelo de dados, sem contrato específico |
| RF13–RF14: histórico e notificações | UC16 e fluxos de UC04, UC07, UC08, UC10, UC11 | RN07, RN10; efeitos de CO01–CO05 |
| RF15: acompanhamento administrativo | UC13–UC15 / US13–US15 | Casos de uso; RNF08 exige controle de perfil |
| Sem RF próprio: consultar solicitações próprias | UC05 / US05 | A consulta aparece na documentação de projeto; avaliar se merece um RF específico. |

## Decisões ainda abertas

- **Confirmação:** UC09 atribui a confirmação a cliente/prestador; CO03 já cria o agendamento como `CONFIRMADO`. Definir se a seleção confirma automaticamente ou se existe uma ação posterior do prestador.
- **Estados:** o diagrama de solicitação inclui `RASCUNHO` e o de agendamento inclui `CRIADO` e `NAO_COMPARECEU`; a lista de estados relevantes da especificação não os inclui. Confirmar se são estados do escopo.
- **Cancelamento e avaliação:** CO04 cobre o agendamento; definir o efeito sobre a solicitação e se a avaliação terá contrato próprio.
- **Identificadores visuais:** a fonte da sequência de sistema de seleção usa UC07 no título, enquanto a tabela de casos de uso identifica seleção como UC08. Alinhar fonte e PNG após a decisão de confirmação.

Os vínculos acima descrevem o modelo. A implementação da plataforma e a verificação de suas regras em execução continuam fora desta entrega.
