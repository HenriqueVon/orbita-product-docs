# Evidências da entrega

Execução local em 16/12/2026. Os resultados abaixo correspondem à versão com os simuladores por tarefa e o dataset de qualidade v3. Consulte a [instalação](INSTALACAO.md), os [evals](EVALS.md) e a [matriz](MATRIZ-REQUISITOS.md).

| Suíte | Execução | Resultado |
|---|---|---|
| Gateway | `npm run test:run` | 311 testes em 32 arquivos |
| Integração com PostgreSQL 17 | `npm run test:integration` | 117 testes em 7 arquivos |
| Web | `npm run test:run` | 301 testes em 25 arquivos |
| Chrome e API falsa | `npm run test:e2e` | 24 testes |
| **Total** | **Quatro suítes** | **753 testes aprovados** |

Lint e TypeScript passaram nos dois projetos. O build da web passou. Os evals são executados separadamente das suítes.

## Como reproduzir os cenários

Siga a [instalação](INSTALACAO.md) até abrir a web, sem enviar os pedidos da verificação rápida. Use um banco novo com os [usuários e orçamentos iniciais](INSTALACAO.md#usuários-e-orçamentos-da-demonstração). Repetir o seed mantém o consumo e a auditoria.

Se usar o Compose integrado, siga as [instruções de isolamento do banco](INSTALACAO.md#instalação-integrada-com-docker-compose). Na instalação manual, escolha um nome de projeto Compose inédito. Por exemplo, use `docker compose -p orbita-evidencias up -d --wait` no passo do Gateway e `docker compose -p orbita-evidencias down` ao encerrar. Se precisar de outra porta, ajuste `DB_PORT` e as três URLs do banco antes de executar as migrações. O volume fica preservado ao encerrar.

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Entre como `admin.alfa@example.com`. No Office, escolha Atendimento e “Resumir o texto”. Envie “Exemplo curto”. | Órbita Lite, R$ 0,03. O resumo inclui o horário de abertura e o prazo de resposta. |
| 2 | Envie “Exemplo longo” na mesma equipe. | Órbita Pro, R$ 0,25. O consumo chega a R$ 0,28 de R$ 5,00. |
| 3 | No Dev, escolha Engenharia. Envie o exemplo longo duas vezes e o curto três vezes. | Dois pedidos de R$ 0,20 e três de R$ 0,03. O aviso de 80% aparece com R$ 0,49 de R$ 0,60 consumidos. |
| 4 | Envie o exemplo longo mais uma vez. | O Gateway responde `429 BUDGET_EXCEEDED`. O saldo continua em R$ 0,11. |
| 5 | Entre como `membro.alfa@example.com`. Abra `/audit` e faça a [verificação de acesso entre empresas](#acesso-entre-empresas) abaixo. | A tela mostra “Acesso restrito”. O pedido para uma equipe do Beta retorna `404 NOT_FOUND` sem cobrança. |
| 6 | Entre como `admin.beta@example.com` e abra a Auditoria. | Nenhum pedido registrado. |
| 7 | Volte como `admin.alfa@example.com` e abra a Auditoria sem filtros. | Nove registros. Dois pedidos do Atendimento e cinco da Engenharia foram concluídos. O bloqueio por orçamento e a recusa de acesso têm custo zero. |

Após conferir a auditoria, envie no Office em Atendimento um texto com `000.000.000-00` e `teste@example.com` para conferir a contagem de dados mascarados. No Dev em Engenharia, outro exemplo curto leva o consumo a R$ 0,52. Esses pedidos geram registros adicionais.

### Acesso entre empresas

No passo 5, obtenha o identificador de uma equipe do Beta. Abra a aplicação local em outro perfil de navegador, entre como `admin.beta@example.com` e execute no console dessa aba o seguinte comando.

```js
await (await fetch('/api/ai/budgets', {
  headers: { 'X-Requested-With': 'orbita-assistant-web' }
})).json();
```

Copie o `teamId` de uma das equipes em `items`. Na aba do membro Alfa, substitua `<TEAM_ID_DO_BETA>` pelo valor copiado e execute uma única vez. Confira o status e o corpo da resposta antes de seguir para o passo 6.

```js
const response = await fetch('/api/ai/requests', {
  method: 'POST',
  headers: { 'X-Requested-With': 'orbita-assistant-web', 'Content-Type': 'application/json' },
  body: JSON.stringify({ teamId: '<TEAM_ID_DO_BETA>', taskType: 'classify', input: 'texto sintético' }),
});
[response.status, await response.json()];
```

## Evidências

Chrome automatizado com Playwright, interface em português, área de 1280 × 1320 px, Gateway, Functions do Wrangler e PostgreSQL locais. O ensaio usou um banco descartável com as três migrações e dados sintéticos. As imagens são capturas originais das telas.

O Office consumiu R$ 0,28 em Atendimento. Em Engenharia, o aviso apareceu com R$ 0,49 de R$ 0,60. Um pedido adicional de R$ 0,20 recebeu 429. Um acesso a equipe de outro cliente retornou 404. A auditoria do Alfa tinha nove linhas e a do Beta estava vazia. O teste de máscara veio depois dessas verificações. O pedido de R$ 0,03 após a recusa foi aceito e levou o consumo a R$ 0,52. As telas de resultado de Office e Dev também foram conferidas em 375 px, sem rolagem horizontal.

| Passo | Captura |
|---|---|
| 1. Office, modelo econômico | ![Office com o modelo econômico](docs/demo/01-office-modelo-economico.png) |
| 2. Office, modelo avançado | ![Office com o modelo avançado](docs/demo/02-office-modelo-avancado.png) |
| 3. Dev, aviso de 80% | ![Dev com o aviso de 80%](docs/demo/03-dev-aviso-80.png) |
| 4. Dev, bloqueio de orçamento | ![Dev com o pedido bloqueado](docs/demo/04-dev-bloqueio-orcamento.png) |
| 5. Membro sem acesso à Auditoria | ![Auditoria restrita ao membro](docs/demo/07-auditoria-membro-restrito.png) |
| 6. Auditoria do Beta, vazia | ![Auditoria vazia do outro tenant](docs/demo/06-auditoria-isolamento-beta.png) |
| 7. Auditoria do administrador do Alfa | ![Auditoria do administrador do Alfa](docs/demo/05-auditoria-admin-alfa.png) |
| Extra. Máscara de CPF e e-mail | ![Office com um CPF e um e-mail mascarados antes do modelo](docs/demo/08-office-mascaramento.png) |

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

Os ensaios foram automatizados. O tempo de instalação por uma pessoa independente ainda não foi medido.

### Reprodutibilidade dos evals após a evolução

Depois da demonstração integrada, repetimos a instalação do Gateway em uma cópia dos arquivos locais sem `.env` e sem dependências instaladas. O `npm ci --offline` utilizou o cache do npm. A geração do Prisma Client, a verificação de tipos e os evals passaram. O conteúdo do relatório foi idêntico ao da [quinta execução](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/evals/results/2026-12-16-evals-5.md). Essa conferência adicional cobriu o Gateway. O ensaio integrado usou o build local da web e um banco novo. Não houve publicação em produção.
