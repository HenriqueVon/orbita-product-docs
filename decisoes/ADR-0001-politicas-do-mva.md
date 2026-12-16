# ADR-0001 — Políticas funcionais do MVA

- **Estado:** aprovado pelo candidato
- **Data:** 13/12/2026
- **Contexto:** o desafio exige dois tenants isolados, roteamento entre dois modelos, orçamento mensal por equipe com aviso e bloqueio, auditoria e, como item desejável, máscara de CPF/e-mail. O prazo disponível informado é de quatro dias.

## Decisões

1. *(Revisado pelo [ADR-0002](ADR-0002-autenticacao-no-gateway.md): o tenant é um modelo próprio do Gateway.)* Cada `Tenant` representa uma empresa cliente. Cada usuário pertence a um único tenant no MVA. O tenant possui seus próprios usuários, equipes, orçamentos e auditoria.
2. *(Revisado pelo [ADR-0002](ADR-0002-autenticacao-no-gateway.md): a participação do usuário na equipe é validada dentro do Gateway.)* A API autoriza a equipe a partir da identidade autenticada e da participação do usuário na equipe. A escolha enviada pela interface não substitui a validação no servidor.
3. *(Revisado pelo [ADR-0003](ADR-0003-roteamento-por-pedido-e-dev-com-cli.md): o roteamento passa a ser por pedido.)* O roteamento é determinístico por tipo de tarefa: simples usa o modelo econômico, avançada usa o modelo avançado. Office usa o fluxo simples e Dev usa o avançado. A API valida o tipo permitido.
4. Custos são simulados em centavos inteiros. O limite é mensal por equipe e calculado em UTC. O aviso ocorre em 80%. Solicitações acima do limite são bloqueadas. Ausência de orçamento também bloqueia.
5. O custo estimado é reservado atomicamente antes de chamar o adapter. Para timeout de adapter simulado, a reserva é liberada sem custo. A incerteza de cobrança de providers reais fica fora do MVA e deverá receber política específica antes de integração real.
6. A auditoria registra tenant, equipe, usuário, instante UTC, modelo, custo e status/resultado, sem persistir prompt ou resposta. A leitura é restrita ao tenant e a perfis administrativos autorizados.
7. Mascaramento de CPF/e-mail é desejável e será incluído se o prazo permitir sem comprometer os requisitos obrigatórios. Sua verificação inspeciona o payload entregue ao adapter e usa valores sintéticos. Limitações da detecção serão documentadas.
8. *(Ampliado na S8: um conjunto de roteamento com 12 casos e dois casos de privacidade, ver o [EVALS](../EVALS.md).)* Evals começam com quatro casos sintéticos, dois para Office e dois para Dev, avaliados quanto a correção, utilidade e invenção de fatos. Evals de adapters simulados não serão apresentados como medição de modelos reais.

## Consequências

- O desenho é simples, reprodutível e cobre os cenários centrais do desafio.
- A decisão de cada usuário pertencer a um único tenant é uma simplificação do MVA, não uma restrição definitiva do produto. Um tenant pode ter vários usuários.
- Valores concretos de custo e mapeamento de permissões ainda precisam ser definidos nas fixtures/configuração. *(Resolvido: as permissões no [ADR-0002](ADR-0002-autenticacao-no-gateway.md), com o `role`, e os custos na S2, como constantes no código do Gateway; ver o [SDD](../SDD.md) §7.)*
- O tratamento de timeout simulado não prova como um provider real cobra ou reconcilia chamadas incertas.
- A máscara não equivale a anonimização completa nem a uma solução geral de prevenção de perda de dados.
