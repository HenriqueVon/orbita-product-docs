# Instalação e testes da Órbita

Escolha a instalação integrada com Docker Compose ou a instalação manual em terminais separados. Os dois modelos são simulados. Não há cadastro em provedor de IA ou serviço pago. A primeira instalação requer acesso ao GitHub, ao registro npm e à imagem do PostgreSQL.

## Pré-requisitos e código

Use Docker com o plugin Compose v2 e um navegador. No Docker Desktop para Windows, use o modo de containers Linux. A instalação manual também usa Node.js 24 e npm. Abra um terminal em uma pasta de trabalho. Com acesso aos repositórios, execute os comandos abaixo. Se já recebeu as pastas, pule os clones.

```bash
git clone https://github.com/HenriqueVon/orbita-gateway-api.git
git clone https://github.com/HenriqueVon/orbita-assistant-web.git
git clone https://github.com/HenriqueVon/orbita-product-docs.git
```

Use a mesma versão de entrega nos três projetos e mantenha as pastas lado a lado.

## Instalação integrada com Docker Compose

Na pasta `orbita-product-docs`, execute:

```bash
docker compose up --build -d --wait
```

O Compose inicia o PostgreSQL, executa as migrações e cria as contas de demonstração. Em seguida, sobe o Gateway e a web com o BFF do Wrangler. A primeira execução baixa as imagens e instala as dependências dentro dos containers.

Abra [http://localhost:8788](http://localhost:8788) e entre como `admin.alfa@example.com` com a senha `orbita-demo-local`. A mesma senha atende às quatro [contas locais](#usuários-e-orçamentos-da-demonstração). Use `localhost` para a sessão no navegador. O banco e a API ficam na rede privada do Compose. Os valores de configuração do Compose servem ao ambiente local com dados sintéticos.

Se a porta 8788 estiver ocupada, defina `ORBITA_WEB_PORT` com uma porta livre antes de iniciar e ajuste a URL no navegador. Use `docker compose ps -a` para ver os serviços e `docker compose logs setup api web` para diagnosticar a inicialização. É esperado que `setup` termine com código 0. Para encerrar, use `docker compose down`. O volume preserva os dados para a próxima execução.

Para repetir os [cenários de evidência](EVIDENCIAS.md#como-reproduzir-os-cenários) com um banco novo, use um nome de projeto inédito. Por exemplo, execute `docker compose -p orbita-evidencias up --build -d --wait` e use o mesmo `-p orbita-evidencias` ao encerrar. Se mantiver as duas instâncias ligadas, use portas diferentes para a web.

## Instalação manual

Cada bloco começa no diretório indicado. No PowerShell, o equivalente de `cp` é `Copy-Item`. Só copie os exemplos de configuração se os arquivos locais ainda não existirem. Não versione credenciais. Gere valores aleatórios distintos para os três campos obrigatórios, por exemplo com `node -e "console.log(require('node:crypto').randomBytes(24).toString('hex'))"` a cada vez.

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

No Compose integrado, use a senha local indicada acima. Na instalação manual, use a senha definida em `SEED_PASSWORD`.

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

## Primeira verificação

Para reproduzir os saldos e as nove linhas de auditoria das capturas, siga diretamente os [cenários de verificação](EVIDENCIAS.md#como-reproduzir-os-cenários) em um banco novo. Os dois pedidos abaixo são uma alternativa rápida e já consomem orçamento.

1. No Compose integrado, confirme que `api` e `web` aparecem como saudáveis em `docker compose ps`. Na instalação manual, confirme que `http://localhost:3000/health` responde. Ajuste a porta se necessário. Com `DOCS_ENABLED=true`, abra `http://localhost:3000/docs` para consultar o Swagger.
2. Entre como `admin.alfa@example.com` com a senha da instalação que você escolheu. Em Office, equipe Atendimento, selecione o resumo e envie o exemplo curto. O resultado Lite deve destacar a abertura do balcão e custar R$ 0,03 simulados.
3. Em Dev, selecione Engenharia e envie o exemplo longo. O Pro aponta a condição de parada do laço e o risco da divisão pelo tamanho de uma coleção vazia. A cobrança simulada é de R$ 0,20.
4. Confira os dois lançamentos em Auditoria.

## Testes e evals

No Gateway, confirme que `TEST_DATABASE_URL` aponta para um banco descartável com nome terminado em `_test`. A suíte de integração limpa suas tabelas. O Compose cria esse banco ao inicializar um volume novo.

```bash
npm run lint
npm run check:ts
npm run test:run
npm run test:integration
npm run evals
```

Os evals usam dados sintéticos, independem do PostgreSQL e não afetam os saldos. O caminho do novo relatório aparece na saída do comando. Consulte [metodologia e resultados](EVALS.md).

Na web, pare os servidores locais da web e das Functions antes do E2E. A suíte usa Chrome, as portas 4010 e 8788 e a API falsa. Para conferir o caminho integrado com a API real, use os passos acima.

```bash
npm run lint
npm run check:ts
npm run test:run
npm run build
npm run test:e2e
```

## Solução de problemas e encerramento

- Se o banco de teste estiver ausente, confira se o volume foi criado antes da configuração dos bancos auxiliares. Os scripts de inicialização só rodam com um volume novo.
- Se o login falhar, confira a senha do seed, o endereço da API e a igualdade das chaves no Gateway e nas Functions. Reinicie o processo que lê o arquivo alterado. Abra a interface pelo endereço `localhost`.
- Se a porta 8788 mudar, atualize também o destino do proxy em `vite.config.ts`. O `API_URL` aponta para o Gateway. Para manter esta instalação simples, prefira liberar as portas 5173 e 8788.
- Para parar os servidores, pressione Ctrl+C em cada terminal. Na pasta do Gateway, use `docker compose down` para parar o banco e manter os dados. Repetir o seed não apaga auditoria nem consumo.
