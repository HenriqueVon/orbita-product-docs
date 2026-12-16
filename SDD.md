# Especificação de design de software (SDD)

**Estado: especificação aprovada pelo candidato e implementada.** O enunciado oficial é a fonte dos requisitos. Este documento registra as decisões e o que foi construído; o que ficou de fora está na seção 10.

## 1. Objetivo

Construir uma fatia demonstrável da Órbita para mostrar um Gateway de IA com governança básica para dois tenants, mais um fluxo de usuário do Office e um do Dev. O sistema deve tornar visíveis a autorização, a escolha de modelo, o controle de orçamento e a auditoria.

## 2. Requisitos do desafio

1. Receber pedidos de usuários de dois tenants e isolar os dados de cada tenant.
2. Selecionar um entre dois modelos segundo uma regra simples e reproduzível. Modelos simulados são permitidos.
3. Aplicar orçamento mensal por equipe, com aviso e bloqueio.
4. Registrar usuário, instante, modelo e custo de cada pedido.
5. Como requisito desejável, mascarar CPF e e-mail antes de enviar dados ao modelo.
6. Prototipar um fluxo Office e um fluxo Dev sobre o mesmo Gateway, cada um com diagrama, protótipo funcional mínimo e justificativa de uma linha.
7. Entregar arquitetura compartilhada/específica, decisões e trade-offs, evolução de 1 para 20 clientes e roadmap de 12 meses.
8. Entregar testes automatizados, evals pequenos, registro de uso de IA e instruções de execução.

## 3. Decisões confirmadas pelo candidato

- Três repositórios: `orbita-gateway-api`, `orbita-assistant-web` e `orbita-product-docs`.
- Documentação, commits e pull requests em português brasileiro; código em inglês.
- Office e Dev começam no mesmo projeto frontend.
- A autenticação fica dentro do backend do Gateway ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)).
- O MVA deve priorizar login por senha, sessão e validação de acesso. Login social e MFA ficam para o roadmap.
- Claude Code foi usado pelo candidato para alterar o código. O uso de IA é registrado de forma factual no [USO-DE-IA](USO-DE-IA.md).
- Mudanças de backend/frontend que alterem comportamento ou decisões exigem atualização correspondente neste repositório.
- Fluxo de trabalho Git com `main` e `develop` protegidas por PR quando a plataforma permitir. Hooks locais servem de salvaguarda, sem garantia contra bypass.
- No MVA, cada usuário pertence a um único tenant. Usuários, equipes, orçamentos e auditoria são isolados por tenant. Essa é uma escolha de escopo simples coerente com o requisito de dois tenants, e não uma regra explicitamente detalhada no enunciado.
- No Gateway, o tenant é o modelo `Tenant`, e cada usuário tem um único `tenantId`. As equipes (`Team`, `TeamMember`) pertencem ao tenant. A equipe é escolhida entre as do usuário; a API valida a participação e deriva o tenant do contexto autenticado.
- Sessão: login por senha (Argon2id), refresh token com rotação e detecção de reuso, logout e logout-all, JWT de acesso validado localmente com consulta à sessão a cada pedido, rate limit de login e `GET /auth/me` nativo com o nome do usuário. Contrato esperado pelo BFF: `docs/API-CONTRACT.md` do `orbita-assistant-web`.
- O roteamento é decidido pelo servidor a cada pedido, por um indicador simples de complexidade (tipo de tarefa e tamanho da entrada), com limiar em configuração. Os dois fluxos podem usar os dois modelos, e a resposta informa o modelo e o motivo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
- O Dev tem uma tela web. A CLI que revisaria o `git diff` em stage ficou fora do escopo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
- Os custos simulados são valores inteiros em centavos. O aviso ocorre em 80% do limite mensal por equipe; pedidos que ultrapassariam 100% são bloqueados. Sem orçamento, a chamada é bloqueada.
- A API reserva o custo estimado atomicamente antes do adapter. Em timeout do adapter simulado, a reserva é liberada sem custo. Provider real com cobrança incerta está fora do MVA e exige política de reconciliação própria.
- O período mensal usa UTC.
- A auditoria guarda tenant, equipe, usuário, instante UTC, modelo, custo e resultado/status, sem prompt nem resposta. A consulta é limitada ao tenant e a usuários com `role` `TENANT_ADMIN`; `MEMBER` não a lê.
- A máscara de CPF/e-mail foi incluída: o Gateway troca os valores por `[CPF]` e `[EMAIL]` antes do adapter, e a prova observa o payload entregue ao adapter, com dados sintéticos. O roteamento e o custo continuam sobre o texto original. Não é anonimização: e-mail por extenso, CPF separado por espaços, nomes, telefones, RG e endereços passam.
- Os evals têm duas camadas, sobre adapters simulados. O roteamento tem 12 casos sintéticos com o modelo adequado rotulado, e foi executado: 9 concordam com o rótulo. A qualidade das respostas tem quatro casos sintéticos (dois Office e dois Dev) e uma rubrica para correção, utilidade e invenção de fatos; nenhum recebeu nota, porque o adapter simulado responde com uma frase fixa. Os dois casos de privacidade (PRIV-01 e PRIV-02) conferem, sem pessoa, que nenhum valor sintético chega ao adapter, e passam. Resultados simulados são identificados como tais. Veja o [EVALS](EVALS.md).

## 4. Proposta de escopo MVA

### Incluído

- API modular única para autenticação (módulo próprio), Gateway, autorização, equipes/orçamentos, auditoria e adapters de modelos.
- Persistência relacional e dois tenants com dados sintéticos.
- Dois adapters simulados com custos fixos configuráveis e resultados determinísticos para demo.
- Regra simples por pedido, calculada na API a partir do tipo de tarefa e do tamanho da entrada, para decidir entre modelo econômico e avançado.
- Contabilização mensal por equipe com bloqueio seguro diante de disputa simultânea.
- Aviso ao atingir um limiar configurável.
- Auditoria mínima sem armazenar prompt ou resposta por padrão.
- Máscara de CPF/e-mail antes do adapter (implementada na S5).
- Interface única com fluxo Office de resumo e fluxo Dev de revisão de código, ambos chamando a mesma API. Sem CLI do Dev.
- Testes de autorização entre tenants, regra de roteamento, orçamento concorrente e auditoria; evals pequenos com conjunto e critérios explícitos.

### Fora do MVA

- Login social, MFA, múltiplos provedores de identidade, gestão completa de identidade e administração avançada.
- API key por tenant, papéis e permissões configuráveis, retenção de dados de dispositivo e painel de administração de identidade.
- Chamadas reais a provedores pagos, salvo decisão explícita e configuração segura posterior.
- Agentes autônomos complexos, orquestração distribuída, filas, microserviços, Kubernetes e alta disponibilidade multi-região.
- Prompts e respostas persistidos por padrão.

## 5. Proposta de arquitetura

Monólito modular no backend existente, em Express/TypeScript/Prisma/PostgreSQL conforme o template. Módulos de domínio devem manter limites claros. O frontend React com BFF comunica-se com a API pelo mesmo fluxo de origem e guarda credenciais de sessão em cookies HttpOnly conforme o template.

O Gateway recebe uma identidade autenticada (sessão validada no próprio Gateway), valida a equipe no tenant autorizado, aplica política de dados, roteia, reserva/contabiliza orçamento, chama o adapter fora da transação de banco e registra auditoria. A chamada externa não deve ocorrer com lock/transação de orçamento mantida aberta.

A auditoria é uma linha por pedido, os recusados inclusive: o que chega ao modelo é gravado `PENDING` na mesma transação da reserva do orçamento e completado depois (ou devolvido, em falha), e um pedido para uma equipe de que o usuário não faz parte é gravado sem equipe, sem guardar o id enviado. A tabela só aceita inserção, garantida no banco, e a leitura é do `TENANT_ADMIN` do próprio tenant (decisão no ADR 0009 do `orbita-gateway-api`). A reserva é um UPDATE condicional por equipe e mês, que trava a linha e só soma o custo se o total couber no limite; pedidos simultâneos nunca passam do limite juntos (decisão e prova no ADR 0008 do `orbita-gateway-api`). Em timeout ou falha do adapter simulado, a reserva é devolvida. A reconciliação com um provider real, que pode cobrar por uma chamada sem resposta, continua fora do MVA. Não alegar garantia de exactly-once junto a provider externo.

## 6. Requisitos não funcionais

- Isolamento por tenant imposto no servidor e em consultas, nunca confiado a um `tenantId` livre enviado pelo cliente.
- Operações financeiras de orçamento em menor unidade inteira, evitando erro de ponto flutuante.
- Resposta de bloqueio e aviso previsíveis e documentadas.
- Logs sem prompt, resposta, CPF, e-mail, credenciais, tokens ou código confidencial.
- Testes de concorrência contra PostgreSQL real para provar comportamento transacional.
- Execução local reproduzível com fixture de demonstração e sem credenciais reais no Git.
- Erros externos e timeouts tratados de modo que não liberem saldo incerto sem regra explícita.

## 7. Questões em aberto

1. ~~Quais valores de custo simulados serão usados por modelo?~~ Resolvida na S2, em centavos inteiros: `orbita-lite` custa 2 mais 1 por 1.000 caracteres iniciados da entrada, e `orbita-pro` custa 10 mais 5 por 1.000 caracteres iniciados. Os valores estão no `orbita-gateway-api` (`MODELS`) e no seu `docs/DOMAIN.md` §3.2.
2. ~~Quais roles/permissões serão mapeados para a consulta administrativa da auditoria?~~ Resolvida no [ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md): campo `role` com `MEMBER` e `TENANT_ADMIN`.
3. ~~A máscara CPF/e-mail será implementada dentro do prazo, sem comprometer Gateway, arquitetura e protótipos?~~ Respondida: implementada na S5, depois de fechados o G1 e o G2.
4. A CLI do Dev ficou fora do escopo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)), então a questão de onde ela viveria deixou de se aplicar. O limiar de complexidade do roteamento foi resolvido na S2: a complexidade é a base do tipo de tarefa (`classify` 1, `summarize` 1, `draft` 2, `review-code` 2) mais 1 a cada 1.000 caracteres da entrada, no máximo 3; a partir de 3 (variável `ROUTING_COMPLEXITY_THRESHOLD`) o pedido vai para o modelo avançado.
5. ~~Qual é o prazo disponível?~~ Resolvida: o candidato dispôs de cinco dias, contra uma semana no enunciado oficial. O [plano](PLANO-4-DIAS.md) foi desenhado para quatro dias.

## 8. Critério de validação da especificação

As decisões de escopo e política acima foram aprovadas pelo candidato. Os valores de fixtures viraram contratos concretos nas fatias já entregues do [plano](PLANO-4-DIAS.md). O modelo de identidade foi revisado no [ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md). Alterações posteriores à especificação devem ser registradas com motivo e impacto. Ver [ADR-0001](decisoes/ADR-0001-politicas-do-mva.md).

## 9. Escolhas e simplificações em relação ao enunciado

| Tema | Enunciado | Decidido aqui | Registro |
|---|---|---|---|
| Prazo | Uma semana | Cinco dias de prazo efetivo; o plano foi desenhado para quatro | [PLANO-4-DIAS](PLANO-4-DIAS.md) |
| Tenancy | Dois tenants com dados isolados; não define quantos tenants por usuário | Um usuário por tenant | [ADR-0001](decisoes/ADR-0001-politicas-do-mva.md), [ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md) |
| Autenticação | Não especificada | Dentro do Gateway, por senha e sessão; sem login social nem MFA | [ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md) |
| Roteamento | Regra simples, como custo contra complexidade | Por pedido, pelo tipo de tarefa e o tamanho da entrada | [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md) |
| Modelos | Podem ser simulados | Dois adapters simulados determinísticos; nenhum provider real | Seção 4 |
| Evals | Dois conjuntos pequenos: a decisão de roteamento, executada, e a qualidade das respostas, com rubrica; só os casos de privacidade recebem nota | Sobre adapters simulados: avaliam a regra e a rubrica, não modelos reais | [EVALS](EVALS.md) |
| Dev | Interface simples ou linha de comando | Tela web; a CLI ficou fora do escopo | [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md) |
| Máscara de CPF e e-mail | Desejável | Incluída na S5, com os limites da detecção documentados | Seção 3 |

## 10. Limitações e fora do escopo

Esta seção lista o que a solução não faz ou não prova hoje, com a fonte de cada item. O que está aqui é uma decisão de escopo ou um limite conhecido, e não uma pendência escondida.

### O que ficou de fora de propósito

| Tema | O que não existe | Por quê / onde está o plano |
|---|---|---|
| Provider real | Nenhum modelo real é chamado; os custos são centavos fictícios | O desafio pede modelos simulados. Fonte: [DEMO](DEMO.md) |
| Qualidade das respostas | Só os dois casos de privacidade recebem nota | O adapter simulado responde com uma frase fixa. Fonte: [EVALS](EVALS.md) |
| CLI do Dev | Não implementada; o Dev funciona só pela tela web | Fora do escopo por decisão registrada: uma CLI seria um segundo chamador do Gateway, que tem uma API key única guardada só no BFF. Evolução possível no roadmap, meses 4 a 6, com as chaves por chamador. Fonte: [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md) e [ROADMAP](ROADMAP.md) |
| Administração do orçamento | O limite por equipe vem do seed; não há API nem tela para alterá-lo | Roadmap, meses 2 a 3. Fonte: [ROADMAP](ROADMAP.md) |
| Login social e MFA | Só e-mail e senha | Roadmap, meses 7 a 9. Fonte: [ROADMAP](ROADMAP.md) |
| Vários tenants por usuário | Um usuário pertence a um tenant | Escolha do MVA. Fonte: SDD §9 |
| Histórico de resultados | A auditoria não guarda prompt nem resposta, e não há histórico de resultados | Em aberto nos fluxos; o MVA evita guardar conteúdo sem necessidade. Fonte: [FLUXOS](FLUXOS.md) e SDD §3 |

### Limites conhecidos do que foi construído

- **Roteamento:** decide só por tipo e tamanho, nunca pelo conteúdo. No eval, 9 de 12 casos concordam com o nosso julgamento; 2 saem subroteados e 1 superroteado. O custo total é igual nos dois conjuntos porque os erros se compensam. Fonte: [EVALS](EVALS.md).
- **Máscara de CPF e e-mail:** cobre CPF de 11 dígitos, com ou sem pontuação, e e-mails comuns. E-mail por extenso, CPF separado por espaços, nomes, telefones, RG e endereços passam sem máscara, e um número de 11 dígitos que não é CPF também é mascarado. Não é anonimização nem prevenção de perda de dados. Fonte: ADR 0010 do Gateway e [ADR-0001](decisoes/ADR-0001-politicas-do-mva.md).
- **Limite de requisições:** o throttle é global, e não por chamador; um chamador pode usar todo o orçamento de requisições. Fonte: `docs/SECURITY.md` do Gateway.
- **API key:** uma chave única, sem rotação automática; trocar a chave tem uma janela curta em que quem ainda usa a antiga recebe `401`. Fonte: `docs/SECURITY.md` do Gateway.
- **Evals:** doze casos sintéticos não representam o tráfego real, e os rótulos são um julgamento. Fonte: [EVALS](EVALS.md).

### O que a demonstração não prova

- **Largura de celular:** conferida na Auditoria e no resultado do Office. As demais telas não foram conferidas nessa largura. Fonte: [DEMO](DEMO.md).
- **Navegadores:** o e2e roda no Chrome. O Firefox é opcional (`E2E_FIREFOX=1`) e não foi rodado; o WebKit não é coberto, porque o Safari não guarda cookie `Secure` em `http://localhost`.
- **Repetição:** a demonstração não se repete no mesmo banco, porque o orçamento consumido e a auditoria não se desfazem. Para repetir, criar um banco novo. Fonte: [DEMO](DEMO.md).
- **Prazo:** cinco dias de prazo efetivo, contra uma semana no enunciado; o plano foi desenhado para quatro. Fonte: SDD §7 e §9.
