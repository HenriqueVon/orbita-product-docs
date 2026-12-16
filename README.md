# Órbita — documentação do desafio

Este repositório é o ponto de entrada da avaliação. Reúne a especificação, a arquitetura, os fluxos, os evals, o roadmap e o registro de uso de IA do desafio técnico de Tech Lead, e aponta para os dois repositórios de código.

## O desafio e a solução

A Vértice, empresa fictícia de serviços digitais, está construindo a **Órbita**, uma plataforma de IA própria com três frentes: o **Office** (assistente para áreas não técnicas), o **Dev** (assistente para quem desenvolve) e o **Gateway** (camada única de acesso aos modelos, com governança). O desafio pede o núcleo funcional do Gateway, um protótipo do Office e um do Dev sobre ele, e a arquitetura e o roadmap da plataforma completa.

A solução construída, em três repositórios:

- **Gateway:** recebe pedidos de usuários de dois tenants com dados isolados, roteia cada pedido para um entre dois modelos simulados por uma regra de complexidade, aplica um orçamento mensal por equipe com aviso e bloqueio, mascara CPF e e-mail antes do modelo e audita cada pedido.
- **Office e Dev:** duas telas web sobre o mesmo Gateway, mais uma tela de auditoria para o administrador do tenant. Os resultados são simulados, e as telas dizem isso.
- **Arquitetura e roadmap:** o que as três frentes compartilham, o que ficou simples de propósito, o que reforçar de 1 para 20 clientes e um roadmap de 12 meses.

## Repositórios

- [Backend: orbita-gateway-api](https://github.com/HenriqueVon/orbita-gateway-api)
- [Frontend: orbita-assistant-web](https://github.com/HenriqueVon/orbita-assistant-web)
- Documentação: este repositório

## Ordem de leitura sugerida

1. Este README e o [SDD](SDD.md): requisitos do enunciado, decisões e o que ficou de fora (a [seção 10](SDD.md#10-limitações-e-fora-do-escopo) lista as limitações).
2. [Arquitetura](ARQUITETURA.md): o desenho das três frentes, o que é compartilhado e específico, e a evolução de 1 para 20 clientes.
3. [Fluxos do Office e Dev](FLUXOS.md): os diagramas e as justificativas.
4. [Demonstração](DEMO.md): como rodar tudo localmente, o roteiro de 20 minutos e as capturas.
5. [Evals](EVALS.md): o que foi medido (roteamento e privacidade) e o que não foi (qualidade semântica).
6. [Matriz de requisitos](MATRIZ-REQUISITOS.md): cada requisito, a verificação e a evidência.
7. [Roadmap](ROADMAP.md) e [Decisões](decisoes/README.md): a evolução em 12 meses e os ADRs.
8. [Registro de uso de IA](USO-DE-IA.md): o que a IA fez, o que o candidato decidiu e o que precisou ser corrigido.

## Documentos

- [SDD](SDD.md): requisitos, escopo e desenho técnico
- [Matriz de requisitos](MATRIZ-REQUISITOS.md): requisito, verificação e evidência
- [Arquitetura](ARQUITETURA.md): componentes, integrações e evolução
- [Fluxos do Office e Dev](FLUXOS.md): os fluxos dos protótipos
- [Evals](EVALS.md): roteamento, privacidade e qualidade, com os resultados
- [Roadmap](ROADMAP.md): evolução proposta em 12 meses
- [Plano de quatro dias](PLANO-4-DIAS.md): histórico do plano de entrega, por fatias e gates
- [Demonstração](DEMO.md): execução local integrada, roteiro de 20 minutos e capturas de tela
- [Registro de uso de IA](USO-DE-IA.md): contribuições e correções verificáveis
- [Decisões](decisoes/README.md): os ADRs

## Estado: o que está implementado e o que ficou como evolução

**Implementado e coberto por testes:** identidade com sessão (login, refresh rotativo, logout), isolamento por tenant, roteamento por pedido, orçamento por equipe com reserva atômica, auditoria, máscara de CPF e e-mail, as telas do Office, do Dev e da auditoria, e os evals de roteamento e de privacidade. A evidência de cada item está na [matriz](MATRIZ-REQUISITOS.md).

**Limitações conhecidas** (a lista completa, com a fonte de cada uma, está no [SDD](SDD.md#10-limitações-e-fora-do-escopo)):

- Os modelos são **simulados**: nenhum provider real é chamado, e os custos são centavos fictícios.
- A **qualidade das respostas** é medida por regras sobre a resposta real do adapter, e a nota é baixa (Office 0 de 24, Dev 2 de 20), porque o simulador responde com uma frase fixa. O requisito de evals de qualidade está atendido; a evolução do simulador está decidida no [ADR-0004](decisoes/ADR-0004-simuladores-deterministicos-com-avaliacao-de-qualidade.md).
- A **CLI do Dev** ficou fora do escopo; o Dev funciona só pela tela web.
- A máscara de CPF e e-mail **não é anonimização**: nomes, telefones e e-mail por extenso passam.
- O limite de cada equipe vem do seed; a **administração do orçamento** é evolução do roadmap, assim como login social, MFA e provider real.

Nenhum resultado de teste, eval ou funcionalidade é declarado como concluído sem evidência registrada.

## Convenções e atualização obrigatória

A documentação, as mensagens de commit e os pull requests são escritos em português brasileiro, com o prefixo do conventional commits e os termos técnicos em inglês. Código, identificadores e comentários no código permanecem em inglês. Toda mudança no backend ou frontend que altere comportamento, contrato, arquitetura, segurança, operação ou decisões do produto deve atualizar os documentos correspondentes neste repositório no mesmo trabalho. A revisão da mudança deve incluir os links para os documentos atualizados ou justificar por que nenhum documento precisou mudar.

| Mudança no código | Documento a atualizar |
|---|---|
| Regra de produto, escopo ou requisito | [SDD](SDD.md) e [Matriz](MATRIZ-REQUISITOS.md) |
| Arquitetura, módulos, fluxo de requisição | [Arquitetura](ARQUITETURA.md) |
| Decisão nova ou revisada | um ADR em [decisões](decisoes/README.md) |
| Fluxos de Office e Dev | [Fluxos](FLUXOS.md) |
| Roteamento e qualidade das respostas | [Evals](EVALS.md) |
| Comandos de execução e demonstração | [Demo](DEMO.md) |
| Prazo, ordem e cortes | [Plano de quatro dias](PLANO-4-DIAS.md) e [Roadmap](ROADMAP.md) |

## Executar a solução

O procedimento integrado, do banco ao navegador, com o Gateway real, está em [DEMO.md](DEMO.md#preparação), junto com o roteiro de 20 minutos. Os README dos repositórios de [backend](https://github.com/HenriqueVon/orbita-gateway-api#readme) e de [frontend](https://github.com/HenriqueVon/orbita-assistant-web#readme) trazem a configuração e os comandos de cada projeto.
