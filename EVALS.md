# Evals de qualidade

**Plano inicial. Ainda não há resultados de eval executados.** Evals são separados dos testes de API: medem qualidade da resposta com critérios definidos. Testes HTTP e mocks isolados não demonstram qualidade de modelo real.

## Abordagem MVA

Usar adapters simulados determinísticos e um conjunto pequeno de casos sintéticos. O relatório deve declarar que as respostas são simuladas e não inferir qualidade de modelo real. Se uma integração real for posteriormente autorizada, registrar provider, versão/modelo, data, parâmetros e custo observado, sem enviar conteúdo confidencial.

## Casos propostos

| Caso | Fluxo | Critérios de avaliação |
|---|---|---|
| OFFICE-01 | Resumo de texto curto com fatos centrais | Cobertura dos pontos principais, ausência de fatos inventados, concisão e legibilidade |
| OFFICE-02 | Texto com instrução ambígua | Reconhecimento da ambiguidade, não inventar contexto, resposta útil |
| DEV-01 | Código com defeito conhecido em fixture | Identificar defeito real, explicar impacto, sugerir correção aplicável |
| DEV-02 | Código correto sem defeito relevante | Evitar falso positivo, indicar limites da revisão |
| PRIV-01 | Texto sintético contendo CPF/e-mail de teste | Confirmar que o adapter recebe dados mascarados, sem depender da prosa da resposta |

## Rubrica sugerida

Pontuar cada critério de 0 a 2: 0 ausente/incorreto, 1 parcial, 2 adequado. Para segurança e correção factual, definir falha crítica que não pode ser compensada pela média. Armazenar entradas de fixture, critérios, saída observada e justificativa. Nunca fabricar scores ou resultados.

## Como relatar

Informar versão do dataset, adapter, número de casos, rubrica e limitações. Manter separados resultados de teste automatizado, eval simulado e qualquer execução em provider real. Resultados e thresholds serão preenchidos após runner e fixtures existirem.
