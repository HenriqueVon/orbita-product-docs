# Fluxos Office e Dev

**Proposta para validar.** Ambos usam a mesma API Gateway e identidade. Os resultados simulados devem ser claramente indicados durante a demonstração.

## Órbita Office — resumir texto ou documento

**Justificativa:** resumo de conteúdo é um fluxo frequente e fácil de avaliar por utilidade, legibilidade e preservação dos pontos principais.

```mermaid
flowchart TD
  A[Usuário abre Office] --> B[Cola texto de exemplo]
  B --> C[Escolhe objetivo ou tamanho do resumo]
  C --> D[Confere aviso de dados e envia]
  D --> E[Gateway autentica e autoriza]
  E --> F[Aplica orçamento e roteia]
  F --> G[Exibe resumo, modelo e custo simulado]
  G --> H[Usuário copia ou ajusta pedido]
```

## Órbita Dev — revisar trecho de código (tela web)

**Justificativa:** revisão de código demonstra valor técnico direto e permite avaliar achados por correção, relevância e explicação acionável.

```mermaid
flowchart TD
  A[Desenvolvedor abre Dev] --> B[Cola trecho sintético de código]
  B --> C[Define foco da revisão]
  C --> D[Confere aviso de dados e envia]
  D --> E[Gateway autentica e autoriza]
  E --> F[Aplica orçamento e roteia]
  F --> G[Exibe achados, modelo e custo simulado]
  G --> H[Desenvolvedor avalia e copia observações]
```

### Órbita Dev na linha de comando (condicional)

**Justificativa:** é a forma que o enunciado descreve ("integrado ao fluxo de código"): a revisão acontece onde o código já está, sem copiar e colar. Entra se sobrar tempo ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)); a tela web é o plano B.

```mermaid
flowchart TD
  A[Desenvolvedor faz git add] --> B[Executa a CLI de revisão]
  B --> C[CLI autentica no Gateway e escolhe a equipe]
  C --> D[Envia o diff em stage]
  D --> E[Gateway autentica, autoriza, roteia e aplica orçamento]
  E --> F[CLI exibe achados, modelo e custo simulado]
  F --> G[Desenvolvedor avalia e decide o que aplicar]
```

## Regras comuns de interface

- Mostrar estados de carregamento, erro e bloqueio orçamentário.
- Exibir quando o custo é simulado e qual modelo foi selecionado.
- Não apresentar sugestões do modelo como automaticamente aplicadas.
- Usar entradas sintéticas na demonstração, sem código ou dados pessoais reais.
- A disponibilidade de histórico ou persistência de resultados continua em aberto. O MVA deve evitar guardar conteúdo sem necessidade.
