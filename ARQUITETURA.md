# Arquitetura da Órbita

**Estado: atualizado conforme as fatias entregues** (o [plano](PLANO-4-DIAS.md) mostra quais). A CLI do Dev segue condicional, e o que o [roadmap](ROADMAP.md) descreve é evolução proposta, e não implementação. O que ficou de fora está em [Limitações e fora do escopo](SDD.md#10-limitações-e-fora-do-escopo).

## Contexto e componentes

```mermaid
flowchart LR
  U[Usuários] --> W[Órbita Web<br/>Office e Dev]
  U --> CLI[CLI do Dev<br/>condicional]
  CLI --> API
  W --> BFF[BFF<br/>sessão e proxy]
  BFF --> API[Gateway API<br/>Express modular]
  API --> AUTH[Autenticação e autorização<br/>sessão, tenant, equipe, role]
  API --> POL[Políticas<br/>tenant, equipe, orçamento]
  API --> ROUTE[Roteamento e proteção de dados]
  ROUTE --> AD[Adapter modelo econômico]
  ROUTE --> AV[Adapter modelo avançado]
  API --> DB[(PostgreSQL<br/>identidade, políticas, consumo, auditoria)]
  API --> OBS[Logs e métricas]
  API --> EVAL[Evals offline]
```

O Office e o Dev compartilham identidade, Gateway, políticas, persistência, observabilidade e critérios de avaliação. Cada fluxo mantém sua interface e instruções próprias; o Dev tem também uma CLI condicionada ao tempo, que fala direto com o Gateway. O BFF protege os tokens da aplicação no navegador e encaminha as chamadas ao backend conforme as regras do template web.

## Fluxo de uma solicitação

1. O usuário autentica-se. A API valida senha e cria a sessão; a cada pedido seguinte valida o token de acesso, a sessão ativa e o usuário ativo.
2. O BFF envia a solicitação autenticada à API.
3. A API deriva usuário e tenant do contexto autenticado (`User.tenantId`), valida que a equipe escolhida pertence ao tenant e ao usuário e ignora identificadores de tenant fornecidos pelo cliente.
4. O roteador calcula o indicador de complexidade (tipo de tarefa e tamanho da entrada) e escolhe um adapter segundo regra determinística ([ADR-0003](decisoes/ADR-0003-roteamento-por-pedido-e-dev-com-cli.md)).
5. O serviço de política verifica o orçamento e reserva de forma atômica o custo estimado do modelo escolhido.
6. A camada de privacidade troca CPFs e e-mails por `[CPF]` e `[EMAIL]` antes do adapter; o roteamento e o custo usam o texto original, e a resposta conta quantos valores foram mascarados ([ADR 0010 do Gateway](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/docs/adr/0010-masking-cpf-and-email-before-the-model.md)).
7. A chamada ao modelo acontece sem transação/lock aberto.
8. O resultado e o custo final são conciliados segundo uma política explicitada. A auditoria registra identidade, instante, modelo e custo, sem guardar conteúdo sensível por padrão: o pedido que chega ao modelo é gravado `PENDING` na mesma transação da reserva e completado depois, e os recusados são gravados finais (ADR 0009 do `orbita-gateway-api`).
9. A API retorna ao BFF o resultado e metadados úteis à interface, sem expor segredos do provider.

## Limites e trade-offs

- **Monólito modular:** reduz infraestrutura e acelera demonstração para equipe pequena. A separação interna por módulo permite evolução. Separar serviços só quando escala, isolamento operacional, ciclo de release ou ownership justificar o custo.
- **PostgreSQL e Prisma:** simplificam integridade relacional e oferecem transações/locks para orçamento. A prova de concorrência precisa usar banco real.
- **Modelos simulados:** tornam custo e resultado repetíveis e eliminam dependência externa na apresentação. Não provam qualidade de provider real, latência ou preço de mercado.
- **BFF:** mantém tokens fora do JavaScript e aproveita a estrutura existente. Acrescenta processo e configuração local.
- **Idioma da interface:** o Órbita Web abre sempre em português, sem olhar o idioma do navegador, e mantém o inglês como escolha no seletor. O motivo do roteamento e a resposta simulada saem do Gateway já em português e a tela os mostra como chegam; um provider real exigiria decidir a língua da resposta.
- **Autenticação integrada ao Gateway** ([ADR-0002](decisoes/ADR-0002-autenticacao-no-gateway.md)): um serviço e um banco só, sem chamada de rede por pedido, mas a identidade fica acoplada ao Gateway. Sinais para extraí-la como serviço: um segundo consumidor, SSO corporativo exigido por cliente ou necessidade de disponibilidade independente. Login social e MFA ficam fora da primeira fatia.

## Evolução de 1 para 20 clientes

Não é uma meta automática de migração tecnológica. Medir adoção, custo, latência, falhas de isolamento e carga operacional. Com clientes reais, avaliar limites por tenant, cotas e rate limits, métricas por cliente, gestão/rotação de chaves, retenção e exportação de auditoria, filas para workloads assíncronos e isolamento de dados mais forte. Separar serviços quando houver evidência de escalabilidade independente, exigência contratual/regulatória ou necessidade de disponibilidade distinta.

## Diagramas complementares

O fluxo de produto está em [FLUXOS.md](FLUXOS.md). O orçamento concorrente usa um UPDATE condicional por equipe e mês, e o timeout do adapter simulado devolve a reserva (ADR 0008 do `orbita-gateway-api` e [SDD](SDD.md)).
