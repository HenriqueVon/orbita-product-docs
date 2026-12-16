# ADR-0003 — Roteamento por pedido e Dev com tela web e CLI

- **Estado:** aprovado pelo candidato
- **Data:** 13/12/2026
- **Revisa:** o item 3 do [ADR-0001](ADR-0001-politicas-do-mva.md)
- **Decisão vigente:** o roteamento é por pedido (itens 1 e 2), e o Órbita Dev é entregue só pela tela web; a CLI ficou fora do escopo (item 6, de 15/12/2026). O título e os itens 3 a 5 registram o plano original.
- **Contexto:** o enunciado pede rotear cada pedido para um entre dois modelos "por uma regra simples, como custo contra complexidade", e define o Órbita Dev como um assistente "integrado ao fluxo de código". O ADR-0001 fixou o modelo por produto (Office no econômico, Dev no avançado), o que faz cada frente usar sempre o mesmo modelo, sem uma decisão por pedido, e o protótipo do Dev como uma tela em que se cola código, que não está no fluxo de código.

## Decisão

1. **O roteamento é decidido pelo servidor a cada pedido.** Um indicador simples de complexidade, calculado na API, escolhe entre o modelo econômico e o avançado. O indicador combina o tipo de tarefa e o tamanho da entrada. O limiar fica em configuração e seu valor concreto é definido junto às fixtures. O Office e o Dev podem usar os dois modelos. A resposta informa o modelo escolhido e o motivo da decisão, para que a demonstração mostre a regra agindo.
2. **O tipo de tarefa e a equipe vêm do cliente, mas a API os valida.** O cliente nunca escolhe o modelo diretamente.
3. **O protótipo do Dev tem duas formas.** A tela web, no mesmo frontend do Office, é a primeira e o plano B. Uma CLI que revisa o `git diff` em stage e chama o Gateway é o diferencial, condicionada ao tempo disponível. *(Revisado no fechamento: a CLI ficou fora do escopo, ver o item 6.)*
4. *(Superado pelo item 6: a CLI não foi implementada.)* **A CLI autentica direto no Gateway**, com e-mail e senha pela mesma API de sessão, sem passar pelo BFF. O token fica na máquina do usuário, em um arquivo com permissão restrita. A proteção desse arquivo é uma limitação documentada do MVA.
5. *(É o que aconteceu: ver o item 6.)* **Se não couber, a CLI fica fora do MVA**, registrada como evolução no roadmap, e o fluxo do Dev é demonstrado pela tela web.
6. **Decisão do candidato (15/12/2026): a CLI fica fora.** O enunciado aceita "interface simples ou linha de comando", e o Dev já funciona pela tela. O motivo de fundo é de segurança: todas as rotas do Gateway exigem a API key, que hoje é uma só e fica guardada apenas no BFF ([SECURITY do Gateway](https://github.com/HenriqueVon/orbita-gateway-api/blob/develop/docs/SECURITY.md)). Uma CLI na máquina de quem desenvolve é um segundo chamador: ou receberia essa chave, o que a expõe, ou exigiria chaves por chamador, um trabalho novo no Gateway. A tabela de evolução da [arquitetura](../ARQUITETURA.md) já traz o primeiro chamador além do BFF como o sinal para chaves por chamador. O desenho do fluxo continua em [FLUXOS](../FLUXOS.md).

## Alternativas consideradas

- **Modelo fixo por produto.** Mais simples, mas não mostra uma decisão por pedido e pode ser lido como um mapeamento, não como roteamento.
- **Roteamento só pelo tipo de tarefa enviado pelo cliente.** Fácil de testar, mas o critério vem de fora e perde o sentido de "custo contra complexidade".
- **Dev apenas como tela web.** Reaproveita tudo, mas não está integrado ao fluxo de código, como o enunciado define o Dev.
- **Dev apenas como CLI.** Atende à definição do enunciado, mas exige a autenticação fora do BFF antes de qualquer demonstração e deixa o fluxo sem plano B.

## Consequências

- A função de roteamento é pura e testável com casos determinísticos, e cada fluxo exercita as duas rotas.
- A auditoria registra o modelo escolhido e o custo, e a resposta registra o motivo, sem guardar o conteúdo do pedido.
- O custo estimado depende do modelo escolhido, então a reserva do orçamento acontece depois do roteamento.
- A CLI soma cerca de meio dia e introduz um segundo caminho de autenticação. Por isso é a segunda fatia a cortar, depois da máscara de CPF e e-mail.
- O indicador e o limiar foram definidos na S2: complexidade = base do tipo de tarefa (`classify` 1, `summarize` 1, `draft` 2, `review-code` 2) mais 1 a cada 1.000 caracteres da entrada (no máximo 3), com limiar 3 em configuração. A base de `review-code` era 3 na S2, igual ao limiar, o que mandava toda revisão de código ao modelo avançado; foi baixada para 2 na S6, e agora um trecho com menos de 1.000 caracteres vai ao modelo econômico e um maior ao avançado.
