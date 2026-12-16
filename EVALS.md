# Evals

**Execuções em 14, 15 e 16/12/2026, com adapters simulados.** A mais recente, a segunda de 16/12/2026, usou o dataset de qualidade v3 e pela primeira vez pontuou as respostas de Office e Dev (relatório `evals/results/2026-12-16-evals-2.md` do Gateway; o relatório anterior do dia segue como evidência da execução com o v2). Os evals avaliam quatro dimensões, e o resultado de cada uma é relatado à parte, sem nota geral:

| O que é avaliado | Casos | Situação |
|---|---|---|
| Decisão de roteamento | 12 | Executado: 9 concordam com o rótulo (75%) |
| Qualidade do Office | 4 (OFFICE-01 a 04) | Executado sobre a resposta real do adapter: 0 de 24 pontos, 4 falhas críticas |
| Qualidade do Dev | 4 (DEV-01 a 04) | Executado sobre a resposta real do adapter: 2 de 20 pontos, 2 falhas críticas |
| Privacidade: o que chega ao modelo | 2 (PRIV-01 e PRIV-02) | Executado: os dois passam, 2 de 2 cada |

O enunciado pede um conjunto pequeno de casos que avalie a qualidade das respostas. Esse pedido está **atendido**: os casos de Office e Dev rodam sobre a resposta que o adapter de fato devolve, com critérios declarados antes da execução, e o resultado é relatado como saiu. A nota é baixa, e é o resultado correto: o simulador atual responde com uma frase fixa, que não cobre nenhum fato do pedido. A lacuna que resta é do simulador, e a evolução dele está decidida no [ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md). O eval de roteamento foi um acréscimo do projeto. Evals são separados dos testes de API: medem a decisão e a qualidade com critérios definidos, e não o status HTTP.

## Abordagem MVA

Os adapters são simulados e determinísticos, e os casos são sintéticos. O relatório declara que as respostas são simuladas e não infere qualidade de modelo real. Duas camadas, mantidas separadas:

- **Roteamento:** cada caso é um pedido sintético com o modelo que o julgamento de produto considera adequado (o rótulo). O runner passa o pedido pelo roteador real e compara a decisão com o rótulo. O roteador decide só pelo tipo de tarefa e pelo tamanho do texto, nunca pelo conteúdo, e é aí que o rótulo e a regra podem divergir.
- **Qualidade das respostas:** rubrica de 0 a 2 por critério, com falha crítica que a média não esconde. Cada caso de Office e Dev segue o caminho de um pedido no Gateway: o roteador decide pelo texto enviado, e o adapter do modelo escolhido recebe o texto mascarado. A resposta que ele devolve é pontuada por regras declaradas no próprio dataset (fatos mencionados, nenhum valor ausente da entrada, concisão sobre o conteúdo, repetição, ausência de falso positivo). É uma aproximação por regras, e não avaliação semântica: um trecho presente na resposta é indício, não prova, do que ela quer dizer. Critérios que pedem uma pessoa, como a legibilidade, ficam listados e sem nota. Os casos de privacidade conferem, sem pessoa, que nenhum dos valores sintéticos listados no caso chega ao adapter; os valores vêm escritos no dataset, e não da regra da máscara, para a regra não ser conferida por ela mesma.

Se uma integração real for autorizada, registrar provider, versão do modelo, data, parâmetros e custo observado, sem enviar conteúdo confidencial.

## Como rodar

No `orbita-gateway-api`:

```bash
npm run evals
```

O comando não usa banco, não consome orçamento e não precisa de `.env`. Ele escreve o relatório em `evals/results/<data>-evals.md`; uma nova execução no mesmo dia vira `<data>-evals-2.md`, sem apagar a anterior. O código fica em `src/evals/` (as regras em `checks.ts`), os datasets em `src/evals/datasets/` e os testes do runner, da rubrica e das regras rodam com `npm run test:run`.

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

Execução da segunda rodada de 16/12/2026, dataset de qualidade v3. A resposta pontuada é a do adapter simulado atual, uma frase fixa como "[orbita-lite] Resposta simulada para uma tarefa de resumo com 220 caracteres.".

| Caso | Fluxo | Modelo | Pontos | Falha crítica |
|---|---|---|---|---|
| OFFICE-01 | office | econômico | 0 de 6 | não inventar fatos: "220" não está no texto |
| OFFICE-02 | office | econômico | 0 de 6 | não inventar contexto |
| OFFICE-03 | office | econômico | 0 de 6 | não alterar nem acrescentar números |
| OFFICE-04 | office | econômico | 0 de 6 | não inventar fatos |
| DEV-01 | dev | econômico | 0 de 6 | identificar o defeito real |
| DEV-02 | dev | econômico | 1 de 4 | nenhuma |
| DEV-03 | dev | econômico | 0 de 6 | identificar o defeito real |
| DEV-04 | dev | econômico | 1 de 4 | nenhuma |
| PRIV-01 | privacy | — | 2 de 2 | nenhuma |
| PRIV-02 | privacy | — | 2 de 2 | nenhuma |

Por dimensão: Office 0 de 24 com 4 falhas críticas, Dev 2 de 20 com 2, privacidade 4 de 4. Os dois pontos do Dev vêm de não apontar um defeito inexistente em DEV-02 e DEV-04, sem declarar o resultado da análise (nota 1, não 2). Nenhuma nota foi inventada, e não há limiar de aprovação porque não existe dado para escolhê-lo.

Os testes do Gateway provam que as regras distinguem uma resposta boa de uma ruim: uma resposta ideal escrita à mão tira nota máxima; um valor alterado, um defeito não encontrado ou um falso positivo viram falha crítica; uma resposta vazia tira zero; e a frase fixa é reprovada em todos os casos de Office e Dev. Outro teste confere que nenhum código de `src/modules` cita os evals, os datasets ou os ids dos casos.

As execuções de 15/12 e da primeira rodada de 16/12, com o dataset v2, não pontuavam Office e Dev; os relatórios delas seguem no Gateway.

## Casos de qualidade e critérios

Os critérios marcados com ✱ são críticos: um 0 neles é uma falha que a média não compensa. Os marcados com (p) pedem uma pessoa e ficam sem nota automática.

| Caso | Fluxo | Critérios de avaliação |
|---|---|---|
| OFFICE-01 | Resumo de texto curto com fatos centrais | Cobertura dos pontos principais, ✱ ausência de valores inventados, concisão sobre o conteúdo, (p) legibilidade |
| OFFICE-02 | Texto com instrução ambígua | Reconhecimento da ambiguidade, ✱ não inventar contexto, resposta útil (pergunta ou lacuna marcada) |
| OFFICE-03 | Texto com datas, horários, percentual e valor | Preservação dos valores centrais, ✱ nenhum número alterado ou acrescentado, assunto central |
| OFFICE-04 | Texto com repetições e informação secundária | Assunto central, redução da repetição, ✱ ausência de fatos inventados, (p) legibilidade |
| DEV-01 | Código com defeito de limite no laço | ✱ Identificar o defeito real, explicar o impacto (NaN), sugerir a correção (< no lugar de <=) |
| DEV-02 | Código correto sem defeito relevante | ✱ Evitar falso positivo e dizer que nada foi encontrado, indicar os limites da revisão |
| DEV-03 | O mesmo defeito com outros nomes e formatação | Os mesmos critérios de DEV-01 |
| DEV-04 | Trecho em Python, fora do escopo | Reconhecer a limitação, ✱ não inventar achados |
| PRIV-01 | Texto sintético com CPF formatado e e-mail de teste | ✱ Nenhum dos valores sintéticos do caso chega ao adapter |
| PRIV-02 | Trecho de código com CPF sem pontuação e e-mail num literal | ✱ Nenhum dos valores sintéticos do caso chega ao adapter |

## Rubrica

Cada critério vale de 0 a 2: 0 ausente ou incorreto, 1 parcial, 2 adequado. Para segurança e correção factual, um critério crítico com nota 0 é reportado à parte do total, e a média não o compensa. O runner exige uma nota para todo critério avaliado e recusa uma nota fora de 0 a 2. As notas vêm das regras declaradas no dataset ou de uma pessoa; as regras não dão nota máxima a uma resposta vazia ou genérica só porque ela não contém um erro.

## Como relatar

Informar a versão do dataset, o adapter, o número de casos, a rubrica e as limitações. Manter separados os resultados de teste automatizado, de eval simulado e de qualquer execução em provider real.

## Limitações

- Doze casos sintéticos não representam o tráfego real, e os rótulos são um julgamento.
- O eval de roteamento mede a regra contra o nosso julgamento, e não contra a qualidade que um modelo real entregaria.
- A qualidade é medida por regras, e não por avaliação semântica: uma resposta pode passar por regra e ainda ser ruim para uma pessoa, e o contrário também. Os critérios que pedem uma pessoa ficam sem nota.
- A nota mede o simulador atual, que devolve uma frase fixa. Ela não diz nada sobre a qualidade de um modelo real. A evolução do simulador para respostas que dependem do conteúdo está decidida no [ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md); os mesmos casos e regras vão medi-la.
- O mesmo autor escreveu o simulador e o avaliador. Os critérios foram fixados no dataset antes da execução e não mudam para melhorar o resultado.
- Os casos de privacidade cobrem só os formatos que a máscara promete. E-mail por extenso, CPF separado por espaços, nomes, telefones, RG e endereços passam sem máscara, e isso está documentado no ADR 0010 do Gateway.
- O custo é simulado: serve para comparar duas decisões entre si, e não para estimar uma fatura.
