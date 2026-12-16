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

## Entregáveis do desafio

Para executar o projeto, use o [Docker Compose integrado](INSTALACAO.md#instalação-integrada-com-docker-compose) ou a [instalação manual](INSTALACAO.md#instalação-manual). Para conhecer os dois fluxos sem instalar, abra as [capturas da demonstração](EVIDENCIAS.md).

| Item | Entregável | Onde encontrar |
|---|---|---|
| 1 | Especificação anterior à implementação | [SDD](SDD.md) e [primeiro registro](https://github.com/HenriqueVon/orbita-product-docs/commit/08025e8) |
| 2 | Código, testes automatizados e evals | [Gateway](https://github.com/HenriqueVon/orbita-gateway-api), [web](https://github.com/HenriqueVon/orbita-assistant-web), [resultados dos testes](EVIDENCIAS.md) e [evals](EVALS.md) |
| 3 | Fluxos e protótipos do Office e do Dev | [Fluxos](FLUXOS.md), [cenários de verificação](EVIDENCIAS.md#como-reproduzir-os-cenários) e [capturas](EVIDENCIAS.md#evidências) |
| 4 | Arquitetura, desenho e decisões | [Arquitetura](ARQUITETURA.md) e [ADRs](decisoes/README.md) |
| 5 | Roadmap de 12 meses | [Roadmap](ROADMAP.md) |
| 6 | Uso de IA e correções | [Registro de uso de IA](USO-DE-IA.md) |
| 7 | Instruções para rodar o projeto | [Instalação e testes](INSTALACAO.md) |

A [matriz de requisitos](MATRIZ-REQUISITOS.md) liga cada requisito às evidências.

## Estado da entrega

**Implementado e coberto por testes:** identidade com sessão (login, refresh rotativo, logout), isolamento por tenant, roteamento por pedido, orçamento por equipe com reserva atômica, auditoria, máscara de CPF e e-mail, as telas do Office, do Dev e da auditoria, e os evals de roteamento, Office, Dev e privacidade. A evidência de cada item está na [matriz](MATRIZ-REQUISITOS.md).

**Limitações conhecidas** (a lista completa, com a fonte de cada uma, está no [SDD](SDD.md#10-limitações-e-fora-do-escopo)):

- Os modelos são **simulados**: nenhum provider real é chamado, e os custos são centavos fictícios.
- A [avaliação das respostas](EVALS.md) usa regras sobre oito exemplos de conteúdo e dois de privacidade. O Office obteve 22/24 e o Dev 20/20. A avaliação não mede o desempenho de um modelo comercial.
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
| Comandos para execução e testes | [Instalação](INSTALACAO.md) |
| Cenários, capturas e resultados de testes | [Evidências](EVIDENCIAS.md) |
| Prioridades e evolução do produto | [Roadmap](ROADMAP.md) |
