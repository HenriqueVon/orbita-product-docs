# Registro de uso de IA

Registro geral, por fase e decisão, não por interação. Contém apenas o que de fato ocorreu; a evidência está nos commits e nos pull requests dos três repositórios. Atualizado nos marcos do trabalho.

## Ferramentas e papel de cada uma

| Ferramenta | Papel |
|---|---|
| ChatGPT/Codex (modelo não registrado na conversa exportada) | Interpretação do desafio e planejamento: escopo, arquitetura, fluxos e riscos. Não produziu código nem testes. |
| Claude Code (Opus 5.5 e Sonnet 5.5) | Alterações nos repositórios sob supervisão do candidato: hooks de Git, tradução da documentação, revisão do desafio contra as especificações e atualização das decisões. Implementação do Gateway (fatias S0 a S5), das telas de Office, Dev e Auditoria no web (S6), dos evals (S8) e da documentação de arquitetura. |

## Onde a IA ajudou

| Fase | Contribuição | Decisão humana |
|---|---|---|
| Planejamento (13/12/2026) | Propostas de escopo, arquitetura, fluxos e riscos (ChatGPT/Codex) | O candidato definiu três repositórios, o idioma e o escopo inicial de autenticação |
| Organização dos repositórios | Hooks versionados que bloqueiam commit e push diretos em `main` e `develop`; documentação traduzida para português; regras de operação do Claude Code | O candidato escolheu a abordagem, autorizou cada branch e fez os merges |
| Revisão do desafio contra as especificações | Cruzamento dos requisitos com os documentos, apontando lacunas e contradições | O candidato decidiu o que tratar e quais soluções adotar |
| Autenticação no Gateway | Atualização do SDD, da arquitetura e do ADR-0002 | O candidato decidiu levar a autenticação para dentro do Gateway e usar um `role` simples |
| Plano de implementação e roteamento | Atualização do plano, do SDD e da arquitetura, com fatias e gates e um ADR novo (ADR-0003) | O candidato decidiu o roteamento por pedido, o Dev com tela web e CLI, a estrutura por gates e um PR por gate |
| Identidade no Gateway (S1) | Implementação do módulo de identidade e dos testes, a partir de código de autenticação de projeto anterior do candidato | O candidato decidiu o módulo único com o middleware exportado, as chaves estrangeiras compostas, o formato do `/auth/me` e o seed por variável de ambiente |
| Telas de Office, Dev e Auditoria (S6) | Implementação das telas, do endpoint de saldos dos orçamentos e dos testes de componente e de contrato | O candidato decidiu a base de `review-code` em 2, as três telas, o saldo por um endpoint próprio e o português como idioma padrão |
| Evals (S8) | Implementação do runner de roteamento, da rubrica de qualidade, do relatório e dos testes, e proposta dos 12 casos de roteamento com seus rótulos | O candidato aprovou os rótulos antes da execução e decidiu o desenho: duas camadas, runner no Gateway sem banco, e a qualidade das respostas registrada como não avaliável, em vez de pontuada com respostas escritas por nós |
| Orçamento e auditoria no Gateway (S3 e S4, marco G1) | Implementação da reserva do orçamento, da trilha de auditoria, dos testes de concorrência contra PostgreSQL e do teste do gate G1, e a proposta das opções de reserva | O candidato levantou o risco de corrida e propôs transação com `SELECT ... FOR UPDATE`; depois de comparadas as opções, decidiu a reserva por UPDATE condicional, com testes de stress de concorrência. Decidiu a auditoria em duas etapas na mesma transação da reserva, a tabela só de inserção garantida no banco e a leitura só pelo `TENANT_ADMIN` |
| Máscara de CPF e e-mail (S5) | Proposta de onde mascarar, quais formatos, a substituição e como mostrar a máscara; implementação do mascarador, mudança do adapter para receber o texto já mascarado e transformação do PRIV-01, mais um PRIV-02, em verificação automática a partir de valores listados no dataset, e não da própria regra. Medição do tempo no pior texto de 20.000 caracteres e troca dos CPFs de teste por dígitos repetidos antes do commit | O candidato aprovou as cinco decisões: máscara no caso de uso antes do adapter, roteamento e custo sobre o texto original, CPF sem conferir o dígito verificador, marcadores `[CPF]` e `[EMAIL]` e a contagem visível na tela |
| Fechamento da arquitetura | Diagrama da visão completa, com as três frentes e o que compartilham, e tabela de evolução de 1 para 20 clientes, com reforço, sinal e custo de esperar, com os fatos de cada linha conferidos no código; atualização da matriz com as evidências executadas | O candidato decidiu fechar a arquitetura antes da CLI do Dev |
| Corte de escopo (CLI do Dev, S7) | Levantamento de que uma CLI seria um segundo chamador do Gateway, incompatível com a API key única guardada só no BFF, e de que o Dev já funciona pela tela; registro da decisão no ADR-0003, no plano, no SDD, nos fluxos e na arquitetura | O candidato decidiu cortar a CLI e manter só a tela web no Dev |

## O que precisou ser corrigido

1. **Autenticação "inexistente".** A revisão do Claude Code concluiu que o Gateway não tinha autenticação e que seria preciso construí-la do zero, o que o plano de quatro dias não previa. O candidato corrigiu a premissa: já havia uma implementação em projeto anterior dele, reaproveitável. O plano e a arquitetura foram atualizados.
2. **Tenant como `Client`.** A especificação inicial, nascida do planejamento com o ChatGPT, tratava cada `Client` do modelo de autenticação como um tenant. Ao conferir o código existente, viu-se que `Client` era um aplicativo, não uma empresa cliente. O tenant passou a ser um modelo próprio ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)).
3. **Dev sempre no modelo avançado.** Os valores de complexidade que a IA propôs na S2 davam a `review-code` a base 3, igual ao limiar, então toda revisão de código iria ao modelo avançado e o Dev nunca mostraria a regra de custo contra complexidade. O problema só apareceu ao desenhar as telas da S6; o candidato aprovou baixar a base para 2, e o roteador passou a ter testes dos dois lados do limite.
4. **Idioma padrão que não valia.** A IA declarou o `pt-BR` como idioma padrão da interface, mas a detecção dava prioridade ao idioma do navegador, e um navegador em inglês abria o app em inglês. Isso só apareceu na prova no navegador, e o candidato pediu a interface toda em português. O app passou a abrir sempre em português, com o inglês no seletor, e o Gateway passou a escrever o motivo do roteamento e a resposta simulada em português.
5. **Custo total que escondia os erros.** A primeira versão do relatório do eval de roteamento mostrava só o custo total, R$ 1,36 com as decisões do roteador e R$ 1,36 com os rótulos, como se as decisões fossem iguais. Um caso superroteado e dois subroteados se compensavam. A IA separou no relatório as duas parcelas e acrescentou o aviso de que o custo não mede o risco de qualidade.
6. **Idioma padrão que quebrou o e2e.** Ao fazer a interface abrir sempre em português, a IA conferiu os testes unitários e de contrato, que continuaram verdes, e não rodou o `test:e2e`: as 21 specs procuravam textos em inglês e dependiam de o navegador abrir em inglês. A falha só apareceu ao rodar a suíte. Havia uma segunda causa: o `.dev.vars` local apontava o servidor de teste para o Gateway real, e o e2e passou a fixar a API falsa. A suíte passou a ter 24 testes, todos verdes, com uma spec que prova o idioma padrão.
7. **Diagrama que prometia métricas.** O diagrama da arquitetura, escrito no planejamento inicial, tinha uma caixa "Logs e métricas". Ao conferir o código para a tabela de evolução, a IA viu que o Gateway só escreve logs JSON e a trilha de auditoria, sem métricas, painéis nem alarmes. A caixa foi corrigida, e as métricas por tenant entraram como o primeiro reforço da evolução.

O roteamento e o protótipo do Dev foram decididos no ADR-0003. A arquitetura completa foi tratada no fechamento da arquitetura; as contradições restantes entre documentos entram aqui quando corrigidas.

## Responsabilidade humana e limites

- Decisões de escopo, arquitetura e políticas foram tomadas pelo candidato e registradas em ADRs.
- Commit, push e merge são feitos pelo candidato.
- Reaproveitamento de código, não é uso de IA: a autenticação do Gateway reaproveita padrões e partes de código de um projeto anterior do próprio candidato, adaptados ao modelo de tenant, equipe e `role` desta solução.
- Nenhum resultado de teste ou eval é declarado sem evidência executada. Respostas de modelos simuladas são identificadas como tais.
