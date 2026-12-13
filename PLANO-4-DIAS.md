# Plano de entrega em quatro dias

Plano conservador com base na informação do candidato de que dispõe de quatro dias. O enunciado oficial estabelece uma semana e prioriza Gateway, arquitetura, protótipos e roadmap. Ajustar se o prazo efetivo ou o horário de entrega forem diferentes.

| Dia | Prioridade | Resultado esperado |
|---|---|---|
| 1 | SDD e identidade | Validar requisitos essenciais e a estrutura de dados. Implementar a autenticação dentro do Gateway ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)): `Tenant`, usuário com `tenantId` e `role`, equipes, login, sessão e `GET /auth/me`. A especificação deve anteceder implementação. |
| 2 | Gateway e evidências | Fluxo funcional inicial do Gateway. Fechar isolamento tenant/equipe, roteamento entre modelos, orçamento/aviso/bloqueio e auditoria. Priorizar testes de integração para isolamento e concorrência. Máscara CPF/e-mail se couber sem comprometer os itens obrigatórios. |
| 3 | Arquitetura e protótipos | Atualizar arquitetura com o que realmente foi construído; concluir protótipos Office e Dev sobre a mesma API, diagramas e justificativas de uma linha. Preparar evals pequenos e marcar claramente o que é simulado. |
| 4 | Entrega e apresentação | Instruções de execução, revisão dos testes e resultados, roadmap, limitações, registro real de uso de IA, roteiro e ensaio da apresentação de 20 minutos. Reservar tempo para corrigir bloqueios encontrados. |

## Regra de corte

Se o tempo apertar, seguir a ordem oficial: Gateway, arquitetura, protótipos e roadmap. Manter a especificação, os testes essenciais e a documentação do que ficou de fora. Não declarar como concluídos resultados sem evidência executada.
