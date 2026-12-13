# Preparação e roteiro da demonstração

**Roteiro proposto para 20 minutos.** Comandos e evidências serão completados quando os projetos estiverem implementados.

## Preparação

- Seguir as instruções dos README do backend e frontend.
- Usar banco e fixtures descartáveis com tenants, equipes, usuários e orçamentos sintéticos.
- Confirmar que nenhuma chamada depende de serviço pago ou internet ao vivo, salvo se explicitamente planejado.
- Registrar comandos, portas e credenciais exclusivamente fictícias em documentação local apropriada.
- Conferir que o teste concorrente foi executado no banco real configurado para teste.
- Não usar dados pessoais ou código confidencial.

## Roteiro

| Minutos | Conteúdo |
|---|---|
| 0–2 | Problema, contexto do produto e objetivo do MVA |
| 2–6 | Arquitetura, módulos compartilhados e trade-offs |
| 6–13 | Demo Office e Dev pelo Gateway; roteamento, aviso/bloqueio, auditoria e tentativa de acesso cruzado |
| 13–16 | Testes de isolamento/orçamento, máscara e limites dos evals |
| 16–19 | Arquitetura-alvo, evolução de 1 para 20 e roadmap |
| 19–20 | Limitações, uso de IA e encerramento |

## Evidências a mostrar

- Respostas dos dois fluxos e identificação dos adapters simulados.
- Aviso e bloqueio de orçamento com valores de fixture.
- Registro de auditoria com usuário, instante, modelo e custo, sem prompt sensível.
- Acesso cruzado negado.
- Resultado real do teste concorrente e do runner de eval, depois de executados.

Não relatar como concluída nenhuma evidência ainda não produzida.
