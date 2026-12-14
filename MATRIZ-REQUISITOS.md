# Matriz de requisitos, verificações e evidências

Os itens abaixo são critérios propostos a partir do enunciado. Resultados ficam como pendentes até que sejam realmente executados e registrados.

| ID | Requisito | Classe | Verificação planejada | Evidência a registrar |
|---|---|---|---|---|
| G-01 | Dois tenants com dados isolados | Obrigatório | Teste de acesso cruzado a equipe, orçamento e auditoria | Saída do teste de integração com PostgreSQL. Backend coberto na S4: `g1-gate.integration.spec.ts` (acesso cruzado a equipe e a auditoria, e orçamento intocado), `audit.api.integration.spec.ts` e as chaves estrangeiras compostas do `audit_logs`, em `audit-log.repository.integration.spec.ts`. A demonstração com a tentativa de acesso cruzado na tela fica para a S6 |
| G-06 | Autenticação e sessão no Gateway (login, refresh com rotação e reuso, logout, logout-all, `/auth/me`, leitura da auditoria só por `TENANT_ADMIN`) | Obrigatório | Testes do contrato de sessão do BFF e de autorização por `role` | Saída dos testes de integração com PostgreSQL. Sessão: coberta na S1 (`identity.api.integration.spec.ts`). Autorização por `role`: coberta na S4 (`audit.api.integration.spec.ts` e o teste do gate: `MEMBER` recebe `403 INSUFFICIENT_ROLE`, `TENANT_ADMIN` lê só o próprio tenant) |
| G-02 | Seleção por pedido entre dois modelos, com o motivo na resposta | Obrigatório | Casos determinísticos em que cada fluxo usa os dois modelos | Teste unitário e resposta da demo indicando modelo e motivo. Backend coberto na S2 (`model-router.service.spec.ts` e `ai-request.api.integration.spec.ts`); a demo nos dois fluxos fica para a S6 |
| G-03 | Orçamento mensal por equipe, aviso e bloqueio | Obrigatório | Casos abaixo, no limiar, acima e disputa concorrente | Teste transacional no banco real e registros de consumo. Backend coberto na S3 (`team-budget.concurrency.integration.spec.ts` e `ai-request.api.integration.spec.ts`, com PostgreSQL real); aviso e bloqueio na tela ficam para a S6 |
| G-04 | Auditoria de usuário, instante, modelo e custo | Obrigatório | Verificar persistência e autorização de leitura | Teste de integração e amostra sanitizada. Backend coberto na S4: uma linha por pedido, os recusados inclusive, gravada em duas etapas na mesma transação da reserva, sem prompt nem resposta, e só inserção garantida por trigger no banco (`audit-log.repository.integration.spec.ts`, `ai-request.api.integration.spec.ts`). A amostra sanitizada para a demonstração fica para a S6 |
| G-05 | Mascarar CPF/e-mail antes do modelo | Desejável | Capturar entrada efetiva recebida pelo adapter | Teste do adapter com valores sintéticos |
| O-01 | Fluxo Office ponta a ponta sobre Gateway | Obrigatório | Exercitar interface, chamada, resultado e erro | Diagrama, justificativa e gravação/captura da demo |
| D-01 | Fluxo Dev ponta a ponta sobre Gateway (tela web; CLI condicional) | Obrigatório | Exercitar interface, chamada, resultado e erro | Diagrama, justificativa e gravação/captura da demo |
| A-01 | Arquitetura compartilhada e específica | Obrigatório | Revisão do diagrama e trade-offs | `ARQUITETURA.md` e diagrama |
| A-02 | Evolução de 1 a 20 clientes com sinais | Obrigatório | Conferir sinais que condicionam mudanças | `ARQUITETURA.md` |
| R-01 | Roadmap de 12 meses, escopo/exclusões/condições | Obrigatório | Revisão da sequência e critérios de mudança | `ROADMAP.md` |
| Q-01 | Testes automatizados | Obrigatório | Executar comandos documentados | Relatórios reais de execução |
| Q-02 | Evals de qualidade | Obrigatório | Rodar casos com rubrica além de status HTTP | `EVALS.md`, dataset e resultado real |
| AI-01 | Registro do uso de IA e correções | Obrigatório | Conferir interações e correções realmente ocorridas | `USO-DE-IA.md` atualizado |
| RUN-01 | Instruções para executar o projeto | Obrigatório | Pessoa independente segue o README do zero | Registro do ensaio, ambiente e problemas encontrados |
