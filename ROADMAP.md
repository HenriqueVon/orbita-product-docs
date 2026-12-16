# Roadmap proposto de 12 meses

Roadmap hipotético para discutir a evolução da plataforma. Não representa compromisso de produto. Prioridades devem ser revistas por evidência de uso, qualidade, custo, risco e capacidade do time.

| Fase | Escopo possível | Fica de fora | Sinais para avançar ou mudar a ordem |
|---|---|---|---|
| Meses 0–1 — MVA | Gateway, dois tenants, orçamento por equipe, auditoria, dois adapters demonstráveis, Office/Dev mínimos, autenticação por senha/sessão, testes essenciais | Login social, MFA, agentes complexos, provider real obrigatório | Critérios do desafio demonstrados; feedback dos usuários; riscos prioritários conhecidos |
| Meses 2–3 — piloto controlado | Simuladores determinísticos com evals de qualidade das respostas de Office e Dev, primeiro item depois da entrega ([ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md)); métricas de adoção/custo, limites operacionais, melhorias de identidade e administração (incluindo a administração do orçamento por equipe pelo `TENANT_ADMIN`, por API e tela, com histórico de alterações; no MVA o limite só muda pelo seed), provider real atrás de configuração | Alta disponibilidade multi-região e microserviços sem necessidade | Uso repetido, qualidade aceitável, custo previsível, suporte operacional sustentável |
| Meses 4–6 — governança | Gestão de modelos e políticas, controles por tenant, observabilidade, evals contínuos, retenção e exportação auditável, chaves de API por chamador com rotação e, com elas, a CLI do Dev (fora do escopo hoje, [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)) | Multiplicidade de infraestrutura por cliente sem requisito | Clientes/pilotos exigem política distinta, auditoria ou integração corporativa |
| Meses 7–9 — capacidades empresariais | Login social e MFA conforme demanda, SSO/integradores priorizados, limites/rate limits, isolamento e recuperação reforçados | Implementar todos os provedores e agentes disponíveis | Requisitos contratuais, incidentes, demanda e métricas justificam capacidade |
| Meses 10–12 — prontidão de produto | Onboarding, operação, suporte, SLAs conforme validação, billing/relatórios, escalabilidade orientada por métricas | Reescrita ou migração de arquitetura sem evidência | Economia unitária, segurança, operação e adoção sustentam venda externa |

## Regras de priorização

- Segurança, isolamento e integridade de orçamento precedem expansão de features.
- Login social e MFA entram quando risco, demanda de clientes ou política de segurança justificarem; não são parte do MVA acordado.
- Extrair módulos para serviços separados somente com sinais de escala, ownership ou disponibilidade independente.
- Roadmap deve registrar por fase entregas e exclusões reais e revisar a ordem diante de novos dados.

## Exemplos de mudança de ordem

Decisões ilustrativas, para mostrar como os sinais acima mudariam a sequência. Nenhuma delas aconteceu; são hipóteses de discussão.

| Se acontecer | O que muda | O que é adiado |
|---|---|---|
| O cliente do piloto exige SSO para assinar | SSO corporativo sai dos meses 7–9 e entra no piloto (meses 2–3) | A CLI do Dev e os evals contínuos, que nenhum cliente está pedindo |
| O Dev, com provider real, deixa passar defeitos críticos que um revisor humano acha | Prioridade para qualidade: dataset de revisão com defeitos conhecidos, evals contínuos e revisão da regra de roteamento antes de ampliar o uso | Novos fluxos do Office e conectores de documentos |
| Um tenant passa a ocupar boa parte do throttle global e os outros recebem `429` | Rate limit e cota por tenant saem dos meses 7–9 e vêm para o próximo ciclo | Billing e relatórios, que dependem de uso estável |
| Um contrato exige isolamento físico ou residência de dados | Banco ou schema por cliente para esse cliente, com Row Level Security para os demais | Extração de serviços, que não resolve esse requisito |
