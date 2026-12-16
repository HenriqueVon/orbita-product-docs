# Especificação de design de software (SDD)

**Estado: especificação aprovada pelo candidato e implementada.** Escrita antes do código: a primeira versão aprovada é o commit `08025e8` deste repositório (13/12/2026, 19h17), e o primeiro commit de código do Gateway é o `1a4e65b` (13/12/2026, 21h33). O enunciado oficial é a fonte dos requisitos. Este documento registra as decisões e o que foi construído; o que ficou de fora está na seção 10.

## 1. Objetivo

Construir uma fatia demonstrável da Órbita para mostrar um Gateway de IA com governança básica para dois tenants, mais um fluxo de usuário do Office e um do Dev. O sistema deve tornar visíveis a autorização, a escolha de modelo, o controle de orçamento e a auditoria.

## 2. Requisitos do desafio

O que o enunciado da DB pede, sem as decisões do projeto, que estão na seção 3 e na tabela da seção 9.

1. Receber pedidos de usuários de dois tenants, com dados isolados entre eles.
2. Rotear cada pedido para um entre dois modelos, por uma regra simples, como custo contra complexidade. Os modelos podem ser simulados (é uma permissão, não uma exigência).
3. Aplicar orçamento mensal por equipe, com aviso e bloqueio.
4. Registrar uma trilha de auditoria: quem pediu, quando, qual modelo e qual custo.
5. Como requisito desejável, mascarar CPF e e-mail antes de enviar o pedido ao modelo.
6. Prototipar um fluxo Office e um fluxo Dev sobre o mesmo Gateway, cada um com diagrama ou storyboard, protótipo mínimo que funcione (interface simples ou linha de comando) e uma nota de uma linha sobre a escolha.
7. Entregar a arquitetura da Órbita completa (o que as três frentes compartilham e o que é específico), as decisões e o que se trocou por elas, o que ficou simples de propósito, o que reforçar de 1 para 20 clientes e o sinal de que a hora chegou, e um roadmap de 12 meses em fases.
8. Entregar a especificação escrita antes do código (este SDD), o código com testes automatizados e um conjunto pequeno de casos que avalie a qualidade das respostas (evals), o registro do uso de IA, incluindo o que precisou ser corrigido, e as instruções para rodar o projeto.

Regras do enunciado: prazo de uma semana, apresentação de 20 minutos, linguagem e ferramentas livres, uso de IA declarado e entrega parcial aceita com o que ficou de fora documentado. Os critérios a mais deste projeto (gates, verificação completa por mudança, ensaio da demonstração) são escolhas internas de qualidade, não exigências da DB.

## 3. Decisões confirmadas pelo candidato

- Três repositórios: `orbita-gateway-api`, `orbita-assistant-web` e `orbita-product-docs`.
- Documentação, commits e pull requests em português brasileiro; código em inglês.
- Office e Dev começam no mesmo projeto frontend.
- A autenticação fica dentro do backend do Gateway ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)).
- O MVA deve priorizar login por senha, sessão e validação de acesso. Login social e MFA ficam para o roadmap.
- O uso de IA, que o enunciado espera e pede que seja declarado, está registrado de forma factual no [USO-DE-IA](USO-DE-IA.md): ChatGPT/Codex no planejamento, na documentação inicial e na revisão independente, e Claude Code na implementação, sob decisão e autorização do candidato.
- Mudanças de backend/frontend que alterem comportamento ou decisões exigem atualização correspondente neste repositório.
- Fluxo de trabalho Git com `main` e `develop` protegidas por PR quando a plataforma permitir. Hooks locais servem de salvaguarda, sem garantia contra bypass.
- No MVA, cada usuário pertence a um único tenant; um tenant pode ter vários usuários, e um usuário pode estar em várias equipes do seu tenant. Usuários, equipes, orçamentos e auditoria são isolados por tenant. Essa é uma escolha de escopo simples coerente com o requisito de dois tenants, e não uma regra explicitamente detalhada no enunciado.
- No Gateway, o tenant é o modelo `Tenant`, e cada usuário tem um único `tenantId`. As equipes (`Team`, `TeamMember`) pertencem ao tenant. A equipe é escolhida entre as do usuário; a API valida a participação e deriva o tenant do contexto autenticado. O corpo do pedido não aceita um `tenantId` nem outro campo além dos previstos: o schema é estrito e responde `400`. O isolamento é direto nas tabelas com `tenant_id` (usuários, equipes, membros, orçamentos e auditoria) e indireto nas demais: o consumo mensal pela equipe, a sessão pelo usuário.
- Sessão: login por senha (Argon2id), refresh token com rotação e detecção de reuso, logout e logout-all, JWT de acesso validado localmente, com consulta à sessão e ao usuário a cada pedido (a sessão precisa estar ativa e o usuário existir; não há campo de usuário ativo ou bloqueado), rate limit de login e `GET /auth/me` nativo com o nome do usuário. Contrato esperado pelo BFF: `docs/API-CONTRACT.md` do `orbita-assistant-web`.
- O roteamento é decidido pelo servidor a cada pedido, por um indicador simples de complexidade (tipo de tarefa e tamanho da entrada), com limiar em configuração. Os dois fluxos podem usar os dois modelos, e a resposta informa o modelo e o motivo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
- O Dev tem uma tela web. A CLI que revisaria o `git diff` em stage ficou fora do escopo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
- Os custos simulados são valores inteiros em centavos, definidos como constantes no código do Gateway (`orbita-lite` 2 mais 1 por 1.000 caracteres iniciados; `orbita-pro` 10 mais 5 por 1.000). O aviso ocorre em 80% do limite mensal por equipe, também constante no código; o limiar do roteamento e o tempo limite do adapter vêm de variáveis de ambiente (`ROUTING_COMPLEXITY_THRESHOLD`, padrão 3, e `ADAPTER_TIMEOUT_MS`, padrão 10 s); pedidos que ultrapassariam 100% são bloqueados. Sem orçamento, a chamada é bloqueada.
- A API reserva o custo estimado atomicamente antes do adapter. Em timeout do adapter simulado, a reserva é liberada sem custo. Provider real com cobrança incerta está fora do MVA e exige política de reconciliação própria.
- O período mensal usa UTC.
- A auditoria guarda tenant, equipe, usuário, instante UTC, modelo, custo e resultado/status, sem prompt nem resposta. A consulta é limitada ao tenant e a usuários com `role` `TENANT_ADMIN`; `MEMBER` não a lê.
- A máscara de CPF/e-mail foi incluída: o Gateway troca os valores por `[CPF]` e `[EMAIL]` antes do adapter, e a prova observa o payload entregue ao adapter, com dados sintéticos. O roteamento e o custo continuam sobre o texto original. Não é anonimização: e-mail por extenso, CPF separado por espaços, nomes, telefones, RG e endereços passam.
- Os evals têm duas camadas, sobre adapters simulados. O roteamento tem 12 casos sintéticos com o modelo adequado rotulado, e foi executado: 9 concordam com o rótulo. A qualidade das respostas tem oito casos sintéticos (quatro Office e quatro Dev) com regras declaradas no dataset, que pontuam a resposta real do adapter: Office 0 de 24 e Dev 2 de 20, porque o adapter simulado responde com uma frase fixa. Os dois casos de privacidade (PRIV-01 e PRIV-02) conferem, sem pessoa, que nenhum valor sintético chega ao adapter, e passam. Resultados simulados são identificados como tais. Veja o [EVALS](EVALS.md).

## 4. Proposta de escopo MVA

### Incluído

- API modular única para autenticação (módulo próprio), Gateway, autorização, equipes/orçamentos, auditoria e adapters de modelos.
- Persistência relacional e dois tenants com dados sintéticos.
- Dois adapters simulados com custos definidos em código (constantes) e resultados determinísticos para demo.
- Regra simples por pedido, calculada na API a partir do tipo de tarefa e do tamanho da entrada, para decidir entre modelo econômico e avançado.
- Contabilização mensal por equipe com bloqueio seguro diante de disputa simultânea.
- Aviso ao atingir 80% do limite (constante no código).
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

A auditoria é uma linha por pedido, os recusados inclusive. O pedido que chega ao modelo é gravado `PENDING` na mesma transação da reserva do orçamento; o modelo é chamado fora dela; depois a linha é concluída como `SUCCESS`, ou, em timeout ou erro tratado, a devolução da reserva e a conclusão (`MODEL_TIMEOUT` ou `MODEL_ERROR`) acontecem juntas numa transação. As recusas nascem finais: `BUDGET_EXCEEDED` com custo zero, `BUDGET_NOT_CONFIGURED` e `TEAM_ACCESS_DENIED`, este sem equipe e sem guardar o id enviado. O banco garante, por gatilho, que nenhuma linha é apagada e que só uma linha `PENDING` muda, e apenas no status, no custo e no instante de conclusão; por CHECK, que só uma linha `PENDING` fica sem instante de conclusão e só o `TEAM_ACCESS_DENIED` fica sem equipe; e, pelas chaves compostas, que equipe e usuário são do mesmo tenant da linha. Se o processo for interrompido entre a reserva e a conclusão, a linha fica `PENDING` com a reserva contada; a reconciliação dessas linhas está fora do MVA. A leitura é do `TENANT_ADMIN` do próprio tenant (decisão no ADR 0009 do `orbita-gateway-api`). A reserva é um UPDATE condicional por equipe e mês, que trava a linha e só soma o custo se o total couber no limite; pedidos simultâneos nunca passam do limite juntos (decisão e prova no ADR 0008 do `orbita-gateway-api`). Em timeout ou falha do adapter simulado, a reserva é devolvida. A reconciliação com um provider real, que pode cobrar por uma chamada sem resposta, continua fora do MVA. Não alegar garantia de exactly-once junto a provider externo.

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
| Tenancy | Dois tenants com dados isolados; não define quantos tenants por usuário | Cada usuário pertence a um único tenant, que pode ter vários usuários; o usuário pode estar em várias equipes do seu tenant | [ADR-0001](decisoes/ADR-0001-politicas-do-mva.md), [ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md) |
| Autenticação | Não especificada | Dentro do Gateway, por senha e sessão; sem login social nem MFA | [ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md) |
| Roteamento | Regra simples, como custo contra complexidade | Por pedido, pelo tipo de tarefa e o tamanho da entrada | [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md) |
| Modelos | Podem ser simulados | Dois adapters simulados determinísticos; nenhum provider real | Seção 4 |
| Evals | Um conjunto pequeno de casos que avalie a qualidade das respostas | Sobre adapters simulados. Qualidade: 10 casos (dataset v3), todos pontuados sobre a resposta real do adapter por regras; privacidade 4 de 4, Office 0 de 24 e Dev 2 de 20, porque a resposta simulada é uma frase fixa (atendido, com nota baixa). Por decisão do projeto, um segundo conjunto, de roteamento, com 12 casos executados | [EVALS](EVALS.md) |
| Dev | Interface simples ou linha de comando | Tela web; a CLI ficou fora do escopo | [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md) |
| Máscara de CPF e e-mail | Desejável | Incluída na S5, com os limites da detecção documentados | Seção 3 |

## 10. Limitações e fora do escopo

Esta seção lista o que a solução não faz ou não prova hoje, com a fonte de cada item. O que está aqui é uma decisão de escopo ou um limite conhecido, e não uma pendência escondida.

### O que ficou de fora de propósito

| Tema | O que não existe | Por quê / onde está o plano |
|---|---|---|
| Provider real | Nenhum modelo real é chamado; os custos são centavos fictícios | O enunciado permite modelos simulados, e o projeto optou por eles: a demonstração fica repetível, sem custo e sem enviar dados a terceiros. Fonte: [DEMO](DEMO.md) |
| Qualidade das respostas | Office e Dev são pontuados por regras, não por avaliação semântica, e a nota é baixa | O adapter simulado responde com uma frase fixa, que não depende do pedido. A evolução para simuladores que dependem do conteúdo está decidida e não implementada; os evals que vão medi-la já existem. Fontes: [EVALS](EVALS.md) e [ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md) |
| CLI do Dev | Não implementada; o Dev funciona só pela tela web | Fora do escopo por decisão registrada: uma CLI seria um segundo chamador do Gateway, que tem uma API key única guardada só no BFF. Evolução possível no roadmap, meses 4 a 6, com as chaves por chamador. Fonte: [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md) e [ROADMAP](ROADMAP.md) |
| Administração do orçamento | O limite por equipe vem do seed; não há API nem tela para alterá-lo | Roadmap, meses 2 a 3. Fonte: [ROADMAP](ROADMAP.md) |
| Login social e MFA | Só e-mail e senha | Roadmap, meses 7 a 9. Fonte: [ROADMAP](ROADMAP.md) |
| Vários tenants por usuário | Cada usuário pertence a um único tenant (pode estar em várias equipes dele) | Escolha do MVA. Fonte: SDD §9 |
| Histórico de resultados | A auditoria não guarda prompt nem resposta, e não há histórico de resultados | Em aberto nos fluxos; o MVA evita guardar conteúdo sem necessidade. Fonte: [FLUXOS](FLUXOS.md) e SDD §3 |

### Limites conhecidos do que foi construído

- **Roteamento:** decide só por tipo e tamanho, nunca pelo conteúdo. No eval, 9 de 12 casos concordam com o nosso julgamento; 2 saem subroteados e 1 superroteado. O custo total é igual nos dois conjuntos porque os erros se compensam. Fonte: [EVALS](EVALS.md).
- **Máscara de CPF e e-mail:** cobre CPF de 11 dígitos, com ou sem pontuação, e e-mails comuns. E-mail por extenso, CPF separado por espaços, nomes, telefones, RG e endereços passam sem máscara, e um número de 11 dígitos que não é CPF também é mascarado. Não é anonimização nem prevenção de perda de dados. Fonte: ADR 0010 do Gateway e [ADR-0001](decisoes/ADR-0001-politicas-do-mva.md).
- **Limite de requisições:** o throttle é global, e não por chamador; um chamador pode usar todo o orçamento de requisições. Fonte: `docs/SECURITY.md` do Gateway.
- **API key:** uma chave única, sem rotação automática; trocar a chave tem uma janela curta em que quem ainda usa a antiga recebe `401`. Fonte: `docs/SECURITY.md` do Gateway.
- **Evals:** doze casos sintéticos não representam o tráfego real, e os rótulos são um julgamento. Fonte: [EVALS](EVALS.md).

### O que a demonstração não prova

- **Largura de celular:** conferida na Auditoria e no resultado do Office. As demais telas não foram conferidas nessa largura. Fonte: [DEMO](DEMO.md).
- **Navegadores:** o e2e completo roda no Chrome. No CI do web, o job `e2e-firefox` roda só as specs de sessão e de segurança no Firefox (`E2E_FIREFOX=1`) e passou nas execuções de 16/12/2026; localmente o Firefox é opcional e não foi rodado. O WebKit não é coberto, porque o Safari não guarda cookie `Secure` em `http://localhost`.
- **Repetição:** a demonstração não se repete no mesmo banco, porque o orçamento consumido e a auditoria não se desfazem. Para repetir, criar um banco novo. Fonte: [DEMO](DEMO.md).
- **Prazo:** cinco dias de prazo efetivo, contra uma semana no enunciado; o plano foi desenhado para quatro. Fonte: SDD §7 e §9.
