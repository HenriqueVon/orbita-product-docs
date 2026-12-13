# Registro de decisões

Este índice separa acordos explícitos de propostas ainda sujeitas a validação. ADRs descrevem uma decisão depois que ela foi aceita; não transformam recomendações em requisito.

## Confirmadas

- Três repositórios: backend, frontend e documentação central.
- Um frontend React para Office e Dev no início.
- Backend integra autenticação para o MVA; login por senha/sessão/validação. Login social e MFA ficam para roadmap.
- Documentação em português brasileiro e código em inglês.
- Mudanças relevantes no backend/frontend devem atualizar este repositório no mesmo trabalho.
- Fluxo de mudanças com branches de trabalho e PRs para `develop`/`main`; hooks locais como proteção auxiliar.
- No MVA, tenant representa uma empresa cliente. Cada usuário pertence a um único tenant, que possui suas equipes, orçamentos e auditoria isolados. O enunciado exige dois tenants com isolamento, enquanto a cardinalidade usuário-tenant é uma simplificação adotada para a entrega.

## Propostas a validar

- Monólito modular em Express, TypeScript, Prisma e PostgreSQL baseado no template.
- Modelos simulados determinísticos, custo inteiro e regra transparente de roteamento.
- Office para resumo e Dev para revisão de código.
- Política de orçamento fail-closed na ausência de configuração.
- Política para reserva, timeout e custo incerto do provider.

## ADRs

- [ADR-0001 — Políticas funcionais do MVA](ADR-0001-politicas-do-mva.md)

Ao validar cada proposta, criar ADR numerado com contexto, decisão, consequências e estado. Enquanto isso, a SDD marca explicitamente suas hipóteses.
