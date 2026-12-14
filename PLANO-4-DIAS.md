# Plano de entrega em quatro dias

Plano conservador com base na informação do candidato de que dispõe de quatro dias. O enunciado oficial estabelece uma semana e prioriza Gateway, arquitetura, protótipos e roadmap. Ajustar se o prazo efetivo ou o horário de entrega forem diferentes.

O trabalho é dividido em **fatias**, cada uma entregando algo executável de ponta a ponta, agrupadas em **três gates**. Um gate é o critério verificável para passar adiante e também um ponto de corte: se o tempo acabar em qualquer ponto, fica claro o que está entregue e provado. Nenhum gate é declarado cumprido sem evidência executada.

## Gates

| Gate | Fecha em | O que prova | Se não fechar |
|---|---|---|---|
| **G1 — Gateway** | S4 | Um teste de integração ponta a ponta com PostgreSQL real: login, pedido, roteamento, aviso e bloqueio de orçamento, auditoria e acesso cruzado negado | Os protótipos usam só o que estiver provado, e a documentação registra o que ficou de fora |
| **G2 — Protótipos** | S6 | Os fluxos Office e Dev funcionam sobre o Gateway real, com as telas mostrando modelo, custo simulado, bloqueio e erro | O fluxo que não fechar é documentado com o motivo, e o outro é demonstrado |
| **G3 — Entrega** | S9 | O README leva alguém do zero até a demonstração; os testes e os evals têm resultado real registrado; a documentação reflete o que foi construído | O que não estiver pronto é listado em limitações, com o motivo |

## Fatias

| # | Fatia | Pronto quando | Requisitos | Dia | Status |
|---|---|---|---|---|---|
| S0 | **Fundação**: Gateway com PostgreSQL local, migration base, testes de integração contra banco real configurados | O banco sobe com um comando; lint, checagem de tipos e testes verdes | Q-01 | 1 | Pronto: banco local com um comando; lint, tipos e testes verdes |
| S1 | **Identidade**: `Tenant`, usuário com `tenantId` e `role`, `Team`, `TeamMember`; login, refresh com rotação e reuso, logout, logout-all e `GET /auth/me`; fixtures de dois tenants ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)) | Testes de sessão, de reuso do refresh e de `role` verdes; o frontend faz login no Gateway real | G-06 | 1 | Em andamento: backend pronto (testes unitários e de integração com PostgreSQL verdes, dados de demonstração por seed); falta o frontend fazer login no Gateway real. A leitura da auditoria por `role` é provada na S4 |
| S2 | **Pedido e roteamento**: endpoint do pedido, dois adapters simulados, regra por pedido, custo em centavos, resposta com modelo e motivo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)) | Casos determinísticos fazem cada fluxo usar os dois modelos, e a resposta traz o motivo | G-02 | 2 | Pronto no backend: `POST /v1/api/ai/requests` roteia por pedido entre os dois modelos simulados e responde modelo, complexidade, motivo e custo em centavos; casos determinísticos, teste de integração e de acesso por equipe verdes. Falta usar os dois modelos nos dois fluxos da tela (S6) |
| S3 | **Orçamento**: reserva atômica, aviso em 80%, bloqueio acima do limite, sem orçamento bloqueia, liberação em timeout | Casos abaixo, no limiar, acima e uma disputa concorrente, em PostgreSQL real | G-03 | 2 | Pronto no backend: reserva por UPDATE condicional ([ADR 0008 do Gateway](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/docs/adr/0008-budget-reservation-with-a-conditional-update.md)), aviso em 80%, bloqueio com `429`, sem orçamento com `403`, devolução em timeout com `504`; testes de stress de concorrência contra PostgreSQL real verdes, e uma reserva ingênua (ler, comparar, gravar) os faz falhar. Falta mostrar aviso e bloqueio na tela (S6) |
| S4 | **Auditoria e isolamento**: registro de cada pedido (bloqueado inclusive), leitura só por `TENANT_ADMIN`, acesso cruzado negado em equipe, orçamento e auditoria | Teste de acesso cruzado e de leitura da auditoria; **fecha o G1** | G-01, G-04 | 2 | Pronto no backend, e o gate G1 fecha nele: cada pedido deixa uma linha de auditoria, gravada em duas etapas na mesma transação da reserva ([ADR 0009 do Gateway](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/docs/adr/0009-audit-trail-written-in-two-steps.md)); `GET /audit-logs` só para `TENANT_ADMIN`, sempre do tenant da sessão, com cursor; a tabela só aceita inserção; o teste do gate (`g1-gate.integration.spec.ts`) percorre login, os dois modelos, aviso, bloqueio, auditoria e acesso cruzado em PostgreSQL real. Falta mostrar a auditoria e o acesso negado na tela (S6) e o PR do G1 |
| S5 | **Máscara de CPF e e-mail** (desejável) | O payload recebido pelo adapter não contém os valores sintéticos | G-05 | 2 | Pendente |
| S6 | **Office e Dev na tela web**: seleção de equipe, estados de carregamento, erro e bloqueio, modelo e custo simulado visíveis | Demonstração ponta a ponta com aviso, bloqueio e acesso cruzado; **fecha o G2** | O-01, D-01 | 3 | Pronto: as telas de Office, Dev e Auditoria e o endpoint de saldos (`GET /ai/budgets`), com testes de componente e de contrato contra a API falsa, e provados no navegador com o Gateway real em 14/12/2026 (os dois modelos nos dois fluxos, aviso de 80%, bloqueio sem cobrança, tentativa em equipe alheia negada e a auditoria só para o administrador). A interface abre sempre em português (o inglês fica no seletor) e o Gateway devolve o motivo e a resposta simulada em português. A base de `review-code` caiu para 2, para o Dev usar os dois modelos ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)). O [DEMO.md](DEMO.md) tem o roteiro com os comandos e o resultado esperado de cada passo, e sete capturas em `docs/demo/` foram geradas seguindo-o sobre um banco limpo em 14/12/2026. Fica fora da prova o `test:e2e` do web |
| S7 | **CLI do Dev** (condicional): revisa o `git diff` em stage direto no Gateway | Uma revisão real de um diff, ou a decisão registrada de deixá-la no roadmap | D-01 | 3–4 | Pendente |
| S8 | **Evals**: runner e casos de [EVALS](EVALS.md) | Resultado real registrado e identificado como simulado | Q-02 | 3 | Pronto para o roteamento: `npm run evals` passa 12 casos pelo roteador real, e 9 concordam com o rótulo (75%); as divergências e o custo estão no [EVALS](EVALS.md). A rubrica de qualidade e o runner existem com testes, mas nenhum caso recebeu nota, porque o adapter simulado não recebe o conteúdo do pedido. O PRIV-01 fica bloqueado pela S5 |
| S9 | **Fechamento**: arquitetura com o que foi construído, roadmap, limitações, instruções de execução, registro de IA, roteiro e ensaio de 20 minutos; **fecha o G3** | Uma pessoa independente segue o README do zero | A-01, A-02, R-01, AI-01, RUN-01 | 4 | Pendente |

## Entrega por gate

- Nos repositórios de código, cada gate é um pull request para `develop`, com um commit por fatia.
- A documentação do `orbita-product-docs` é atualizada no mesmo trabalho de cada gate, conforme a regra do [README](README.md).
- O status das fatias é atualizado conforme as evidências existem. "Pronto" significa que o critério foi executado, não que o código foi escrito.

## Regra de corte

Se o tempo apertar, seguir a ordem oficial: Gateway, arquitetura, protótipos e roadmap. Cortar nesta ordem: S5 (máscara), S7 (CLI), depois o rate limit do login e o logout-all ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)). Manter a especificação, os testes essenciais e a documentação do que ficou de fora. Não declarar como concluídos resultados sem evidência executada.
