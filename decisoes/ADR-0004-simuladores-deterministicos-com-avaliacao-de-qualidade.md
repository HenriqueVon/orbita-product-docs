# ADR-0004 — Simuladores determinísticos com avaliação de qualidade das respostas

- **Estado** — implementado e verificado localmente em 16/12/2026.
- **Data:** 16/12/2026
- **Contexto:** o enunciado permite modelos simulados e pede "um conjunto pequeno de casos que avalie a qualidade das respostas (evals)". A revisão independente de 16/12/2026 apontou que os dois adapters simulados devolvem uma frase genérica, com o modelo, o tipo de tarefa e a quantidade de caracteres. Naquele momento, quatro casos de Office e Dev ainda não recebiam nota e Q-02 estava parcialmente atendido ([MATRIZ](../MATRIZ-REQUISITOS.md)).

## Problema na decisão inicial

Antes do dataset v3, a estrutura já tinha conjuntos versionados, rubrica de 0 a 2, falhas críticas, executor, relatório e `npm run evals`. Naquela fase só os casos de privacidade recebiam nota. A versão v3 permitiu medir a frase inicial e comparar suas respostas com as da implementação atual.

## Alternativas consideradas

- **A. Manter os simuladores atuais e documentar a limitação.** Não custa nada nem arrisca a entrega, e era o estado inicial. Mas o Q-02 continua parcial, e a demonstração mostra o fluxo sem mostrar um resultado útil.
- **B. Simuladores determinísticos que dependem do conteúdo.** Regras simples produzem um resultado observável: um resumo extrativo no Office e uma revisão por padrões conhecidos no Dev. Os evals passam a pontuar a resposta real do adapter. Tudo continua reproduzível e sem serviço externo.
- **C. Integrar um provider real de IA.** Seria a avaliação mais próxima do uso real. Em troca, traz custo, chave, envio de conteúdo a terceiros, respostas não determinísticas e dependência de rede na demonstração. Também exige a política de custo incerto, que está fora do MVA ([SDD](../SDD.md)).

## Decisão

**Alternativa B**, no escopo reduzido abaixo, sem alterar o roteamento, os preços, o orçamento, o isolamento, a máscara nem a autenticação.

1. **A abstração `ModelAdapter` não muda.** Os simuladores continuam atrás dela, recebem só o texto já mascarado e podem ser trocados por um provider real sem mudar o caso de uso.
2. **Office, resumo extrativo:**
   - segmentar o texto em frases e pontuar cada uma pela frequência dos termos, pela posição e pela presença de datas, valores e quantidades;
   - descartar repetições e manter a ordem original;
   - limitar o tamanho da resposta;
   - num texto curto demais para condensar, dizer isso em vez de devolver o texto inteiro.
3. **Office, redigir e classificar,** em versão simples e honesta:
   - o `draft` estrutura uma mensagem só com o que está na entrada e lista os campos que faltam;
   - o `classify` usa poucas categorias, com regras documentadas e uma categoria "inconclusivo", e explica o motivo.
4. **Dev, revisão por padrões conhecidos de JavaScript e TypeScript,** analisando o código como texto, sem executá-lo e sem `eval`:
   - o `<=` no limite de um laço sobre o tamanho de um array;
   - o acesso a `arr[arr.length]`;
   - a divisão pelo tamanho de uma coleção que pode estar vazia.

   Cada achado traz a linha, o impacto e a correção. Se nenhum padrão for encontrado, a resposta diz isso e lembra o limite da análise. Uma linguagem não suportada é declarada como tal.
5. **Lite e Pro diferem só no detalhamento:** o Pro inclui mais frases no resumo e explica mais o impacto e a correção. Os dois encontram os mesmos defeitos e preservam a privacidade, e nenhum erra de propósito.
6. **Evals v3,** com o dataset e os critérios escritos e versionados **antes** do código dos simuladores:
   - os casos OFFICE-01 a OFFICE-04 (fatos centrais, instrução ambígua, números e datas, repetições);
   - os casos DEV-01 a DEV-04 (defeito de limite, código correto, o mesmo defeito com outros nomes e formatação, trecho fora do escopo);
   - os casos PRIV-01 e PRIV-02;
   - controles negativos que provam que o avaliador reprova uma resposta errada, e um teste provando que a frase genérica antiga seria reprovada.

### Complemento de aceitação para a implementação

Manter congelados os dados, os rótulos e os pesos da v3. Identificar a revisão das regras separadamente no relatório. Três controles da revisão independente devem distinguir metadados de fatos, negar crédito a diagnósticos explicitamente negados e sinalizar um local novo no resumo. A verificação de privacidade examina a entrada entregue ao adapter e a resposta, sem reproduzir valores do teste no relatório. Comparar o simulador anterior e o novo sob a mesma versão das regras.

A revisão Dev usa a árvore sintática do TypeScript, sem resolver imports, abrir arquivos ou executar o trecho. O controle negativo deve incluir comentários, strings e código com limites corretos. Validar ambos os modelos com entradas inéditas de mesmo comprimento. Nenhum novo custo, rota, ambiente ou serviço externo.

## Independência entre a implementação e a avaliação

- O código dos simuladores não importa datasets, fixtures nem gabaritos, e não conhece os ids dos casos.
- Nenhuma condição compara a entrada com um exemplo conhecido, por texto, hash ou tamanho.
- Os avaliadores verificam propriedades declaradas no dataset (fatos presentes, valores preservados, ausência de valores novos, defeito e correção esperados, ausência de falso positivo, limitação declarada) e não reutilizam a lógica que produz a resposta.
- Os rótulos não mudam depois de ver os resultados.

## Benefícios

- O Q-02 tem respostas de Office e Dev avaliadas no escopo dos simuladores.
- A demonstração mostra um resultado útil, que muda com a entrada.
- Os evals ficam reproduzíveis, sem custo e sem rede.
- O mesmo harness serve para avaliar um provider real no futuro.

## Custos e limitações

- A implementação usa o parser do TypeScript instalado no projeto, agora como dependência de execução. Isso aumenta o pacote do Gateway e adiciona custo ao primeiro uso do Dev.
- **Os simuladores não reproduzem as capacidades gerais de um LLM.** Um resumo extrativo não reescreve nem interpreta, e três padrões não são um analisador estático.
- **A avaliação é por regras, e não semântica completa.** Critérios que pedem julgamento humano ficam marcados como tal e sem nota inventada.
- A mesma equipe mantém os simuladores e os avaliadores. Os controles negativos e a publicação dos critérios permitem revisar o método, mas o risco de viés permanece.

## Consequências

- A primeira execução com o dataset v3 registrou Office 0/24 e Dev 2/20. A revisão mostrou que o avaliador confundia a contagem de caracteres com fatos do texto e aceitava um diagnóstico negado.
- O candidato autorizou o Codex a concluir a implementação iniciada pelo Claude Code. A revisão 3.1 das regras foi aplicada ao simulador anterior e ao novo com o dataset v3 preservado. A comparação, as respostas e as limitações estão em [EVALS](../EVALS.md).
- A decisão e os exemplos do dataset antecederam a implementação dos novos simuladores. A comparação usa os mesmos dados, pesos e rótulos.
- Os exemplos curtos e longos das telas ganham conteúdo natural, dentro das faixas de tamanho que preservam os custos dos [cenários verificados](../EVIDENCIAS.md#como-reproduzir-os-cenários). No Office, o exemplo curto tem até 999 caracteres e o longo, de 2.001 a 3.000. No Dev, o curto tem até 1.000 e o longo, de 1.001 a 2.000.

## Critérios para evoluir além desta decisão

- **Provider real:** quando houver um caso de uso validado no piloto, uma chave autorizada e a política de custo incerto. O harness de evals é reaproveitado, com o provider, o modelo, a data, os parâmetros e o custo observado registrados.
- **Mais padrões ou linguagens no Dev:** quando os defeitos encontrados no piloto mostrarem quais valem a pena.
- **Avaliação humana:** quando houver respostas reais para pontuar, com a rubrica atual e mais de um avaliador.
