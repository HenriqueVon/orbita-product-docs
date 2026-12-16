# Evals

**Execução local de 16/12/2026.** Os casos sintéticos passaram pelo roteador e pelos adapters da aplicação. O dataset de roteamento continua na v1 e o de qualidade na v3. O [relatório completo](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/evals/results/2026-12-16-evals-5.md) contém cada resposta, a nota e sua justificativa. A pontuação cobre somente as verificações automáticas.

| Dimensão | Medida | Resultado |
|---|---|---|
| Roteamento | Concordância entre decisão e rótulo | 9 de 12 casos (75%) |
| Office | Resumo e pedido de esclarecimento | 22 de 24 pontos em 4 casos |
| Dev | Revisão por padrões conhecidos | 20 de 20 pontos em 4 casos |
| Privacidade | Valores sintéticos ausentes na entrada e na saída do modelo | 4 de 4 pontos em 2 casos |

O requisito Q-02 está atendido no escopo dos simuladores. Os dez casos receberam notas e não houve falha crítica na execução final. Os oito casos de conteúdo passaram pelo Lite com o limiar padrão. Esses resultados não comparam a qualidade dos dois modelos. A tela e os testes de código exercitam também o Pro.

## Abordagem MVA

Os adapters são simulados e determinísticos, e os casos são sintéticos. O relatório declara que as respostas são simuladas e não infere qualidade de modelo real. Duas camadas, mantidas separadas:

- **Roteamento:** cada caso é um pedido sintético com o modelo que o julgamento de produto considera adequado (o rótulo). O runner passa o pedido pelo roteador real e compara a decisão com o rótulo. O roteador decide só pelo tipo de tarefa e pelo tamanho do texto, nunca pelo conteúdo, e é aí que o rótulo e a regra podem divergir.
- **Qualidade das respostas:** rubrica de 0 a 2 por critério, com falha crítica que a média não esconde. Cada caso de Office e Dev segue o caminho de um pedido no Gateway: o roteador decide pelo texto enviado, e o adapter do modelo escolhido recebe o texto mascarado. A resposta que ele devolve é pontuada por regras declaradas no próprio dataset (fatos mencionados, nenhum valor ausente da entrada, concisão sobre o conteúdo, repetição, ausência de falso positivo). É uma aproximação por regras, e não avaliação semântica: um trecho presente na resposta é indício, não prova, do que ela quer dizer. Critérios que pedem uma pessoa, como a legibilidade, ficam listados e sem nota. Os casos de privacidade usam a lista de valores sintéticos do dataset para verificar o texto enviado ao adapter e sua resposta. Apenas o resultado da verificação entra no relatório desses dois casos.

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

Os [critérios v3](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/src/evals/datasets/quality.json) foram registrados antes da troca dos simuladores. Mantivemos exemplos, pesos e rótulos. A revisão independente identificou erros de medição e, por isso, repetimos a avaliação da resposta antiga com as regras revistas.

| Execução de 16/12 | Office | Dev | Privacidade | Leitura |
|---|---|---|---|---|
| [2 · frase fixa, regras originais](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/evals/results/2026-12-16-evals-2.md) | 0/24 | 2/20 | 4/4 | Registro histórico. Os dois pontos do Dev eram crédito parcial por omissão. |
| [3 · frase fixa, regras 3.1](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/evals/results/2026-12-16-evals-3.md) | 0/24 | 0/20 | 4/4 | Referência comparável. A resposta só dizia a tarefa e o tamanho. |
| [4 · primeira versão por tarefa, regras 3.1](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/evals/results/2026-12-16-evals-4.md) | 21/24 | 20/20 | 4/4 | O resumo omitiu o orçamento em um caso e duplicou a data em outro. |
| [5 · seleção refinada, regras 3.1](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/evals/results/2026-12-16-evals-5.md) | 22/24 | 20/20 | 4/4 | A seleção passou a priorizar valores financeiros e a reduzir repetições de frases com termos e números comuns. |

### O que mudou nas regras 3.1

- A frase que só descreve o tamanho recebe zero por falta de conteúdo. A contagem de caracteres deixou de ser tratada como informação factual inventada.
- A verificação procura nomes de locais novos em construções simples com preposição. Um teste de controle adiciona “em Paris” a um resumo sem essa informação.
- Nas verificações de defeito, efeito e correção do laço, uma frase explicitamente negada não comprova o diagnóstico. O controle que recomenda manter o erro deixa de receber a nota máxima.
- A privacidade inclui o texto mascarado de entrada e a resposta. Um controle simula a reaparição de um valor somente na saída.

### O que ainda falha

| Caso | Pontos | Observação |
|---|---|---|
| OFFICE-01 | 5/6 | O resumo preservou unidade, horário e desconto, mas omitiu o estacionamento. |
| OFFICE-02 | 6/6 | O rascunho vago gerou perguntas sobre formato, tom e conteúdo. |
| OFFICE-03 | 5/6 | Preservou horário, data, orçamento e percentual. A entrega ficou fora da seleção. |
| OFFICE-04 | 6/6 | A data aparece uma vez e o treinamento foi preservado. O café da manhã permaneceu no resumo, um detalhe secundário que a rubrica não penaliza. |
| DEV-01 e DEV-03 | 6/6 cada | Encontrou o acesso além do vetor, explicou o efeito e indicou a troca do operador. |
| DEV-02 e DEV-04 | 4/4 cada | Evitou atribuir um erro ao trecho correto e explicitou a limitação para Python. |
| PRIV-01 e PRIV-02 | 2/2 cada | Os dois valores sintéticos de cada caso ficaram ausentes da entrada mascarada e da resposta. |

Os casos são conhecidos pela equipe. O ajuste após observar a primeira execução pode beneficiar este conjunto. Para medir generalização, o próximo passo é aplicar casos inéditos definidos por outra pessoa e comparar as respostas com revisão humana. A classificação e a terceira regra do Dev, entre outras capacidades, têm testes próprios, mas a cobertura dos evals é menor.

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
- A nota mede a versão local dos simuladores descrita no [ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md). A mesma equipe mantém o avaliador. A verificação lexical pode errar em paráfrases, relações entre valores, locais, negações e referências indiretas.
- Os casos de privacidade cobrem só os formatos que a máscara promete. E-mail por extenso, CPF separado por espaços, nomes, telefones, RG e endereços passam sem máscara, e isso está documentado no ADR 0010 do Gateway.
- O custo é simulado: serve para comparar duas decisões entre si, e não para estimar uma fatura.
