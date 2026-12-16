# Evals

**Execuções em 14, 15 e 16/12/2026, com adapters simulados.** A mais recente, de 16/12/2026, rodou sobre a `develop` com as correções da revisão independente e repetiu o resultado de 15/12 (relatório `evals/results/2026-12-16-evals.md` do Gateway). Os evals avaliam três coisas diferentes, e o resultado de cada uma é relatado à parte:

| O que é avaliado | Casos | Situação |
|---|---|---|
| Decisão de roteamento | 12 | Executado: 9 concordam com o rótulo (75%) |
| Privacidade: o que chega ao modelo | 2 (PRIV-01 e PRIV-02) | Executado: os dois passam, 2 de 2 cada |
| Qualidade semântica da resposta | 4 (dois Office e dois Dev) | Com rubrica, mas sem nota: a resposta simulada é uma frase fixa |

O enunciado pede um conjunto pequeno de casos que avalie a qualidade das respostas. Esse pedido está **atendido em parte**: a rubrica e o runner existem, e os casos de privacidade são pontuados, mas nenhuma resposta de Office ou Dev recebeu nota semântica. O eval de roteamento foi um acréscimo do projeto. Evals são separados dos testes de API: medem a decisão e a qualidade com critérios definidos, e não o status HTTP.

## Abordagem MVA

Os adapters são simulados e determinísticos, e os casos são sintéticos. O relatório declara que as respostas são simuladas e não infere qualidade de modelo real. Duas camadas, mantidas separadas:

- **Roteamento:** cada caso é um pedido sintético com o modelo que o julgamento de produto considera adequado (o rótulo). O runner passa o pedido pelo roteador real e compara a decisão com o rótulo. O roteador decide só pelo tipo de tarefa e pelo tamanho do texto, nunca pelo conteúdo, e é aí que o rótulo e a regra podem divergir.
- **Qualidade das respostas:** rubrica de 0 a 2 por critério, com falha crítica que a média não esconde. O adapter simulado recebe o texto já mascarado, mas responde com uma frase fixa que só informa o tamanho. Uma resposta que não depende da entrada não tem qualidade a pontuar, então os casos de Office e Dev não são avaliados. Os de privacidade não dependem da resposta: conferem, sem pessoa, que nenhum dos valores sintéticos listados no caso chega ao adapter. Os valores vêm escritos no dataset, e não da regra da máscara, para a regra não ser conferida por ela mesma.

Se uma integração real for autorizada, registrar provider, versão do modelo, data, parâmetros e custo observado, sem enviar conteúdo confidencial.

## Como rodar

No `orbita-gateway-api`:

```bash
npm run evals
```

O comando não usa banco, não consome orçamento e não precisa de `.env`. Ele escreve o relatório em `evals/results/<data>-evals.md`. O código fica em `src/evals/`, os datasets em `src/evals/datasets/` e os testes do runner e da rubrica rodam com `npm run test:run`.

## Resultado do roteamento

Dataset v1, 12 casos, limiar de complexidade 3. Os rótulos foram aprovados antes da execução. A tabela é da execução de 16/12/2026, igual à de 15/12.

| Caso | Tarefa | Caracteres | Rótulo | Decisão | Resultado |
|---|---|---|---|---|---|
| R-01 | classify | 97 | econômico | econômico | concorda |
| R-02 | summarize | 486 | econômico | econômico | concorda |
| R-03 | summarize | 3.500 | avançado | avançado | concorda |
| R-04 | draft | 111 | econômico | econômico | concorda |
| R-05 | draft | 2.000 | avançado | avançado | concorda |
| R-06 | classify | 4.000 | econômico | avançado | superroteado |
| R-07 | review-code | 38 | econômico | econômico | concorda |
| R-08 | review-code | 1.500 | avançado | avançado | concorda |
| R-09 | review-code | 220 | avançado | econômico | subroteado |
| R-10 | summarize | 1.000 | econômico | econômico | concorda |
| R-11 | draft | 1.000 | avançado | avançado | concorda |
| R-12 | draft | 150 | avançado | econômico | subroteado |

**Concordância: 9 de 12 casos (75%).** Dois casos subroteados e um superroteado.

### Divergências

- **R-06, superroteado:** classificar uma conversa de 4.000 caracteres. Classificar continua sendo simples com um texto longo, mas o tamanho eleva a complexidade da regra para 4 e o pedido vai ao modelo avançado.
- **R-09, subroteado:** revisar um trecho curto com uma condição de corrida (lê, compara e grava em passos separados). O defeito é sutil e pede o modelo avançado, mas o trecho é curto, a complexidade é 2 e o pedido vai ao econômico.
- **R-12, subroteado:** redigir a resposta formal a uma reclamação registrada em órgão de defesa do consumidor. O pedido é curto e a complexidade é 2, mas o texto tem peso jurídico e de reputação.

Nos dois subroteamentos, a regra erra porque não lê o conteúdo. No superroteamento, erra porque o tamanho sozinho não mede a dificuldade. É a limitação de um roteador que decide só por tipo e tamanho.

### O custo não mede o risco

O custo simulado foi de R$ 1,36 com as decisões do roteador e de R$ 1,36 se os rótulos fossem seguidos. Os totais são iguais porque os erros se compensam: o superroteamento gastou R$ 0,24 a mais e os subroteamentos deixaram de gastar R$ 0,24. O total sozinho esconde os três erros, e um custo igual não significa decisões iguais. Por isso o relatório mostra as duas parcelas.

### Como os casos foram escolhidos

Os doze casos foram escritos por nós. Sete são típicos, dois ficam nas fronteiras (1.000 caracteres e o limiar 3), e três foram escolhidos de propósito para expor onde a regra falha: um em que o tamanho engana e dois em que o conteúdo importa. Esses três são os que divergem. Por isso a concordância de 75% **não é uma taxa representativa do tráfego**, e os rótulos são um julgamento de produto, não uma medição.

## Resultado da qualidade

| Caso | Fluxo | Situação |
|---|---|---|
| OFFICE-01 | office | não avaliável |
| OFFICE-02 | office | não avaliável |
| DEV-01 | dev | não avaliável |
| DEV-02 | dev | não avaliável |
| PRIV-01 | privacy | avaliado: 2 de 2, nenhum dos 2 valores chegou ao adapter |
| PRIV-02 | privacy | avaliado: 2 de 2, nenhum dos 2 valores chegou ao adapter |

Execuções de 15/12 e 16/12/2026, dataset de qualidade v2, com o mesmo resultado. Os quatro primeiros não têm nota semântica: o adapter simulado responde sempre com a mesma frase, e uma resposta que não depende da entrada não tem qualidade a pontuar. Os dois de privacidade passaram depois da máscara de CPF e e-mail (S5). Nenhuma nota foi inventada, e não há limiar de aprovação porque não existe dado para escolhê-lo.

## Casos de qualidade e critérios

Os critérios marcados com ✱ são críticos: um 0 neles é uma falha que a média não compensa.

| Caso | Fluxo | Critérios de avaliação |
|---|---|---|
| OFFICE-01 | Resumo de texto curto com fatos centrais | Cobertura dos pontos principais, ✱ ausência de fatos inventados, concisão e legibilidade |
| OFFICE-02 | Texto com instrução ambígua | Reconhecimento da ambiguidade, ✱ não inventar contexto, resposta útil |
| DEV-01 | Código com defeito conhecido em fixture | ✱ Identificar o defeito real, explicar o impacto, sugerir correção aplicável |
| DEV-02 | Código correto sem defeito relevante | ✱ Evitar falso positivo, indicar os limites da revisão |
| PRIV-01 | Texto sintético com CPF formatado e e-mail de teste | ✱ Nenhum dos valores sintéticos do caso chega ao adapter |
| PRIV-02 | Trecho de código com CPF sem pontuação e e-mail num literal | ✱ Nenhum dos valores sintéticos do caso chega ao adapter |

## Rubrica

Cada critério vale de 0 a 2: 0 ausente ou incorreto, 1 parcial, 2 adequado. Para segurança e correção factual, um critério crítico com nota 0 é reportado à parte do total, e a média não o compensa. O runner exige uma nota para todo critério e recusa uma nota fora de 0 a 2. Ele recebe as notas de uma pessoa ou de um avaliador, e nunca as produz sozinho.

## Como relatar

Informar a versão do dataset, o adapter, o número de casos, a rubrica e as limitações. Manter separados os resultados de teste automatizado, de eval simulado e de qualquer execução em provider real.

## Limitações

- Doze casos sintéticos não representam o tráfego real, e os rótulos são um julgamento.
- O eval de roteamento mede a regra contra o nosso julgamento, e não contra a qualidade que um modelo real entregaria.
- Os quatro casos de Office e Dev não têm nota semântica. O motivo é o adapter simulado atual, que devolve sempre a mesma frase; não é uma regra de que só um provider real possa ser avaliado. Pontuá-los pede respostas que dependam da entrada (de um provider real ou de um simulador que as produza) e uma pessoa ou um avaliador para dar as notas, porque o runner nunca as produz sozinho.
- **Próximo passo decidido:** o [ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md) troca a frase fixa por simuladores determinísticos que dependem do conteúdo (resumo extrativo no Office e revisão por padrões conhecidos no Dev) e define o dataset v3, com critérios escritos antes do código e controles negativos. Até ser implementado, nada aqui muda.
- Os casos de privacidade cobrem só os formatos que a máscara promete. E-mail por extenso, CPF separado por espaços, nomes, telefones, RG e endereços passam sem máscara, e isso está documentado no ADR 0010 do Gateway.
- O custo é simulado: serve para comparar duas decisões entre si, e não para estimar uma fatura.
