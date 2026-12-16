# Preparação e roteiro da demonstração

**Roteiro de 20 minutos.** O roteiro foi escrito em 14/12/2026, e as capturas abaixo foram refeitas em 16/12/2026, com as correções da revisão independente, seguindo exatamente este passo a passo sobre um banco recém-criado. Todos os dados são sintéticos.

## Preparação

Requisitos: Node.js 24 e npm, Docker com o Compose (o banco é o PostgreSQL 17 do `docker-compose.yml`) e o Chrome. Nada depende de serviço pago nem de internet ao vivo: os dois modelos são simulados. Os README dos dois repositórios de código trazem os mesmos passos com mais detalhe.

### 1. Gateway (`orbita-gateway-api`)

```bash
npm ci
cp .env.example .env
```

No `.env`, defina `API_KEY` (16 caracteres ou mais), `JWT_SECRET` (32 caracteres ou mais) e `SEED_PASSWORD` (12 caracteres ou mais; é a senha dos quatro usuários da demonstração). Se a porta 3000 ou a 5432 estiverem ocupadas, defina `PORT` e `DB_PORT` com portas livres; ao mudar `DB_PORT`, use a mesma porta nas **três** URLs do banco (`DATABASE_URL`, `SHADOW_DATABASE_URL` e `TEST_DATABASE_URL`).

```bash
npm run prisma:generate
docker compose up -d --wait
npx prisma migrate deploy
npm run seed
npm run dev
```

O `migrate deploy` aplica as migrations sem criar nenhuma nova, o que serve a um banco novo. A API escuta em `http://localhost:<PORT>/v1/api`.

### 2. Web (`orbita-assistant-web`)

```bash
npm ci
cp .dev.vars.example .dev.vars
```

No `.dev.vars` (nunca o versione), defina `API_URL=http://127.0.0.1:<PORT>/v1/api`, com a `PORT` do Gateway, e a mesma `API_KEY` do `.env` do Gateway. Use `127.0.0.1`, e não `localhost`. A seção "Contra o Gateway local" do `docs/DEVELOPMENT.md` do `orbita-assistant-web` explica o porquê. Depois, em dois terminais:

```bash
npm run dev:functions
npm run dev:web
```

Abra `http://localhost:5173`. As portas usadas são 3000 (ou a de `PORT`), 8788 e 5173. A interface abre em português, e o inglês fica no seletor.

### Usuários e orçamentos da demonstração

Todos entram com a senha definida em `SEED_PASSWORD`.

| Usuário | Papel | Tenant | Equipes |
|---|---|---|---|
| `admin.alfa@example.com` | `TENANT_ADMIN` | Alfa Varejo | Atendimento, Engenharia |
| `membro.alfa@example.com` | `MEMBER` | Alfa Varejo | Atendimento |
| `admin.beta@example.com` | `TENANT_ADMIN` | Beta Seguros | Jurídico, Engenharia |
| `membro.beta@example.com` | `MEMBER` | Beta Seguros | Engenharia |

| Tenant | Equipe | Limite mensal |
|---|---|---|
| Alfa Varejo | Atendimento | R$ 5,00 |
| Alfa Varejo | Engenharia | R$ 0,60 |
| Beta Seguros | Engenharia | R$ 5,00 |
| Beta Seguros | Jurídico | sem orçamento (os pedidos são recusados) |

Os valores são simulados: `orbita-lite` custa 2 centavos mais 1 por 1.000 caracteres iniciados, e `orbita-pro` custa 10 mais 5 por 1.000.

### Antes de cada demonstração: banco limpo

**A demonstração não se repete no mesmo banco.** O orçamento do mês e a auditoria ficam gravados, a linha de auditoria não pode ser apagada (um trigger recusa) e rodar o seed de novo não zera o gasto. Depois de uma rodada, a equipe Engenharia do Alfa fica sem orçamento. Para recomeçar, apague o volume do banco e refaça os passos de banco do Gateway:

```bash
docker compose down -v
docker compose up -d --wait
npx prisma migrate deploy
npm run seed
```

O `down -v` apaga todos os bancos locais desse compose (desenvolvimento, shadow e teste).

## Roteiro

| Minutos | Conteúdo |
|---|---|
| 0–2 | Problema, contexto do produto e objetivo do MVA |
| 2–6 | Arquitetura, módulos compartilhados e trade-offs |
| 6–13 | Demo Office e Dev pelo Gateway; roteamento, aviso/bloqueio, auditoria e tentativa de acesso cruzado |
| 13–16 | Testes de isolamento/orçamento, resultado dos evals de roteamento (`npm run evals`) e os limites deles |
| 16–19 | Arquitetura-alvo, evolução de 1 para 20 e roadmap |
| 19–20 | Limitações, uso de IA e encerramento |

## Passo a passo da demonstração (minutos 6 a 13)

Siga na ordem. Os valores abaixo saem de um banco limpo.

**1. Office: pedido curto.** Entre como `admin.alfa`, abra o Office, escolha a equipe Atendimento e "Resumir o texto", use "Exemplo curto" e Enviar. Esperado: Órbita Lite (econômico), complexidade 1, custo R$ 0,03, motivo "complexidade 1 < 3: modelo econômico", e o orçamento em R$ 0,03 de R$ 5,00. A resposta traz o selo "Simulado".

**2. Office: pedido longo.** Use "Exemplo longo" e Enviar. Esperado: Órbita Pro (avançado), complexidade 3, custo R$ 0,25, motivo "complexidade 3 >= 3: modelo avançado", e o orçamento em R$ 0,28 de R$ 5,00.

**3. Dev: aviso de 80%.** Abra o Dev e escolha a equipe Engenharia, de limite R$ 0,60. Envie "Exemplo longo" duas vezes (Órbita Pro, R$ 0,20 cada) e "Exemplo curto" três vezes (Órbita Lite, complexidade 2, R$ 0,03 cada). A partir do quinto pedido o orçamento mostra R$ 0,49 de R$ 0,60, a barra fica vermelha e aparece "Atenção: esta equipe já usou 80% ou mais do orçamento mensal."

**4. Dev: bloqueio.** Envie "Exemplo longo" de novo. Seriam mais R$ 0,20, e a equipe tem R$ 0,11 de saldo. Esperado: "O saldo da equipe é insuficiente para este pedido. Nenhum valor foi cobrado." (HTTP 429), com o orçamento ainda em R$ 0,49. O orçamento não acabou: um pedido que caiba nos R$ 0,11, como o "Exemplo curto" (R$ 0,03), ainda é aceito. Faça esse pedido só ao final do roteiro, porque ele muda o consumo da Engenharia e acrescenta uma linha à auditoria.

**5. Membro e acesso cruzado.** Saia e entre como `membro.alfa`. O menu não tem "Auditoria", e a página `/audit` mostra "Acesso restrito". Em seguida, tente um pedido em uma equipe real de outro tenant: entre como `admin.beta`, abra o console do navegador e leia o `teamId` de uma equipe do Beta:

```js
await (await fetch('/api/ai/budgets', { headers: { 'X-Requested-With': 'orbita-assistant-web' } })).json();
```

Volte a entrar como `membro.alfa` e envie o pedido com esse id:

```js
const r = await fetch('/api/ai/requests', {
  method: 'POST',
  headers: { 'X-Requested-With': 'orbita-assistant-web', 'Content-Type': 'application/json' },
  body: JSON.stringify({ teamId: '<TEAM_ID_DO_BETA>', taskType: 'classify', input: 'texto sintético' }),
});
[r.status, await r.json()];
```

Esperado: `404 NOT_FOUND`, sem resposta do modelo e sem custo. Uma equipe de outro tenant, uma em que o usuário não está e uma que não existe respondem igual.

**6. Isolamento entre tenants.** Entre como `admin.beta` e abra a Auditoria. Esperado: "Nenhum pedido ainda", mesmo com o Alfa já tendo feito pedidos.

**7. Auditoria do administrador.** Entre como `admin.alfa` e abra a Auditoria. Esperado: 9 linhas, da mais nova para a mais antiga: o "Acesso negado" do membro (equipe "Não é uma equipe do usuário", R$ 0,00), o "Bloqueado: orçamento" da Engenharia (R$ 0,00), cinco pedidos concluídos da Engenharia e dois do Atendimento. Há filtros por equipe e por status, e o conteúdo de um pedido nunca é guardado.

## Evals (minutos 13 a 16)

No `orbita-gateway-api`, sem banco e sem `.env`:

```bash
npm run evals
```

Esperado: uma linha `evals_done` com `routingAgreed` 9 de `routingTotal` 12 e `qualityGraded` 2 de `qualityTotal` 6, e o relatório em `evals/results/<data>-evals.md`. O resultado, as três divergências e o que o eval não mede estão no [EVALS.md](EVALS.md). O ponto a mostrar: o custo total sai igual com as decisões do roteador e com os rótulos, porque um superroteamento e dois subroteamentos se compensam, e por isso o relatório separa as duas parcelas.

## Evidências

Capturas de tela de 16/12/2026, todas em 1280×1220, geradas com um Chrome automatizado (Playwright) seguindo o passo a passo acima sobre um banco limpo, com o navegador em inglês para provar que a interface abre em português. A altura de 1220 px cabe a tela inteira sem rolagem, então todas têm a mesma resolução. Antes de cada captura, o script conferiu os valores esperados do passo (modelo, motivo, custo, orçamento, mensagem e linhas da auditoria), e todos bateram. As imagens são o que a aplicação mostrou, sem edição. A captura da máscara foi tirada depois das sete oficiais, no mesmo banco, para não mudar os valores do roteiro.

| Passo | Captura |
|---|---|
| 1. Office, modelo econômico | ![Office com o modelo econômico](docs/demo/01-office-modelo-economico.png) |
| 2. Office, modelo avançado | ![Office com o modelo avançado](docs/demo/02-office-modelo-avancado.png) |
| 3. Dev, aviso de 80% | ![Dev com o aviso de 80%](docs/demo/03-dev-aviso-80.png) |
| 4. Dev, bloqueio de orçamento | ![Dev com o pedido bloqueado](docs/demo/04-dev-bloqueio-orcamento.png) |
| 5. Membro sem acesso à Auditoria | ![Auditoria restrita ao membro](docs/demo/07-auditoria-membro-restrito.png) |
| 6. Auditoria do Beta, vazia | ![Auditoria vazia do outro tenant](docs/demo/06-auditoria-isolamento-beta.png) |
| 7. Auditoria do administrador do Alfa | ![Auditoria do administrador do Alfa](docs/demo/05-auditoria-admin-alfa.png) |
| Extra. Máscara de CPF e e-mail (S5) | ![Office com um CPF e um e-mail mascarados antes do modelo](docs/demo/08-office-mascaramento.png) |

**Evidências automatizadas: registro histórico, por fatia** (14 e 15/12/2026). A última execução registrada de cada suíte está na linha Q-01 da [matriz](MATRIZ-REQUISITOS.md); os números abaixo são de execuções anteriores e não devem ser lidos como atuais.

- Gateway, `npm run test:integration`, com PostgreSQL real no banco `_test`: 7 arquivos e 106 testes passaram. Entre eles, `team-budget.concurrency.integration.spec.ts` prova que pedidos simultâneos nunca passam do limite, e `g1-gate.integration.spec.ts` percorre o fluxo inteiro com os dois tenants.
- Gateway, `npm run test:run`: 28 arquivos e 205 testes, com os 29 dos evals (a branch dos evals; sem eles, 24 arquivos e 176 testes).
- Gateway, `npm run evals` (15/12/2026): roteamento 9 de 12 concordam (75%); qualidade 2 de 6 avaliados, os dois de privacidade, que passam, conforme o [EVALS.md](EVALS.md).
- Gateway, depois da S5 (15/12/2026): `npm run test:run` com 29 arquivos e 238 testes, e `npm run test:integration` com 7 arquivos e 107 testes. Web: 24 arquivos e 277 testes.
- Web, `npm run test:run`: 24 arquivos e 277 testes, incluindo os de contrato pelo BFF real contra a API falsa.
- Web, `npm run test:e2e` (15/12/2026): 24 testes passam em cerca de 1 minuto, com o Chrome, o app construído e a API falsa. A suíte grava o inglês no navegador de cada teste e confere, numa spec própria, que a tela abre em português. Essa evidência vale a partir do merge da correção do e2e no web.

## Registro do ensaio

Em 15/12/2026 a preparação e o passo a passo foram seguidos do zero, em clones novos da branch `develop` dos dois repositórios. O ensaio foi feito pela IA, e não por uma pessoa independente.

| Etapa | Resultado |
|---|---|
| `npm ci` | Gateway em 50 s e web em 25 s |
| `.env` e `.dev.vars` | Criados a partir dos exemplos, com valores aleatórios novos e `PORT=3010`, porque a porta 3000 estava ocupada por outro projeto |
| `prisma:generate` e `migrate deploy` | As 3 migrations aplicadas num banco novo |
| `seed` | Os 4 usuários e os 3 orçamentos criados |
| `dev`, `dev:functions` e `dev:web` | As portas 3010, 8788 e 5173 de pé em cerca de 25 s |
| Passo a passo, 1 a 7 | Seguido com um Chrome automatizado. Os valores saíram iguais aos esperados: modelos, complexidades, motivos, custos, orçamento (R$ 0,49 de R$ 0,60), o `429`, o `404` sem resposta do modelo, a auditoria do Beta vazia e as 9 linhas da auditoria do Alfa |
| `npm run evals` | 9 de 12 no roteamento e 2 de 6 na qualidade. A linha esperada neste documento estava desatualizada (0 de 5) e foi corrigida |

**O que não foi ensaiado nesse dia:** o `docker compose up -d`, porque já havia um PostgreSQL local em outra porta; ele foi provado em 16/12/2026 (abaixo).

### Ensaios de 16/12/2026

Também feitos pela IA, em clones novos da `develop`, depois das correções da revisão independente. Nenhum dependeu de `node_modules`, `.env`, `.dev.vars` ou banco já existentes: cada um teve um PostgreSQL próprio, criado pelo `docker compose up -d --wait` do Gateway numa porta livre, e foi apagado no fim.

| Ensaio | Resultado |
|---|---|
| Instalação limpa, seguindo só os README | `npm ci` nos dois repositórios, banco saudável, `prisma generate`, `migrate deploy`, seed, API, Functions e Vite de pé; login, um pedido no Office, um no Dev e a Auditoria com os dois pedidos. No clone, `npm run evals` (9 de 12) e `npm run test:integration` (7 arquivos e 116 testes) passaram. O ensaio achou o nome fixo do container no compose, que quebrava um segundo clone, e ele foi removido |
| Passo a passo, 1 a 7, e as capturas | Todos os valores esperados conferidos por script, e as oito capturas tiradas |
| Validações adicionais, num segundo banco limpo | Aviso a partir de 80% (49 de 60); bloqueio com `429 BUDGET_EXCEEDED` e o consumo parado em 49; o pedido barato seguinte aceito (52 de 60); entrada só com espaços, tabulações ou quebras de linha recusada com `400`, sem cobrança e sem linha de auditoria, e a tela pedindo texto; troca de equipe depois de uma resposta apagando o resultado e mostrando o orçamento da nova equipe; um CPF e um e-mail mascarados, sem os dados na resposta; o `TENANT_ADMIN` lendo a auditoria, sem o texto dos pedidos; o `MEMBER` recebendo `403`; o Beta sem ver as equipes nem a auditoria do Alfa, e recebendo `404` ao pedir numa equipe do Alfa; a equipe sem orçamento recebendo `403` |

**O que segue sem ensaio:**
- **Uma pessoa independente:** os passos foram executados por script, e o tempo de uma pessoa não foi medido.
- **O roteiro falado de 20 minutos:** não foi ensaiado.

## O que esta demonstração não cobre

- **Modelos simulados:** nenhum provider real é chamado, e os custos são centavos fictícios.
- **Máscara de CPF e e-mail** (S5): fora do passo a passo, mas com captura própria (a última da tabela). Para vê-la, enviar no Office um texto com um CPF e um e-mail sintéticos (por exemplo `000.000.000-00` e um endereço `@example.com`): o resultado diz quantos foram mascarados antes do modelo. Ela não é anonimização, e os limites estão no ADR 0010 do Gateway.
- **CLI do Dev** (S7): fora do escopo, por decisão registrada no [ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md). O Dev funciona só pela tela web.
- **Qualidade das respostas:** os evals pontuam Office e Dev sobre a resposta real do adapter, e a nota é baixa, porque o adapter simulado responde com uma frase fixa. A tela mostra essa frase, com o selo "Simulado".
- **Largura de celular:** conferida na Auditoria e no resultado do Office (em 375 px). As demais telas não foram conferidas nessa largura.

Não relatar como concluída nenhuma evidência ainda não produzida.
