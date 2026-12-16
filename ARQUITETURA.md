# Arquitetura da Órbita

A [matriz de requisitos](MATRIZ-REQUISITOS.md) identifica o que foi implementado e verificado em cada componente. A CLI do Dev ficou fora do escopo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)), e o que o [roadmap](ROADMAP.md) descreve é evolução proposta, e não implementação. O que ficou de fora está em [Limitações e fora do escopo](SDD.md#10-limitações-e-fora-do-escopo).

## Visão completa: o que as três frentes compartilham

```mermaid
flowchart TB
  subgraph FRENTES["Frentes: o que é específico de cada uma"]
    direction LR
    subgraph OFFICE["Órbita Office"]
      OF1["Tela de resumo<br/>texto ou documento"]
      OF2["Conectores de documentos<br/>e outros fluxos"]:::evolucao
    end
    subgraph DEV["Órbita Dev"]
      DV1["Tela de revisão<br/>de trecho de código"]
      DV2["CLI sobre o git diff<br/>fora do escopo"]:::evolucao
      DV3["Agentes integrados<br/>ao repositório e ao PR"]:::evolucao
    end
    subgraph GOV["Órbita Gateway: governança"]
      GV1["Tela de auditoria<br/>do TENANT_ADMIN"]
      GV2["Administração de orçamento<br/>e políticas"]:::evolucao
    end
  end

  BFF["BFF do web<br/>sessão em cookie HttpOnly"]

  subgraph SHARED["Camada compartilhada"]
    direction LR
    ID["Identidade<br/>senha, sessão, role"]
    CL["Clientes<br/>tenant, equipe, membro"]
    GW["Gateway<br/>roteamento, orçamento,<br/>máscara, auditoria"]
    OBS["Observabilidade<br/>logs JSON e trilha de auditoria"]
    EV["Avaliação de qualidade<br/>evals offline"]
  end

  OF1 --> BFF
  DV1 --> BFF
  GV1 --> BFF
  BFF --> GW
  DV2 -.-> GW
  DV3 -.-> GW
  GW --> ID
  GW --> CL
  GW --> OBS
  EV -->|"offline, sobre a regra real"| GW
  GW --> MOD["Modelos: dois adapters simulados<br/>providers reais na evolução"]
  ID & CL & GW --> DB[("PostgreSQL único<br/>isolamento por tenant_id<br/>e por relação")]

  classDef evolucao stroke-dasharray: 5 5
```

Caixas e setas tracejadas são evolução; o resto está construído e coberto por testes. Todo pedido de IA das três frentes passa pelo Gateway, e nenhuma frente fala direto com um modelo: é isso que permite saber quem usa o quê, quanto custa e que dados saem.

| Peça | Compartilhada ou específica | Hoje (MVA) | Evolução |
|---|---|---|---|
| Identidade | Compartilhada | Senha e sessão no próprio Gateway, `role` `MEMBER` ou `TENANT_ADMIN`; cada usuário pertence a um único tenant, que pode ter vários usuários, e pode estar em várias equipes desse tenant ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)) | SSO e MFA por exigência de cliente; serviço próprio quando houver um segundo consumidor |
| Clientes | Compartilhada | Tenant, equipe e membro, criados pelo seed; o tenant vem sempre da sessão, e as chaves compostas `(id, tenant_id)` impedem relacionar registros de tenants diferentes | Cadastro de cliente e administração pelo `TENANT_ADMIN` |
| Gateway | Compartilhada | Roteamento por tipo e tamanho, orçamento mensal por equipe com reserva atômica, máscara de CPF e e-mail e auditoria em que nenhuma linha é apagada e só um pedido `PENDING` pode ser concluído | Providers reais, políticas e limites por tenant |
| Observabilidade | Compartilhada | Uma linha de log JSON por requisição (`http_request`) e por evento (`app_error`, `model_call_failed`, eventos de login e logout), com o request id. Os eventos de autenticação ficam só nesse log; a trilha de auditoria, que é dos pedidos de IA, guarda modelo e custo por usuário e equipe. Não há métricas, painéis nem alarmes | Métricas por tenant, alarmes e tracing |
| Avaliação de qualidade | Compartilhada | `npm run evals` usa o roteador, a máscara e os adapters do Gateway. São 12 casos de roteamento, oito de conteúdo e dois de privacidade ([EVALS](EVALS.md)). | Avaliação humana, casos de uso reais autorizados e comparação entre versões de provedores |
| Office | Específica | Tela de resumo de texto ou documento ([FLUXOS](FLUXOS.md)) | Documentos maiores, conectores e outros fluxos |
| Dev | Específica | Tela de revisão de trecho de código; a CLI ficou fora do escopo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)) | Integração com repositório e PR, e agentes, que pedem execução assíncrona |
| Gateway, como frente | Específica | Tela de auditoria do tenant, só para o `TENANT_ADMIN`; o saldo das equipes aparece nas telas do Office e do Dev | Administração de orçamento e políticas, com histórico ([roadmap](ROADMAP.md), meses 2–3) |

## Contexto e componentes

O que está construído hoje, peça por peça.

```mermaid
flowchart LR
  U[Usuários] --> W[Órbita Web<br/>Office e Dev]
    W --> BFF[BFF<br/>sessão e proxy]
  BFF --> API[Gateway API<br/>Express modular]
  API --> AUTH[Autenticação e autorização<br/>sessão, tenant, equipe, role]
  API --> POL[Políticas<br/>tenant, equipe, orçamento]
  API --> ROUTE[Roteamento e proteção de dados]
  ROUTE --> AD[Adapter modelo econômico]
  ROUTE --> AV[Adapter modelo avançado]
  API --> DB[(PostgreSQL<br/>identidade, políticas, consumo, auditoria)]
  API --> OBS[Logs JSON e trilha de auditoria<br/>sem métricas nem alarmes]
  API --> EVAL[Evals offline]
```

O Office e o Dev compartilham identidade, Gateway, políticas, persistência, observabilidade e critérios de avaliação. Cada fluxo mantém sua interface e instruções próprias; o Dev não tem CLI nesta entrega: ela exigiria um segundo chamador do Gateway, e a decisão está no [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md). O BFF protege os tokens da aplicação no navegador e encaminha as chamadas ao backend conforme as regras do template web.

## Fluxo de uma solicitação

1. O usuário autentica-se. A API valida a senha e cria a sessão. A cada pedido seguinte, o BFF envia a API key (que identifica o BFF) e o token de acesso (que identifica o usuário); a API confere a assinatura e a validade do token, que a sessão continua ativa (não encerrada por logout nem por reuso de refresh) e que o usuário existe. Não há campo de usuário ativo ou bloqueado.
2. O BFF envia a solicitação autenticada à API.
3. A API deriva usuário e tenant do contexto autenticado (`User.tenantId`) e confere que o usuário é membro da equipe escolhida. O corpo do pedido aceita só `teamId`, `taskType` e `input`: o schema é estrito, e um campo a mais, como um `tenantId`, recebe `400` logo depois da autenticação, sem roteamento, reserva nem auditoria. Uma equipe de outro tenant, uma em que o usuário não está e uma que não existe recebem o mesmo `404`, registrado na auditoria sem guardar o id enviado.
4. O roteador calcula o indicador de complexidade (tipo de tarefa e tamanho da entrada) e escolhe um adapter segundo regra determinística ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
5. A API estima o custo do modelo escolhido e lê o limite da equipe. Sem orçamento configurado, o pedido é recusado com `403`.
6. Numa transação, a API reserva o custo de forma atômica (um UPDATE condicional que só soma se couber no limite) e grava a linha de auditoria `PENDING`. Se não couber, grava a recusa `BUDGET_EXCEEDED` com custo zero e responde `429`.
7. Fora dessa transação, a camada de privacidade troca CPFs e e-mails por `[CPF]` e `[EMAIL]`; o roteamento e o custo usam o texto original, e a resposta conta quantos valores foram mascarados ([ADR 0010 do Gateway](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/docs/adr/0010-masking-cpf-and-email-before-the-model.md)). Em seguida o adapter simulado é chamado, sem transação nem lock aberto.
8. Com sucesso, a linha `PENDING` é concluída como `SUCCESS`. Em timeout ou erro do adapter, a devolução da reserva e a conclusão da linha (`MODEL_TIMEOUT` ou `MODEL_ERROR`) acontecem juntas numa transação. Se o processo for interrompido entre a reserva e a conclusão, a linha pode ficar `PENDING` e a reserva não é devolvida; não há rotina de reconciliação no MVA (ADR 0009 do `orbita-gateway-api`).
9. A API retorna ao BFF o resultado simulado, o modelo, o motivo, o custo e o saldo da equipe. A auditoria nunca guarda o prompt nem a resposta.

## Limites e trade-offs

- **Monólito modular:** reduz infraestrutura e acelera demonstração para equipe pequena. A separação interna por módulo permite evolução. Separar serviços só quando escala, isolamento operacional, ciclo de release ou ownership justificar o custo.
- **PostgreSQL e Prisma:** simplificam integridade relacional e oferecem transações/locks para orçamento. A prova de concorrência precisa usar banco real.
- **Modelos simulados:** tornam custo e resultado repetíveis e eliminam dependência externa na apresentação. Não provam qualidade de provider real, latência ou preço de mercado.
- **BFF:** mantém tokens fora do JavaScript e aproveita a estrutura existente. Acrescenta processo e configuração local.
- **Idioma da interface:** o Órbita Web abre sempre em português, sem olhar o idioma do navegador, e mantém o inglês como escolha no seletor. A tela mostra a saída como recebida. As mensagens do Gateway são em português e as frases extraídas conservam o idioma da entrada.
- **Autenticação integrada ao Gateway** ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)): um serviço e um banco só, sem chamada de rede por pedido, mas a identidade fica acoplada ao Gateway. Sinais para extraí-la como serviço: um segundo consumidor, SSO corporativo exigido por cliente ou necessidade de disponibilidade independente. Login social e MFA ficam fora da primeira fatia.

## Evolução de 1 para 20 clientes

O MVA foi deixado simples de propósito: um cliente interno, dois tenants de demonstração e um time pequeno. A tabela diz o que reforçar quando a plataforma passar a atender outras empresas, o sinal que indica a hora, e o que custa esperar demais. Os sinais são observáveis; nenhum número de corte foi medido aqui, então os limiares ficam para quando houver tráfego real.

| Tema | Simples hoje (MVA) | Reforço | Sinal de que a hora chegou | Custo de esperar |
|---|---|---|---|---|
| Observabilidade | Logs JSON e trilha de auditoria; sem métricas, painéis nem alarmes | Métricas por tenant (pedidos, custo, latência, falhas do modelo), alarmes e tracing | O primeiro cliente externo com SLA, ou a primeira pergunta sobre gasto ou lentidão de um cliente que só se responde lendo logs à mão | Os outros sinais desta tabela ficam invisíveis, e os problemas chegam pelo cliente |
| Isolamento de dados | Banco único e tenant derivado da sessão. Usuários, equipes, membros, orçamentos e auditoria têm `tenant_id`, com chaves compostas `(id, tenant_id)`; o consumo mensal se isola pela equipe, a sessão pelo usuário e o contador de login pela chave. Sem RLS | Row Level Security do PostgreSQL como segunda barreira; banco ou schema por cliente só para quem exigir | Contrato ou regulação de um cliente que exija isolamento físico ou residência de dados, ou qualquer falha de um teste de acesso cruzado | Um erro de consulta expõe dados entre empresas; migrar para banco por cliente com 20 clientes no ar é caro |
| Clientes e administração | Tenants, equipes e orçamentos criados pelo seed | Cadastro de cliente e administração pelo `TENANT_ADMIN`, com histórico de alterações | O segundo cliente real, ou o primeiro pedido de cliente para mudar um limite | Toda mudança vira trabalho do time, sem trilha de quem mudou o quê |
| Identidade | Senha e sessão no Gateway; cada usuário pertence a um único tenant | SSO corporativo e MFA; serviço de identidade separado | Um cliente exigir SSO para fechar contrato, ou um segundo consumidor da identidade ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)) | Venda travada, e senhas de 20 empresas guardadas por nós |
| Limites por cliente | Throttle global da API (50 requisições por segundo, rajada de 100), rate limit só no login; o orçamento é o único limite por cliente | Rate limit e cota por tenant | Respostas `429` para clientes que não causaram o pico, ou um tenant ocupando sozinho boa parte do throttle | Um cliente degrada o serviço de todos |
| API key | Uma chave, usada só pelo BFF, sem rotação; trocar a chave dá `401` a quem ainda usa a antiga | Várias chaves com rotação, e uma por chamador | O primeiro chamador além do BFF (a CLI do Dev, a integração de um cliente) ou uma política que exija rotação | Revogar um chamador derruba todos |
| Providers e roteamento | Dois adapters simulados; regra por tipo e tamanho, 9 de 12 casos de acordo no eval | Providers reais atrás de configuração, fallback entre eles e regra revista com dados | O piloto com usuários reais, e reclamações de qualidade em pedidos que foram ao modelo econômico | Custo ou qualidade errados sem ninguém perceber |
| Chamada ao modelo | Síncrona, dentro da requisição: o adapter desiste em 10 s, a função em 15 s | Fila e processamento assíncrono para tarefas longas | Linhas `model_call_failed` com timeout ficando frequentes, ou fluxos que passam disso por natureza (agentes do Dev, documentos longos) | Pedidos longos falham, e os agentes do Dev não cabem no modelo |
| Conexões com o banco | Pool de 2 conexões por container, sem pooler ([SERVERLESS.md do Gateway](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/docs/SERVERLESS.md)) | Teto de concorrência da função e um pooler (RDS Proxy ou PgBouncer) | Concorrência de pico vezes o pool chegando perto do `max_connections`, ou erros de conexão | Erros justamente nos picos de uso |
| Auditoria | Tabela no banco da aplicação em que nenhuma linha é apagada e só a conclusão de um pedido `PENDING` é permitida; sem retenção nem exportação | Retenção por política, exportação por cliente e arquivo frio | O primeiro pedido de exportação ou de retenção contratual, ou a tela de auditoria ficando lenta | Obrigação contratual descumprida e uma tabela que só cresce |
| Monólito modular | Um serviço, com módulos de limites claros | Separar um módulo em serviço | Escala independente, um time com ownership próprio ou ciclos de release diferentes | Separar cedo custa infraestrutura e coordenação; tarde, um deploy acoplado atrasa todos |

**Ordem.** A observabilidade vem primeiro porque é ela que torna os outros sinais visíveis. Isolamento, cadastro de clientes e SSO vêm antes do segundo cliente externo, porque a falta de cada um bloqueia a venda ou cria um risco que não se corrige depois. Os demais esperam o sinal: fazê-los antes custaria tempo de um time pequeno sem resolver um problema real. A sequência por fase está no [roadmap](ROADMAP.md).

## Diagramas complementares

O [ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md) detalha a simulação local. O Office seleciona frases mascaradas, monta rascunhos e identifica intenções. O Dev carrega o parser do TypeScript sob demanda para percorrer a árvore sintática de um trecho em memória. O aumento do pacote e o tempo do primeiro carregamento são custos dessa decisão. As políticas de identidade, orçamento e auditoria ficam no Gateway.

O fluxo de produto está em [FLUXOS.md](FLUXOS.md). O orçamento concorrente usa um UPDATE condicional por equipe e mês, e o timeout do adapter simulado devolve a reserva (ADR 0008 do `orbita-gateway-api` e [SDD](SDD.md)).
