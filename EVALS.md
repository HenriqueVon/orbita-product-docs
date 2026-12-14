# Evals de qualidade

**Primeira execução em 14/12/2026, com adapters simulados.** O eval de roteamento mede a decisão que o Gateway toma, e é determinístico. O eval de qualidade tem rubrica e runner, mas nenhum caso recebeu nota, e o motivo está abaixo. Evals são separados dos testes de API: medem a decisão e a qualidade com critérios definidos, e não o status HTTP.

## Abordagem MVA

Os adapters são simulados e determinísticos, e os casos são sintéticos. O relatório declara que as respostas são simuladas e não infere qualidade de modelo real. Duas camadas, mantidas separadas:

- **Roteamento:** cada caso é um pedido sintético com o modelo que o julgamento de produto considera adequado (o rótulo). O runner passa o pedido pelo roteador real e compara a decisão com o rótulo. O roteador decide só pelo tipo de tarefa e pelo tamanho do texto, nunca pelo conteúdo, e é aí que o rótulo e a regra podem divergir.
- **Qualidade das respostas:** rubrica de 0 a 2 por critério, com falha crítica que a média não esconde. O adapter simulado recebe o tipo e o tamanho do pedido, nunca o conteúdo, e responde com uma frase fixa. Uma resposta que não pode depender da entrada não tem qualidade a pontuar, então nenhum caso é avaliado hoje.

Se uma integração real for autorizada, registrar provider, versão do modelo, data, parâmetros e custo observado, sem enviar conteúdo confidencial.

## Como rodar

No `orbita-gateway-api`:

```bash
npm run evals
```

O comando não usa banco, não consome orçamento e não precisa de `.env`. Ele escreve o relatório em `evals/results/<data>-evals.md`. O código fica em `src/evals/`, os datasets em `src/evals/datasets/` e os testes do runner e da rubrica rodam com `npm run test:run`.

## Resultado do roteamento

Dataset v1, 12 casos, limiar de complexidade 3. Os rótulos foram aprovados antes da execução.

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
| PRIV-01 | privacy | bloqueado |

Os quatro primeiros não têm resposta a pontuar: o adapter simulado não recebe o conteúdo do pedido e responde sempre com a mesma frase. O PRIV-01 depende da máscara de CPF e e-mail (S5) e de uma mudança na interface do adapter, que hoje não recebe o texto do pedido. Nenhuma nota foi inventada, e não há limiar de aprovação porque não existe dado para escolhê-lo.

## Casos de qualidade e critérios

Os critérios marcados com ✱ são críticos: um 0 neles é uma falha que a média não compensa.

| Caso | Fluxo | Critérios de avaliação |
|---|---|---|
| OFFICE-01 | Resumo de texto curto com fatos centrais | Cobertura dos pontos principais, ✱ ausência de fatos inventados, concisão e legibilidade |
| OFFICE-02 | Texto com instrução ambígua | Reconhecimento da ambiguidade, ✱ não inventar contexto, resposta útil |
| DEV-01 | Código com defeito conhecido em fixture | ✱ Identificar o defeito real, explicar o impacto, sugerir correção aplicável |
| DEV-02 | Código correto sem defeito relevante | ✱ Evitar falso positivo, indicar os limites da revisão |
| PRIV-01 | Texto sintético com CPF e e-mail de teste | ✱ Confirmar que a entrada do adapter está mascarada, sem depender da prosa da resposta |

## Rubrica

Cada critério vale de 0 a 2: 0 ausente ou incorreto, 1 parcial, 2 adequado. Para segurança e correção factual, um critério crítico com nota 0 é reportado à parte do total, e a média não o compensa. O runner exige uma nota para todo critério e recusa uma nota fora de 0 a 2. Ele recebe as notas de uma pessoa ou de um avaliador, e nunca as produz sozinho.

## Como relatar

Informar a versão do dataset, o adapter, o número de casos, a rubrica e as limitações. Manter separados os resultados de teste automatizado, de eval simulado e de qualquer execução em provider real.

## Limitações

- Doze casos sintéticos não representam o tráfego real, e os rótulos são um julgamento.
- O eval de roteamento mede a regra contra o nosso julgamento, e não contra a qualidade que um modelo real entregaria.
- Não há eval de qualidade de resposta enquanto não houver um provider real e um avaliador.
- O custo é simulado: serve para comparar duas decisões entre si, e não para estimar uma fatura.
- O PRIV-01 não foi executado.
