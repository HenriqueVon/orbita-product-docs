# Registro de decisões

Este índice separa acordos explícitos de propostas ainda sujeitas a validação. ADRs descrevem uma decisão depois que ela foi aceita; não transformam recomendações em requisito.

## Confirmadas

- Três repositórios: backend, frontend e documentação central.
- Um frontend React para Office e Dev no início.
- Backend integra autenticação para o MVA; login por senha/sessão/validação. Login social e MFA ficam para roadmap. Detalhado no [ADR-0002](ADR-0002-autenticacao-no-gateway.md): a autenticação fica dentro do Gateway.
- Documentação, commits e pull requests em português brasileiro e código em inglês.
- Mudanças relevantes no backend/frontend devem atualizar este repositório no mesmo trabalho.
- Fluxo de mudanças com branches de trabalho e PRs para `develop`/`main`; hooks locais como proteção auxiliar.
- No MVA, tenant representa uma empresa cliente, modelada como `Tenant` no Gateway. Cada usuário pertence a um único tenant, que pode ter vários usuários e possui suas equipes, orçamentos e auditoria isolados; um usuário pode estar em várias equipes do seu tenant. O enunciado exige dois tenants com isolamento, enquanto a cardinalidade usuário-tenant é uma simplificação adotada para a entrega.
- Leitura da auditoria restrita a usuários com `role` `TENANT_ADMIN`, apenas do próprio tenant ([ADR-0002](ADR-0002-autenticacao-no-gateway.md)).
- Roteamento decidido pelo servidor a cada pedido, por um indicador simples de complexidade ([ADR-0003](ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
- Dev com tela web; a CLI que revisaria o `git diff` em stage ficou fora do escopo ([ADR-0003](ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
- Entrega organizada em fatias e três gates, com um PR por gate nos repositórios de código ([PLANO-4-DIAS](../PLANO-4-DIAS.md)).
- Monólito modular em Express, TypeScript, Prisma e PostgreSQL baseado no template.
- Modelos simulados determinísticos e custo inteiro, em centavos.
- Office para resumo e Dev para revisão de código, ambos na tela web.
- Política de orçamento fail-closed na ausência de configuração.
- Política de reserva do orçamento por UPDATE condicional e timeout do adapter simulado.
- Evolução dos simuladores para respostas determinísticas que dependem do conteúdo, com evals de qualidade das respostas ([ADR-0004](ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md)); aprovada. Os evals v3 estão implementados; os simuladores, não.

## Propostas a validar

- Política para o custo incerto de um provider real. Não se aplica aqui, porque os adapters são simulados e não há provider real.

## ADRs

- [ADR-0001 — Políticas funcionais do MVA](ADR-0001-politicas-do-mva.md) (itens 1 e 2 revisados pelo ADR-0002, item 3 pelo ADR-0003)
- [ADR-0002 — Autenticação dentro do Gateway](ADR-0002-autenticacao-no-gateway.md)
- [ADR-0003 — Roteamento por pedido e Dev com tela web e CLI](ADR-0003-roteamento-por-pedido-e-dev-com-cli.md) (decisão vigente: Dev só pela tela web; a CLI ficou fora do escopo)
- [ADR-0004 — Simuladores determinísticos com avaliação de qualidade das respostas](ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md) (aprovado; evals v3 implementados, simuladores pendentes)

Ao validar cada proposta, criar ADR numerado com contexto, decisão, consequências e estado. Enquanto isso, a SDD marca explicitamente suas hipóteses.
