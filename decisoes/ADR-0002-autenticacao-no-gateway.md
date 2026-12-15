# ADR-0002 — Autenticação dentro do Gateway

- **Estado:** aprovado pelo candidato
- **Data:** 13/12/2026
- **Revisa:** os itens 1 e 2 do [ADR-0001](ADR-0001-politicas-do-mva.md)
- **Contexto:** o Gateway precisa saber quem é o usuário, a qual tenant e a quais equipes ele pertence, para isolar dados, controlar orçamento e auditar. O `orbita-gateway-api` parte de um template sem autenticação, e o `orbita-assistant-web` espera do backend um contrato de sessão (login, refresh com rotação, logout, logout-all e `GET /auth/me`), descrito em `docs/API-CONTRACT.md` daquele repositório. O ADR-0001 tratava o tenant como parte de um modelo de autenticação genérico; este ADR o torna um modelo próprio do Gateway.

## Decisão

1. A autenticação por senha fica **dentro do `orbita-gateway-api`**, como um módulo próprio, sem serviço de identidade externo.
2. O tenant é um modelo próprio, `Tenant`. Cada usuário pertence a um único tenant (`User.tenantId`), como no ADR-0001. O tenant é sempre derivado do usuário autenticado, nunca de um valor enviado pelo cliente.
3. As equipes são do Gateway: `Team` pertence a um tenant, e `TeamMember` liga usuário e equipe. O orçamento mensal é por equipe. A API valida que a equipe escolhida pertence ao tenant e ao usuário.
4. Para a leitura da auditoria, o usuário tem um campo `role` simples: `MEMBER` ou `TENANT_ADMIN`. Apenas `TENANT_ADMIN` lê a auditoria, e só a do próprio tenant. Um modelo de papéis e permissões configuráveis fica fora do MVA.
5. A sessão segue estas práticas:
   - login por senha com Argon2id, com a mesma resposta para e-mail inexistente e senha errada e uma verificação falsa para igualar o tempo de resposta;
   - refresh token `<sessionId>.<secret>`, guardando apenas o hash do segredo, com rotação a cada refresh e detecção de reuso (um token já substituído encerra a sessão);
   - logout e logout-all, que encerram a sessão inteira do token recebido;
   - JWT de acesso HS256 com `sub` e `session_id`, e um middleware que confere assinatura, expiração, sessão ativa e usuário ativo a cada pedido, de modo que o logout valha na hora;
   - rate limit do login, com `429` e `Retry-After`;
   - eventos de autenticação na trilha de auditoria.
6. Os tempos de vida dos tokens são variáveis de ambiente.
7. O `GET /auth/me` devolve também o nome do usuário.
8. A API key do template identifica o BFF perante o Gateway. Ela não identifica o tenant.
9. Ficam fora do MVA: API key por tenant, login social, MFA, papéis e permissões configuráveis, retenção de dados de dispositivo e um painel de administração de identidade.

## Alternativas consideradas

- **Serviço de identidade separado.** Deixa a identidade como componente compartilhado explícito. Foi descartado para o MVA porque exige mais um processo e um banco na demonstração e uma chamada de rede por pedido.
- **Cada tenant como um aplicativo com credencial própria.** Exigiria uma API key por tenant e perguntar o tenant antes de saber quem é o usuário no login.
- **Papéis e permissões configuráveis.** Mais flexível, mas é peso que o desafio não pede. Um campo `role` basta para o requisito de consulta administrativa da auditoria.

## Consequências

- Um único serviço e um único banco na demonstração, com a identidade como módulo do Gateway.
- A validação da sessão a cada pedido custa uma consulta ao banco, e em troca o logout e a revogação valem imediatamente.
- O custo de implementação é a maior parte de um dia. Se o tempo apertar, o rate limit do login e o logout-all são os primeiros a cortar. O logout-all é usado pelo BFF e pela interface; cortá-lo exige ajustar os dois.
- Sinais para extrair a identidade como serviço próprio: um segundo consumidor da identidade, SSO corporativo exigido por cliente ou necessidade de disponibilidade independente.
- A cardinalidade de um usuário por tenant continua sendo uma simplificação do MVA.
