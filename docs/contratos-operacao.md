# Nubo — Contratos de operação

Os contratos descrevem as pré-condições, os resultados e os efeitos do modelo acadêmico. Os identificadores de casos de uso e histórias estão em [Documentação de projeto](documentacao-projeto.md).

## CO01 - solicitarServico(dadosSolicitacao)

| Campo | Descrição |
| --- | --- |
| Referências | UC04, US04 |
| Ator | Cliente |
| Pré-condições | Cliente autenticado, categoria ativa, endereço e descrição informados, data preferencial futura. |
| Pós-condições | Solicitação ABERTA, histórico inicial registrado e prestadores compatíveis notificados. |

Criar a solicitação ou publicar o rascunho privado do cliente. Associar categoria e endereço, registrar a transição e emitir a notificação.

## CO02 - enviarProposta(dadosProposta)

| Campo | Descrição |
| --- | --- |
| Referências | UC07, US07 |
| Ator | Prestador |
| Pré-condições | Prestador ativo e autenticado, categoria compatível, solicitação ABERTA ou COM_PROPOSTAS. Data e horário futuros e valor informado. |
| Pós-condições | Proposta ENVIADA, solicitação COM_PROPOSTAS, histórico registrado e cliente notificado. |

Validar a compatibilidade, criar a proposta e associá-la à solicitação. O prestador pode retirá-la antes da seleção. Se houver prazo de validade, a proposta expira ao atingir esse prazo.

## CO03 - selecionarProposta(idSolicitacao, idProposta)

| Campo | Descrição |
| --- | --- |
| Referências | UC08, UC09, US08, US09 |
| Ator | Cliente |
| Pré-condições | Cliente autenticado e dono da solicitação COM_PROPOSTAS. A proposta pertence à solicitação, está ENVIADA e não expirou. |
| Pós-condições | Proposta SELECIONADA, demais propostas enviadas RECUSADAS, agendamento CONFIRMADO e solicitação AGENDADA. |

Validar os dados e criar no máximo um agendamento para a solicitação na mesma operação. CRIADO é transitório. Registrar o histórico e notificar cliente e prestador. O prestador já ofereceu o horário e não precisa aceitar novamente.

## CO04 - cancelarAgendamento(idAgendamento, motivo)

| Campo | Descrição |
| --- | --- |
| Referências | UC10, US10 |
| Ator | Cliente ou prestador participante |
| Pré-condições | Participante autenticado, agendamento CONFIRMADO ou EM_ATENDIMENTO e motivo informado. |
| Pós-condições | Agendamento CANCELADO, solicitação CANCELADA, motivo e histórico registrados. |

Validar a participação e o estado, registrar o motivo e notificar a outra parte. A solicitação não é reaberta.

## CO05 - concluirAtendimento(idAgendamento)

| Campo | Descrição |
| --- | --- |
| Referências | UC11, US11 |
| Ator | Prestador responsável |
| Pré-condições | Prestador autenticado, agendamento CONFIRMADO ou EM_ATENDIMENTO. |
| Pós-condições | Agendamento CONCLUIDO, solicitação ENCERRADA, histórico registrado e avaliação liberada. |

Validar a responsabilidade do prestador. Se o início ainda não estiver registrado, registrar a passagem por EM_ATENDIMENTO antes de concluir. Notificar o cliente.

## CO06 - cancelarSolicitacao(idSolicitacao, motivo)

| Campo | Descrição |
| --- | --- |
| Referências | UC17, US10 |
| Ator | Cliente |
| Pré-condições | Cliente autenticado e dono da solicitação ABERTA ou COM_PROPOSTAS. Motivo informado. |
| Pós-condições | Solicitação CANCELADA, propostas ainda enviadas CANCELADAS e histórico registrado. |

Validar a propriedade e o estado, registrar motivo e transição e notificar os prestadores envolvidos.

## CO07 - avaliarAtendimento(idAgendamento, nota, comentario)

| Campo | Descrição |
| --- | --- |
| Referências | UC12, US12 |
| Ator | Cliente |
| Pré-condições | Cliente autenticado e participante do agendamento CONCLUIDO, ainda sem avaliação. Nota inteira de 1 a 5. |
| Pós-condições | Uma avaliação vinculada ao agendamento e ao cliente. O comentário é opcional. |

Validar propriedade, estado, nota e ausência de avaliação anterior. Registrar a avaliação sem alterar o estado do agendamento.

## CO08 - registrarAusencia(idAgendamento, motivo)

| Campo | Descrição |
| --- | --- |
| Referências | UC11, RF17 |
| Ator | Prestador responsável |
| Pré-condições | Prestador autenticado, agendamento CONFIRMADO, horário previsto atingido e motivo informado. |
| Pós-condições | Agendamento NAO_COMPARECEU, solicitação CANCELADA e histórico registrado. |

Validar o participante e o horário, registrar o motivo e a transição e notificar o cliente. O modelo acadêmico não inclui contestação automática.
