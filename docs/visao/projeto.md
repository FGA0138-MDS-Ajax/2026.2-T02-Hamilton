# Visão do Projeto

Resumo do documento *CoLecture: Visão do Produto e do Projeto*, **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/visao-do-produto-e-do-projeto.pdf){ target="_blank" rel="noopener" }.

## Histórico de revisões

| Data | Versão | Descrição | Autor |
| :--: | :----: | --------- | ----- |
| 24/09/2026 | 1.0 | Criação do documento com visão do produto, projeto, escopo e backlog inicial. | Grupo Hamilton |
| 07/10/2026 | 1.1 | Padronização da política de branches (sprintN), correção de siglas de cenários e dos níveis de teste. | Ricieri |
| 09/11/2026 | 1.2 | Correções após as considerações do professor na correção. | Ricieri |
| 24/11/2026 | 1.3 | Correções de normas ABNT apontadas na inspeção (DEF-002, DEF-003 e DEF-005). | Grupo Hamilton |

## Ciclo de vida

Para o desenvolvimento da plataforma de incentivo à leitura, a equipe adotou um ciclo de vida ágil baseado no **Scrum** (SUTHERLAND; SUTHERLAND, 2019), combinado a práticas do **XP (Extreme Programming)** (BECK; ANDRES, 2004). Essa abordagem foi escolhida porque o projeto tem várias funcionalidades e a experiência do usuário é um dos focos principais, exigindo validações frequentes e ajustes ao longo do caminho, algo que um modelo mais rígido e sequencial não permite com facilidade. Assim, o sistema é construído aos poucos, o que permite à equipe acompanhar o andamento e fazer ajustes durante o desenvolvimento.

O projeto está organizado em sprints de 7 dias. Ao longo do sprint, os desenvolvedores fazem reuniões rápidas para alinhar o andamento das tarefas. No final, há uma reunião de revisão, em que o PO avalia o que foi entregue, e uma retrospectiva, em que a equipe discute o que funcionou bem e o que pode melhorar no processo. Cada funcionalidade selecionada é implementada, testada e avaliada pela equipe antes de encerrar a sprint, e o backlog é atualizado ou reorganizado para orientar as próximas etapas.

As funcionalidades são descritas mostrando cada requisito do ponto de vista de quem vai usá-lo, e priorizadas em Must, Should e Could, o que ajuda a decidir o que precisa ser feito primeiro. O desenvolvimento segue essa ordem de prioridade: no começo, os recursos essenciais, como cadastro e login, e depois as demais funcionalidades, já distribuídas nas sprints planejadas pela equipe.

Como apoio ao processo, a equipe usa o Teams ou Discord para comunicação e reuniões, o GitHub para versionamento do código. Assim, o ciclo de vida escolhido permite construir o produto por partes, acompanhar o progresso, identificar problemas e fazer melhorias ao longo do projeto, em vez de desenvolver tudo de uma vez.

## Organização do projeto

*Quadro 5: Quadro de atribuições do projeto.*

| Papel | Atribuições | Responsável | Participantes |
| ----- | ----------- | ----------- | ------------- |
| Desenvolvedor | Codificar o produto, codificar testes unitários, realizar refatoração | Ana Clara e Henrique | Ana Clara, Henrique, Letícia, Jônatas, Arthur, Ricieri, Guilherme, Gabriel |
| Dono do Produto | Atualizar o escopo do produto, organizar o escopo das sprints, validar as entregas | Ricieri | Letícia, Arthur, Ricieri |
| Arquiteto de Software | Definir a arquitetura de sistema, definir tecnologias e padrões arquiteturais, orientar as decisões técnicas | Arthur Miguel | Arthur, Henrique |
| Analista de requisito e documentação | Levantar, analisar e documentar os requisitos do produto, manter a documentação atualizada | Jônatas | Jônatas, Arthur |
| Analista de Qualidade | Garantir a qualidade do produto, garantir o cumprimento do conceito de pronto, realizar inspeções de código, executar e auditar os casos de teste e registrar os resultados e defeitos nos relatórios de sprint | Letícia | Letícia, Ricieri, Gabriel |
| Engenheiro de dados | Projetar, organizar e manter a estrutura dos dados, definir e implementar soluções para armazenamento e manipulação dos dados | Guilherme | Guilherme, Ricieri, Ana Clara, Gabriel |

## Planejamento das Fases e/ou Iterações do Projeto {: #planejamento-das-sprints }

*Quadro 6: Planejamento do desenvolvimento do projeto.*

| Sprint | Produto (Entrega) | Data Início | Data Fim | Entregável(eis) | Responsáveis | % conclusão |
| :----: | ----------------- | :---------: | :------: | --------------- | ------------ | :---------: |
| Sprint 1 | Cadastro e gerenciamento de usuário | 07/10/2026 | 14/10/2026 | R01 - cadastro e login; R02 - admin editar usuário; R03 - admin inicial via seed; R04 - página de login | Desenvolvedores, analistas de requisitos e analistas de qualidade | 100% |
| Sprint 2 | Gestão de catálogo e avaliação de livros | 15/10/2026 | 21/10/2026 | R05 - Registrar livros; R06 - Pesquisar e filtrar; R07 - avaliar livros; R08 - páginas de registro de livros e avaliações | Desenvolvedores, analistas de requisitos e analistas de qualidade | 100% |
| Sprint 3 | Manter Comunidades | 22/10/2026 | 28/10/2026 | R09 - Manter Comunidade; R10 - Página de comunidade | Desenvolvedores, analistas de requisitos e analistas de qualidade | 100% |
| Sprint 4 | Metas de leitura e fóruns | 29/10/2026 | 04/11/2026 | R11 - Criar meta de leitura; R12 - Manter fórum; R13 - Visualizar metas ativas/encerradas; R14 - Moderar fórum. | Desenvolvedores, analistas de requisitos e analistas de qualidade | 100% |
| Sprint 5 | Acompanhamento de progresso e ofensivas de leitura | 05/11/2026 | 11/11/2026 | R15 - Registrar livro como lido; R16 - Registrar progresso diário; R17 - Ofensivas; R18 - Página de leitura e livros já lidos. | Desenvolvedores e analistas de qualidade | 100% |
| Sprint 6 | Sistema de conquistas, recomendações e testes | 12/11/2026 | 18/11/2026 | R19 - Insígnias; R20 - Recomendações por tema; R21 - Notificações e logs; R22 - Teste e documentação. | Desenvolvedores, engenheiro de dados e analistas de qualidade | 100% |
| Sprint 7 | Ajustes finais e apresentação | 19/11/2026 | 25/11/2026 | R23 – Ajustes finais e apresentação do produto. | Toda a equipe | 100% |

Além das sprints, o cronograma prevê dois marcos de controle:

- **11/11/2026, ponto de controle:** corresponde à release da versão que reúne as funcionalidades de cadastro, catálogo, comunidades, metas, fóruns e acompanhamento de leitura (R01 a R18), encerrando a Sprint 5.
- **16/11/2026, inspeção de qualidade:** conduzida pelo analista de qualidade, sobre o código e as funcionalidades entregues. Os reparos apontados nessa inspeção são tratados na Sprint 7, antes da apresentação final do produto.

## Matriz de Comunicação

*Quadro 7: Matriz de comunicação.*

| Descrição | Área/Envolvidos | Periodicidade | Produtos Gerados |
| --------- | --------------- | ------------- | ---------------- |
| Acompanhamento das Atividades em Andamento | Equipe do Projeto | Semanal | Ata de reunião, Relatório de situação do projeto |
| Acompanhamento dos Riscos, Compromissos, Ações Pendentes, Indicadores | Equipe do projeto | 3x por semana | Reportes no grupo do discord |
| Comunicar situação do projeto | Equipe, Prof/Monitor | Semanal | Ata de reunião, e Relatório de situação do projeto |
| Comunicação rápida e alinhamentos | Equipe do projeto | Conforme necessidade | Mensagem |

Ferramentas: Teams/Discord para as reuniões e WhatsApp para comunicações rápidas.

## Gerenciamento de Riscos

Para garantir a viabilidade e o cumprimento dos prazos do projeto, foram identificados os principais riscos técnicos e organizacionais. O Quadro 8 apresenta, para cada risco, o grau de exposição, as ações preventivas (mitigação) e as ações corretivas (contingência). O grau de exposição representa a combinação da probabilidade de ocorrência do risco com o seu grau de impacto sobre o andamento do projeto. Os níveis alto, médio e baixo foram definidos por consenso da equipe, a partir da análise conjunta desses dois fatores para cada risco, e não por cálculo numérico. Assim, os riscos classificados como de exposição alta recebem prioridade no planejamento das ações de prevenção e de contingência.

*Quadro 8: Administração dos riscos envolvidos no desenvolvimento.*

| Risco | Grau de exposição | Justificativa do grau | Plano de prevenção | Plano de contingência |
| ----- | :---------------: | --------------------- | ------------------ | --------------------- |
| Atraso na entrega de tarefas por falta de tempo dos membros | Alto | Os integrantes cursam outras disciplinas e têm outros compromissos, e o cronograma de sete sprints de sete dias é curto. | Definir sprints curtas com escopo reduzido e distribuir tarefas segundo a disponibilidade real dos membros. | Redefinir prioridades do projeto, movendo requisitos menos prioritários para sprints posteriores. |
| Saída ou inatividade de um membro da equipe | Médio | A probabilidade é baixa em um período curto, mas o impacto é relevante, porque algumas funções são concentradas em poucos integrantes. | Manter a documentação do código atualizada e fazer revisões de código em pares. | Redistribuir as tarefas essenciais entre os membros restantes e ajustar o escopo. |
| Dificuldade técnica com banco de dados ou integração | Médio | O SQLite é simples de configurar, mas a integração entre models, views e fóruns pode gerar erros que atrasem entregas. | Realizar testes de integração e testes das principais rotas logo no início das sprints. | Utilizar dados simulados para garantir o funcionamento do sistema nas demonstrações. |
| Bugs críticos encontrados perto da data de entrega final | Alto | O prazo entre a inspeção e a entrega final é curto, o que deixa pouco espaço para correções e retestes ao fim do processo de desenvolvimento. | Realizar testes contínuos de qualidade em todas as sprints. | Priorizar a correção de erros que afetem o uso principal (login e cadastro) e desativar recursos secundários com falha. |
| Falta de familiaridade com as tecnologias utilizadas | Médio | Parte da equipe tem pouca experiência com Django e com as práticas do Scrum e do XP, o que pode causar atrasos pontuais. | Realizar estudos prévios e alinhamentos técnicos no início do desenvolvimento de cada funcionalidade. | Solicitar apoio aos monitores e professores da disciplina e redistribuir tarefas entre a equipe. |

## Critérios de Replanejamento

O replanejamento do projeto será acionado pelas métricas do plano GQM, calculadas ao fim de cada sprint e registradas no relatório da sprint:

| Critério | Gatilho (métrica e limite) | Ação |
| -------- | -------------------------- | ---- |
| Atraso no cronograma | M1 inferior a 70% ao fim da sprint (Q1.3) | O escopo das sprints seguintes é reavaliado |
| Qualidade abaixo do aceitável | M2 superior a 0,2, ou seja, mais de 20% dos testes de uma funcionalidade com falha (Q2.3) | A sprint não é integrada à main; os defeitos são corrigidos e retestados antes da próxima entrega |
| Requisito sem validação | M3 inferior a 100% (Q3.2) | Os requisitos sem teste são testados antes da entrega da sprint |
| Riscos mapeados | Risco de exposição alta concretizado, com impacto em M1 (abaixo de 70%) ou M2 (acima de 0,2) no requisito afetado | As tarefas são redistribuídas conforme o plano de contingência. Riscos médios ou baixos seguem o planejamento ordinário |
| Ajuste interno de prioridades | M1 acumulada com projeção inferior a 90% ao fim da Sprint 6 (Q1.2) | Requisitos Should ou Could são adiados em favor de funcionalidades essenciais |
| Incompatibilidade técnica | Tecnologia ou integração inviável no prazo, evidenciada por M1 abaixo de 70% ou M2 acima de 0,2 no requisito afetado | Adota-se solução alternativa |

### Procedimento para Replanejamento

A cada revisão de sprint, a equipe acompanhará estes critérios e, caso seja necessário replanejar, este documento será devidamente atualizado e versionado no repositório.

## Processo de Desenvolvimento de Software

Conforme justificado na seção de ciclo de vida, o desenvolvimento segue um processo ágil, iterativo e incremental, baseado no Scrum (SUTHERLAND; SUTHERLAND, 2019) e complementado por práticas do XP (Extreme Programming) (BECK; ANDRES, 2004). O Scrum organiza o trabalho em ciclos curtos (sprints) com cerimônias bem definidas, se baseando no empirismo (método de aprendizagem que se apoia na prática e experiência) e no lean thinking (modo de pensar que foca no principal). Já o método XP é um estilo de desenvolvimento de software que se baseia na comunicação clara, no trabalho em equipe e feedback do PO (product owner). A equipe decidiu usar uma mistura dos dois métodos, assim potencializando ambos ao máximo e aproveitando de seus pontos fortes para a execução do produto, como a junção das práticas de sprints do Scrum, com o trabalho em equipe e comunicação clara entre os membros. O processo começa com o backlog do produto, construído a partir do escopo definido neste documento, e se repete a cada sprint até a entrega final. Em cada sprint, a equipe seleciona os itens de maior prioridade, implementa, testa, apresenta o resultado ao Product Owner e ajusta o planejamento seguinte.

O fluxo de trabalho Git será pré-definido para maior organização do código. Será criada uma branch para cada sprint, nomeada `sprintN` (`sprint1` a `sprint7`), na qual o desenvolvimento da sprint é realizado e integrado, de modo que os membros estejam sempre atualizados com o que está sendo desenvolvido e que erros ou conflitos entre o código de diferentes membros sejam resolvidos sem afetar a entrega. A branch `main` será a branch final, onde o produto é entregue: tudo será testado na `sprintN` e, após a confirmação dos testes, a `sprintN` será integrada à `main` ao final da sprint. Concluída a apresentação ao Product Owner, o replanejamento realimenta o planejamento da sprint seguinte, de modo que o fluxo da Figura 2 se repete ciclicamente até a entrega final.

![Fluxo de trabalho planejado](../img/visao-fig2-fluxo-trabalho.png)

*Figura 2: Fluxo de trabalho planejado. Fonte: Elaborado pelos autores (2026).*
