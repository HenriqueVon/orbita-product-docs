# ADR-0004 — Simuladores determinísticos com avaliação de qualidade das respostas

- **Estado:** aprovado pelo candidato. **Item 6 (evals v3) implementado em 16/12/2026; itens 2 a 5 (simuladores) pendentes**, planejados como a primeira evolução depois da entrega
- **Data:** 16/12/2026
- **Contexto:** o enunciado permite modelos simulados e pede "um conjunto pequeno de casos que avalie a qualidade das respostas (evals)". A revisão independente de 16/12/2026 apontou que os dois adapters simulados devolvem uma frase genérica, com o modelo, o tipo de tarefa e a quantidade de caracteres. Por isso os quatro casos de qualidade de Office e Dev ficam sem nota, e o requisito Q-02 está atendido em parte ([MATRIZ](../MATRIZ-REQUISITOS.md)).

## Problema

A estrutura de avaliação existe e é testada: datasets versionados, rubrica de 0 a 2, falhas críticas, runner, relatório e `npm run evals`. O que falta é uma resposta que dependa da entrada. Uma frase fixa não tem qualidade a pontuar, então a avaliação de qualidade cobre hoje só a privacidade (o que chega ao modelo).

## Alternativas consideradas

- **A. Manter os simuladores atuais e documentar a limitação.** Não custa nada nem arrisca a entrega, e é o estado atual. Mas o Q-02 continua parcial, e a demonstração mostra o fluxo sem mostrar um resultado útil.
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

## Independência entre a implementação e a avaliação

- O código dos simuladores não importa datasets, fixtures nem gabaritos, e não conhece os ids dos casos.
- Nenhuma condição compara a entrada com um exemplo conhecido, por texto, hash ou tamanho.
- Os avaliadores verificam propriedades declaradas no dataset (fatos presentes, valores preservados, ausência de valores novos, defeito e correção esperados, ausência de falso positivo, limitação declarada) e não reutilizam a lógica que produz a resposta.
- Os rótulos não mudam depois de ver os resultados.

## Benefícios

- O Q-02 pode passar a "atendido no escopo dos simuladores", com casos de Office e Dev de fato pontuados.
- A demonstração mostra um resultado útil, que muda com a entrada.
- Os evals ficam reproduzíveis, sem custo e sem rede.
- O mesmo harness serve para avaliar um provider real no futuro.

## Custos e limitações

- **Esforço estimado de 5 a 7 horas,** com testes, exemplos novos, capturas e documentação. Não coube no prazo da entrega, e não valia arriscar uma versão estável no último dia.
- **Os simuladores não reproduzem as capacidades gerais de um LLM.** Um resumo extrativo não reescreve nem interpreta, e três padrões não são um analisador estático.
- **A avaliação é por regras, e não semântica completa.** Critérios que pedem julgamento humano ficam marcados como tal e sem nota inventada.
- **O mesmo autor escreve o simulador e o avaliador.** A ordem dos commits (dataset antes do código) e o registro no [USO-DE-IA](../USO-DE-IA.md) mitigam isso, mas não eliminam.

## Consequências

- **Atualização de 16/12/2026:** o item 6 foi feito antes dos simuladores. O dataset v3 e as regras pontuam a resposta real do adapter atual, com nota baixa (Office 0 de 24, Dev 2 de 20), e os testes provam que as regras reprovam a frase fixa. Com isso, o candidato considerou o Q-02 **atendido, com nota baixa**: os evals existem e medem; o que falta é o simulador ([EVALS](../EVALS.md)). Os critérios ficam como estão quando os simuladores forem feitos.
- A implementação entra pelos mesmos três repositórios, na ordem: especificação, simuladores, avaliadores e testes, tela e exemplos, documentação e capturas.
- Os exemplos curtos e longos das telas ganham conteúdo natural, dentro das faixas de tamanho que preservam o roteiro: Office curto até 999 caracteres, Office longo de 2.001 a 3.000, Dev curto até 1.000 e Dev longo de 1.001 a 2.000.

## Critérios para evoluir além desta decisão

- **Provider real:** quando houver um caso de uso validado no piloto, uma chave autorizada e a política de custo incerto. O harness de evals é reaproveitado, com o provider, o modelo, a data, os parâmetros e o custo observado registrados.
- **Mais padrões ou linguagens no Dev:** quando os defeitos encontrados no piloto mostrarem quais valem a pena.
- **Avaliação humana:** quando houver respostas reais para pontuar, com a rubrica atual e mais de um avaliador.
