# Métricas e Medições (GQM)

Resumo do documento *CoLecture: Visão do Produto e do Projeto*, **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/visao-do-produto-e-do-projeto.pdf){ target="_blank" rel="noopener" }.

A equipe elaborou o plano de medição segundo o paradigma **GQM** (*Goal, Question, Metric*) (BASILI; CALDIERA; ROMBACH, 1994), no qual cada objetivo de medição é desdobrado em questões que, para serem respondidas, dependem de métricas quantificáveis. As tabelas a seguir apresentam, para cada objetivo, o objeto, o propósito, o ponto de vista e o ambiente, as questões que o orientam e as métricas associadas.

## Objetivo 1 - Acompanhar o progresso do desenvolvimento

*Quadro 12: Objetivo 1.*

| Item | Descrição |
| ---- | --------- |
| Objeto | Requisitos do sistema |
| Propósito | Controlar o progresso do desenvolvimento dos requisitos ao longo das sprints, identificando desvios em relação ao planejado |
| Ponto de vista | Equipe de desenvolvimento |
| Ambiente | Sprints 1 a 6, no ambiente de desenvolvimento e versionamento do projeto (GitHub), com a implementação realizada pelos desenvolvedores |

O Quadro 12 define o primeiro objetivo de medição. O objeto medido são os requisitos do sistema, e o propósito é controlar o progresso do desenvolvimento ao longo das sprints, identificando desvios em relação ao planejado. A medição é feita do ponto de vista da equipe de desenvolvimento, nas Sprints 1 a 6, no ambiente de desenvolvimento e versionamento do projeto (GitHub).

*Quadro 13: Questões do Objetivo 1.*

| Questão | Descrição | Métrica que responde |
| :-----: | --------- | -------------------- |
| Q1.1 | Quantos dos requisitos planejados para a sprint foram concluídos? | M1, calculada ao fim de cada sprint |
| Q1.2 | O ritmo de conclusão é suficiente para entregar o escopo planejado até a Sprint 6? | M1 acumulada, comparada à meta de 90% ao fim da Sprint 6 |
| Q1.3 | O atraso de alguma sprint exige acionar o replanejamento? | M1 abaixo de 70% ao fim da sprint |

### Métricas desse objetivo

*Quadro 14: Métricas do Objetivo 1.*

| Definição | Cálculo | Unidade | Momento de medição | Valor esperado | Análise |
| --------- | ------- | ------- | ------------------ | -------------- | ------- |
| Taxa de conclusão dos requisitos | (Requisitos concluídos ÷ Requisitos planejados) × 100 | Porcentagem de requisitos | Ao final de cada sprint | Ao fim de cada sprint, no mínimo 70% dos requisitos planejados concluídos; ao fim da Sprint 6, no mínimo 90% | Permite acompanhar o andamento ao longo de todo o projeto e identificar atrasos cedo. Quando o valor ficar abaixo de 70%, aciona o replanejamento previsto na Seção 2.6 |

O Quadro 14 apresenta a métrica associada a esse objetivo, a taxa de conclusão dos requisitos, calculada pela razão entre os requisitos concluídos e os planejados ao final de cada sprint. Espera-se no mínimo 70% de conclusão em cada sprint e 90% ao final da Sprint 6. Um valor abaixo de 70% aciona os critérios de replanejamento descritos na Seção 2.6.

## Objetivo 2 - Avaliar a qualidade de software

*Quadro 15: Objetivo 2.*

| Item | Descrição |
| ---- | --------- |
| Objeto | Funcionalidades implementadas do sistema |
| Propósito | Identificar defeitos nas funcionalidades implementadas a cada sprint, para avaliar a qualidade do software e orientar as correções antes da entrega |
| Ponto de vista | Analistas de Qualidade e desenvolvedores |
| Ambiente | Sprints 1 a 6, com os testes executados no ambiente de desenvolvimento local e na branch sprintN, pelos analistas de qualidade e desenvolvedores |

O Quadro 15 define o segundo objetivo, voltado à qualidade do software. O objeto são as funcionalidades implementadas, e o propósito é identificar defeitos a cada sprint para orientar as correções antes da entrega. O ponto de vista é o dos analistas de qualidade e dos desenvolvedores, e os testes ocorrem no ambiente local e na branch sprintN.

*Quadro 16: Questões do Objetivo 2.*

| Questão | Descrição | Métrica que responde |
| :-----: | --------- | -------------------- |
| Q2.1 | Que proporção dos testes executados na sprint foi reprovada? | M2, calculada ao fim de cada sprint |
| Q2.2 | A qualidade das entregas melhora ou piora ao longo das sprints? | M2 comparada entre sprints consecutivas |
| Q2.3 | A quantidade de defeitos está dentro do limite aceitável para integrar a sprint à main? | M2 igual ou inferior a 0,2 (até 20% dos testes executados reprovados) |

### Métricas desse objetivo

*Quadro 17: Métricas do Objetivo 2.*

| Definição | Cálculo | Unidade | Momento de medição | Valor esperado | Análise |
| --------- | ------- | ------- | ------------------ | -------------- | ------- |
| Densidade de defeitos | Nº de testes que falharam ÷ nº de testes da funcionalidade | Testes com falha/teste da funcionalidade | Ao final de cada sprint | No máximo 0,2 | Permite acompanhar a ocorrência de defeitos ao longo das sprints e verificar se a qualidade evolui. Valores acima do esperado indicam necessidade de reparos antes da próxima entrega |

O Quadro 17 detalha a métrica de densidade de defeitos, obtida pela divisão do número de testes que falharam pelo número de testes da funcionalidade ao final de cada sprint. O limite aceitável é de 0,2 (até 20% dos testes da funcionalidade com falha); valores acima desse limite indicam a necessidade de reparos antes da entrega seguinte.

## Objetivo 3 - Avaliar a cobertura dos testes

*Quadro 18: Objetivo 3.*

| Item | Descrição |
| ---- | --------- |
| Objeto | Requisitos do sistema |
| Propósito | Verificar se todos os requisitos implementados foram contemplados pelos testes, para garantir que nenhuma funcionalidade seja entregue sem validação |
| Ponto de vista | Analistas de qualidade e desenvolvedores |
| Ambiente | Sprints 1 a 6, com os testes executados no ambiente de desenvolvimento e na branch sprintN, pelos analistas de qualidade e desenvolvedores |

O Quadro 18 define o terceiro objetivo, que trata da cobertura dos testes. O objeto são os requisitos do sistema, e o propósito é verificar se todos os requisitos implementados foram contemplados pelos testes, de modo que nenhuma funcionalidade seja entregue sem validação.

*Quadro 19: Questões do Objetivo 3.*

| Questão | Descrição | Métrica que responde |
| :-----: | --------- | -------------------- |
| Q3.1 | Que proporção dos requisitos implementados na sprint foi testada? | M3, calculada ao fim de cada sprint |
| Q3.2 | Algum requisito implementado está sendo entregue à main sem validação? | M3 abaixo de 100% |

### Métricas desse objetivo

*Quadro 20: Métricas do Objetivo 3.*

| Definição | Cálculo | Unidade | Momento de medição | Valor esperado | Análise |
| --------- | ------- | ------- | ------------------ | -------------- | ------- |
| Cobertura de testes | (Requisitos testados ÷ Requisitos implementados) × 100 | Porcentagem de requisitos | Ao final de cada sprint | 100% dos requisitos implementados testados em cada sprint, que devem ser testados antes da entrega da sprint | Permite verificar se todos os requisitos implementados foram contemplados nos testes. Um valor abaixo de 100% indica requisitos sem validação, que devem ser testados antes da entrega da sprint |

O Quadro 20 apresenta a métrica de cobertura de testes, calculada pela razão entre os requisitos testados e os implementados em cada sprint. A meta é de 100%; qualquer valor inferior indica requisitos ainda sem validação, que devem ser testados antes da entrega da sprint.
