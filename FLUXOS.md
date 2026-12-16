# Fluxos Office e Dev

**Os dois fluxos estão implementados na tela web** (S6), sobre o mesmo Gateway e a mesma identidade. O usuário escolhe a equipe (entre as suas), o tipo de tarefa e o texto; o resultado mostra o modelo, o motivo da escolha, o custo simulado, o saldo da equipe e quantos CPFs e e-mails foram mascarados. A CLI do Dev ficou fora do escopo: o desenho está mais abaixo, sem implementação.

**Os resultados são simulados.** O Office extrai frases do texto já mascarado. Também monta um rascunho, pede esclarecimentos em pedidos vagos e classifica a intenção por indicadores em português. O Dev aponta linha, impacto e correção em três padrões de JavaScript e TypeScript. O código enviado nunca é executado. Os dois modelos usam as mesmas regras, com mais espaço para frases e explicações no Pro. Veja os [limites](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md) e as [capturas](EVIDENCIAS.md).

Nos diagramas, as caixas tracejadas são passos que a tela não tem: desenho para uma evolução, e não implementação.

## Órbita Office — resumir texto ou documento

**Por que este fluxo:** resumir porque o usuário confere os fatos no texto original e mede o tempo poupado, o que torna o valor fácil de avaliar.

```mermaid
flowchart TD
  A[Usuário entra e abre o Office] --> B[Escolhe a equipe e o tipo de tarefa]
  B --> C[Cola o texto ou usa um exemplo]
  C -.-> C2[Escolhe objetivo ou tamanho do resumo]:::futuro
  C --> D[Envia]
  D --> E[Gateway: autentica o BFF e o usuário,<br/>confere que ele é da equipe]
  E --> F[Roteia por tipo e tamanho<br/>e estima o custo]
  F --> G[Reserva o custo no orçamento da equipe<br/>ou recusa: sem saldo ou sem orçamento]
  G --> H[Mascara CPF e e-mail<br/>e chama o modelo simulado]
  H --> I[Tela mostra o resumo extraído, o modelo,<br/>o motivo, o custo, o saldo e as máscaras]
  I --> J[Usuário copia o resultado ou faz outro pedido]

  classDef futuro stroke-dasharray: 5 5
```

## Órbita Dev — revisar trecho de código (tela web)

**Por que este fluxo:** revisar trechos porque um defeito conhecido permite verificar o achado e a correção, o que torna a qualidade da revisão verificável.

```mermaid
flowchart TD
  A[Desenvolvedor entra e abre o Dev] --> B[Escolhe a equipe]
  B --> C[Cola um trecho de código ou usa um exemplo]
  C -.-> C2[Define o foco da revisão]:::futuro
  C --> D[Envia]
  D --> E[Gateway: autentica o BFF e o usuário,<br/>confere que ele é da equipe]
  E --> F[Roteia por tamanho do trecho<br/>e estima o custo]
  F --> G[Reserva o custo no orçamento da equipe<br/>ou recusa: sem saldo ou sem orçamento]
  G --> H[Mascara CPF e e-mail<br/>e chama o modelo simulado]
  H --> I[Tela mostra achados ou limites da revisão, o modelo,<br/>o motivo, o custo, o saldo e as máscaras]
  I --> J[Desenvolvedor copia o resultado ou faz outro pedido]

  classDef futuro stroke-dasharray: 5 5
```

Nos dois fluxos, a tela mostra o aviso a partir de 80% do orçamento e, quando o pedido não cabe no saldo, a recusa sem cobrança. Trocar a equipe, a tarefa ou o texto limpa o resultado anterior.

### Órbita Dev na linha de comando (desenho, fora do escopo)

**Justificativa:** é a forma que o enunciado descreve ("integrado ao fluxo de código"): a revisão acontece onde o código já está, sem copiar e colar. Não foi implementada: exigiria um segundo chamador do Gateway, que hoje tem uma API key única guardada só no BFF ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)). O fluxo do Dev é entregue pela tela web.

```mermaid
flowchart TD
  A[Desenvolvedor faz git add]:::futuro --> B[Executa a CLI de revisão]:::futuro
  B --> C[CLI autentica no Gateway e escolhe a equipe]:::futuro
  C --> D[Envia o diff em stage]:::futuro
  D --> E[Gateway autentica, autoriza, roteia,<br/>reserva o orçamento e mascara]:::futuro
  E --> F[CLI exibe o resultado, o modelo e o custo simulado]:::futuro
  F --> G[Desenvolvedor avalia e decide o que aplicar]:::futuro

  classDef futuro stroke-dasharray: 5 5
```

## Regras comuns de interface

- Mostrar estados de carregamento, erro e bloqueio orçamentário.
- Exibir que o resultado e o custo são simulados e qual modelo foi selecionado.
- Não apresentar sugestões do modelo como automaticamente aplicadas.
- Usar entradas sintéticas na demonstração, sem código ou dados pessoais reais.
- O MVA não guarda histórico de resultados: a auditoria registra quem pediu, quando, o modelo e o custo, nunca o texto nem a resposta. Um histórico continua em aberto, para evitar guardar conteúdo sem necessidade.
