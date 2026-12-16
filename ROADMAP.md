# Roadmap proposto de 12 meses

Roadmap hipotético para discutir a evolução da plataforma. Não representa compromisso de produto. Prioridades devem ser revistas por evidência de uso, qualidade, custo, risco e capacidade do time.

| Fase | Escopo possível | Fica de fora | Sinais para avançar ou mudar a ordem |
|---|---|---|---|
| Meses 0–1 — MVA | Gateway, dois tenants, orçamento por equipe, auditoria, dois adapters demonstráveis, Office/Dev mínimos, autenticação por senha/sessão, testes essenciais | Login social, MFA, agentes complexos, provider real obrigatório | Critérios do desafio demonstrados; feedback dos usuários; riscos prioritários conhecidos |
| Meses 2–3 — piloto controlado | Métricas de adoção/custo, limites operacionais, melhorias de identidade e administração (incluindo a administração do orçamento por equipe pelo `TENANT_ADMIN`, por API e tela, com histórico de alterações; no MVA o limite só muda pelo seed), provider real atrás de configuração | Alta disponibilidade multi-região e microserviços sem necessidade | Uso repetido, qualidade aceitável, custo previsível, suporte operacional sustentável |
| Meses 4–6 — governança | Gestão de modelos e políticas, controles por tenant, observabilidade, evals contínuos, retenção e exportação auditável, chaves de API por chamador com rotação e, com elas, a CLI do Dev (fora do escopo hoje, [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)) | Multiplicidade de infraestrutura por cliente sem requisito | Clientes/pilotos exigem política distinta, auditoria ou integração corporativa |
| Meses 7–9 — capacidades empresariais | Login social e MFA conforme demanda, SSO/integradores priorizados, limites/rate limits, isolamento e recuperação reforçados | Implementar todos os provedores e agentes disponíveis | Requisitos contratuais, incidentes, demanda e métricas justificam capacidade |
| Meses 10–12 — prontidão de produto | Onboarding, operação, suporte, SLAs conforme validação, billing/relatórios, escalabilidade orientada por métricas | Reescrita ou migração de arquitetura sem evidência | Economia unitária, segurança, operação e adoção sustentam venda externa |

## Regras de priorização

- Segurança, isolamento e integridade de orçamento precedem expansão de features.
- Login social e MFA entram quando risco, demanda de clientes ou política de segurança justificarem; não são parte do MVA acordado.
- Extrair módulos para serviços separados somente com sinais de escala, ownership ou disponibilidade independente.
- Roadmap deve registrar por fase entregas e exclusões reais e revisar a ordem diante de novos dados.
