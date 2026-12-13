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

## Órbita Dev — revisar trecho de código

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

## Regras comuns de interface

- Mostrar estados de carregamento, erro e bloqueio orçamentário.
- Exibir quando o custo é simulado e qual modelo foi selecionado.
- Não apresentar sugestões do modelo como automaticamente aplicadas.
- Usar entradas sintéticas na demonstração, sem código ou dados pessoais reais.
- A disponibilidade de histórico ou persistência de resultados continua em aberto. O MVA deve evitar guardar conteúdo sem necessidade.
