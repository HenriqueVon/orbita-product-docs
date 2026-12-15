# Órbita — documentação do desafio

Este repositório reúne a especificação e os materiais de produto e arquitetura do desafio de Tech Lead. A documentação descreve o estado conhecido e separa requisitos do enunciado, decisões confirmadas, propostas em validação e resultados já demonstrados.

## Repositórios

- [Backend — orbita-gateway-api](https://github.com/HenriqueVon/orbita-gateway-api)
- [Frontend — orbita-assistant-web](https://github.com/HenriqueVon/orbita-assistant-web)
- Documentação — este repositório

## Documentos

- [SDD](SDD.md) — requisitos, escopo e desenho técnico inicial
- [Matriz de rastreabilidade](MATRIZ-REQUISITOS.md) — requisito, verificação e evidência
- [Arquitetura](ARQUITETURA.md) — componentes, integrações e evolução
- [Fluxos do Office e Dev](FLUXOS.md) — casos de uso para os protótipos
- [Evals](EVALS.md) — evals de roteamento e de qualidade, com o primeiro resultado
- [Roadmap](ROADMAP.md) — evolução proposta em 12 meses
- [Plano de quatro dias](PLANO-4-DIAS.md) — sequência de entrega sob o prazo informado
- [Plano da demonstração](DEMO.md) — preparação e roteiro de 20 minutos
- [Registro de uso de IA](USO-DE-IA.md) — contribuições e correções verificáveis
- [Decisões](decisoes/README.md) — decisões confirmadas e propostas

## Estado

A solução está implementada nos repositórios de backend e frontend, e estes documentos registram o que foi construído, com a evidência de cada resultado. O que ficou de fora, e por quê, está em [Limitações e fora do escopo](SDD.md#10-limitações-e-fora-do-escopo). Nenhum resultado de teste, eval ou funcionalidade é declarado como concluído sem evidência registrada.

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

Os README dos repositórios de backend e frontend trazem a configuração e os comandos de cada projeto. O procedimento integrado, do banco ao navegador, e o roteiro de 20 minutos estão em [DEMO.md](DEMO.md).
