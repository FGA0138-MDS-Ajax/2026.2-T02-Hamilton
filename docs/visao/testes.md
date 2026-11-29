# Testes de Software

Resumo do documento *CoLecture: Visão do Produto e do Projeto*, **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/visao-do-produto-e-do-projeto.pdf){ target="_blank" rel="noopener" }.

A garantia da qualidade do software CoLecture apoia-se em um processo estruturado de verificação e validação, cujo objetivo é assegurar que as funcionalidades desenvolvidas atendam rigorosamente aos requisitos funcionais e não funcionais estabelecidos na declaração de escopo (PRESSMAN; MAXIM, 2016). A estratégia de testes abrange múltiplos níveis, tipos de avaliação e ambientes integrados ao fluxo de controle de versão da equipe.

## Níveis de Testes Abordados

A verificação do sistema é conduzida em três níveis complementares:

1. **Testes Unitários:** Focam na validação isolada de componentes individuais do back-end e regras de negócio codificadas em Python/Django, tais como funções de cálculo da média de avaliação dos livros, algoritmo de contagem de ofensivas (streaks) diárias e regras de permissão por perfil de acesso (Cliente, Moderador e Administrador).
2. **Testes de Integração:** comunicação entre os módulos, incluindo persistência e consulta no SQLite, integração das views com as rotas (URLconf) e os models, e sincronização entre ações nos fóruns e as metas de leitura ativas. Inclui os testes automatizados que simulam requisições HTTP com o `django.test.Client` (sem navegador nem interface gráfica), como o CT01 e o CT07 (`accounts/tests.py`): eles exercitam rota, view, formulário, model e banco em conjunto, mas não a interface renderizada.
3. **Testes de Sistema:** comportamento do software como um todo, na perspectiva do usuário final, com jornadas completas (cadastro de novo leitor, entrada em comunidade, registro diário de páginas lidas e alcance de metas colaborativas) pela interface responsiva. Só é classificado neste nível o teste executado pela interface, seja manualmente no navegador, seja por ferramenta de automação de interface (como Selenium ou Playwright).

## Tipos de Testes Abordados

Os testes categorizam-se de acordo com o objetivo da avaliação:

● **Testes Funcionais:** Destinados a validar se as saídas produzidas pela aplicação correspondem aos comportamentos especificados nos requisitos (R01 a R21) (CT06 cobre R21). Cobrem o fluxo de autenticação, operações de cadastro e filtragem no catálogo de livros, gerenciamento de membros em comunidades, moderação de tópicos em fóruns e concessão de insígnias de progresso.  
● **Testes Não Funcionais:** Avaliam critérios qualitativos e operacionais do sistema. Compreendem a checagem da responsividade da interface web em diferentes resoluções e telas, a verificação da integridade das sementes de inicialização do banco (seeds) e o envio correto de notificações e logs do sistema (R21).  

## Técnicas de teste

Os casos de teste combinam técnicas de caixa-preta e de caixa-branca (Pressman e Maxim, 2016):

*Quadro 21: Técnicas de teste aplicadas.*

| Técnica | Como é aplicada | Exemplos no projeto |
| ------- | --------------- | ------------------- |
| **Caixa-preta** | O teste usa apenas as entradas e as saídas previstas nos requisitos, sem depender do código interno. É a base dos testes de integração com o `django.test.Client` e dos testes de sistema pela interface | Login com credenciais válidas e inválidas (CT01); jornadas completas pelo navegador em system_tests (CT01 a CT07) |
| **Partição de equivalência** | As entradas são divididas em classes válidas e inválidas, e cada classe é testada com ao menos um valor representativo. Nos testes, os métodos costumam vir em pares VALID e INVALID | Nota da avaliação: válida (1 a 5) e inválida (texto, 6.0 ou 9.0) (CT02); criação e edição de meta com dados válidos e inválidos e com e sem permissão (CT04) |
| **Análise de valor-limite** | São testados os valores nas bordas de cada classe, onde os erros são mais frequentes | Notas 1.0 e 5.0 aceitas e 6.0 recusada (CT02); páginas lidas igual a zero e maior que o total do livro, progresso menor ou igual ao anterior e data de amanhã recusados (CT05); ofensiva mantida com leitura de ontem e zerada ao faltar um dia (CT05) |
| **Caixa-branca** | O teste é escrito a partir da lógica interna (models, services e regras de validação), para percorrer os caminhos e as condições do código | Algoritmo de contagem da ofensiva em ProfileStreakModelTests; validações do model ReadingSession em ReadingSessionModelTests; regras de participação em metas do GoalService (CT04) |

Os testes de sistema também incluem cenários de robustez (`SiteBreakingEdgeCasesSystemTest`), que tentam quebrar o site com dados duplicados, valores negativos, mensagens em branco e URLs inexistentes ou malformadas.

## Ambientes de Testes e Integração Contínua

Os ambientes de testes estão estritamente vinculados ao fluxo de trabalho Git e à política de branches estipulada na Seção 3 deste documento:

● **Ambiente de Desenvolvimento Local:** Espaço individual em que desenvolvedores e analistas de qualidade executam suítes de testes unitários e de integração antes da submissão de código (commit).  
● **Branch sprintN (sprint1 a sprint7) (Ambiente de Homologação e Integração):** Canal centralizador onde os testes de integração e de sistema são executados para validar a fusão de novos recursos. Nenhuma funcionalidade é integrada à branch de produção sem a aprovação completa nos testes aplicados na sprintN.  
● **Branch main (Ambiente de Produção/Entrega):** Alvo da entrega final ao término de cada sprint. Recebe apenas código devidamente testado, auditado pela equipe de qualidade e aprovado pelo Dono do Produto (Product Owner), garantindo estabilidade e ausência de regressões no produto entregue.  

### Integração contínua

A validação automática é feita pelo GitHub Actions, no workflow Testes do Django (`.github/workflows/django_tests.yml`), adotado a partir da Sprint 7:

1. **Quando roda:** a cada push em qualquer branch, a cada pull request e manualmente (`workflow_dispatch`). Assim, todo commit na sprintN e o pull request da sprintN para a main disparam os testes.
2. **Testes por app (test-apps):** um job para cada app Django (accounts, books, communities, forums, goals, logs, main, notifications e rewards), executados em paralelo com `python manage.py test <app>`. Um app com falha não interrompe os demais (`fail-fast: false`), de modo que o relatório mostra todos os apps reprovados de uma vez.
3. **Testes de sistema (test-system):** instala o navegador Chromium do Playwright e executa `python manage.py test system_tests`, que percorre as jornadas dos CT01 a CT07 pela interface.
4. **Ambiente:** Ubuntu com Python 3.14 e as dependências do `requirements.txt`.

O pull request da sprintN para a main só é integrado com todos os jobs aprovados, conforme a regra de que nada vai à main sem aprovação completa. Uma falha na CI é tratada como teste reprovado: o defeito é registrado no relatório da sprint, corrigido e retestado até que a execução fique verde.

## Formas de Análise dos Testes Propostos

A eficácia do processo de testes é monitorada por meio do acompanhamento contínuo dos indicadores previstos no plano de medição GQM (Seção 5.1). Utilizam-se as seguintes métricas de análise:

● **Taxa de Cobertura de Requisitos:** Razão entre os requisitos testados e os implementados em cada sprint, com meta de atingimento de 100%.  
● **Densidade de Defeitos:** nº de testes que falharam ÷ nº de testes da funcionalidade, calculada ao fim de cada sprint, com tolerância máxima de 0,2 (até 20% dos testes da funcionalidade com falha).  

## Análise de Resultados e Lógica do Roteiro de Testes (Previsto vs. Realizado)

A execução operacional das validações é estruturada na forma de um Roteiro de Testes (Seção 6.2), composto por casos de testes (CT01 a CT07) derivados dos cenários e requisitos do backlog.

Cada caso de teste estabelece um comportamento esperado (Resultado Previsto). Durante a bateria de testes, a equipe registra a resposta observada na aplicação (Resultado Realizado). O critério de avaliação obedece à seguinte lógica de controle de qualidade:

● **Resultado Previsto = Resultado Realizado => Teste Aprovado (Ausência de defeitos)**  
● **Resultado Previsto ≠ Resultado Realizado => Teste Reprovado Defeito identificado**  

Sempre que o resultado obtido diferir do previsto, um apontamento de defeito é registrado pela equipe e deverá ser corrigido ou na mesma sprint ou na sprint seguinte. A funcionalidade afetada é submetida à correção pela equipe de desenvolvimento e inserida na esteira de retestes até que o Resultado Realizado iguale-se ao Previsto, autorizando a promoção do código para a branch main.

## Roteiro de Testes

Para verificar se o CoLecture funciona como o esperado e atende aos requisitos do projeto, elaboramos este roteiro de testes com base nos conceitos de Engenharia de Software (PRESSMAN; MAXIM, 2016). Dividimos as validações nos casos de teste CT01 ao CT07, apresentando os objetivos, as pré-condições e os critérios de aceitação do sistema. O detalhamento completo de cada caso de teste está descrito nos Quadros 18 ao 24 a seguir.

| Caso | Nome | Requisitos Associados | Nível do Teste | Tipo de Teste |
| :--: | ---- | --------------------- | -------------- | ------------- |
| [CT01](#ct01) | Validação de Autenticação, Cadastro e Perfil | R01, R02, R03, R04 (Sprint 1) | Integração | Funcional |
| [CT02](#ct02) | Catálogo, Registro, Busca e Avaliação de Livros | R05, R06, R07, R08 (Sprint 2) | Integrado / Sistema | Funcional |
| [CT03](#ct03) | Manter Comunidade e Interface da Página | R09, R10 (Sprint 3) | Sistema | Funcional |
| [CT04](#ct04) | Metas de Leitura, Manter e Moderar Fórum | R11, R12, R13, R14 (Sprint 4) | Sistema | Funcional |
| [CT05](#ct05) | Registro de Progresso, Livro Lido, Página de Leitura e Ofensivas | R15, R16, R17, R18 (Sprint 5) | Integrado / Sistema | Funcional |
| [CT06](#ct06) | Insígnias, Recomendações por Tema e Notificações | R19, R20, R21 (parte de notificações) (Sprint 6) | Sistema | Funcional e Não Funcional |
| [CT07](#ct07) | Gestão Administrativa e Inicialização via Seed | R02, R03 (Sprint 1 / Gestão Geral) | Integração | Funcional e Não Funcional |

### CT01

*Quadro 18 – Caso de Teste CT01: Validação de Autenticação, Cadastro e Perfil*

| Item | Descrição |
| ---- | --------- |
| Código do Teste | CT01 |
| Nome do Teste | Validação de Autenticação, Cadastro e Perfil |
| Requisitos Associados | R01, R02, R03, R04 (Sprint 1) |
| Objetivo do Teste | Garantir que o usuário consiga criar uma conta, realizar login com credenciais válidas, efetuar logout e editar suas informações na página de perfil. |
| Nível do Teste | Integração (requisições simuladas com django.test.Client, sem interface) |
| Tipo de Teste | Funcional |
| Precondições | Aplicação no ar e página de login/cadastro acessível. |
| Critério de Aceito / Rejeitado | **Aceito:** O usuário cria a conta, acessa a plataforma e atualiza dados do perfil com sucesso.<br>**Rejeitado:** Erro ao autenticar credenciais válidas ou falha ao salvar alterações de perfil. |
| Responsável pela execução | Letícia (líder de Qualidade) |
| Auditoria | Letícia (líder de Qualidade) |
| Ambiente de execução | Local e branch sprint1 |
| Registro dos resultados | docs/sprints/sprint1.md |
| Esforço estimado | 1 h |

O Quadro 18 descreve o caso de teste CT01, que cobre os requisitos da Sprint 1 (R01 a R04). Trata-se de um teste de sistema, do tipo funcional, que verifica se o usuário consegue criar uma conta, entrar e sair da plataforma e editar o próprio perfil. O teste é aceito quando todo esse fluxo é concluído com sucesso e rejeitado se houver erro na autenticação de credenciais válidas ou falha ao salvar o perfil.

### CT02

*Quadro 19 – Caso de Teste CT02: Catálogo, Registro, Busca e Avaliação de Livros*

| Item | Descrição |
| ---- | --------- |
| Código do Teste | CT02 |
| Nome do Teste | Catálogo, Registro, Busca e Avaliação de Livros |
| Requisitos Associados | R05, R06, R07, R08 (Sprint 2) |
| Objetivo do Teste | Validar as páginas de registro e pesquisa, o cadastro de livros inexistentes, os filtros do catálogo e o sistema de avaliação (nota 1-5, resenhas e média do livro). |
| Nível do Teste | Integrado / Sistema |
| Tipo de Teste | Funcional |
| Precondições | Usuário autenticado e catálogo populado para buscas. |
| Critério de Aceito / Rejeitado | **Aceito:** O livro é registrado na página dedicada, aparece nos filtros de busca e permite receber nota (1-5) e resenha, calculando a média corretamente.<br>**Rejeitado:** Livro não cadastrado, falha nos filtros da busca ou erro no cálculo da média das avaliações. |
| Responsável pela execução | Letícia (líder de Qualidade) |
| Auditoria | Letícia (líder de Qualidade) |
| Ambiente de execução | Local e branch sprint2 |
| Registro dos resultados | docs/sprints/sprint2.md |
| Esforço estimado | 1,5 h |

O Quadro 19 descreve o caso de teste CT02, referente aos requisitos da Sprint 2 (R05 a R08). Ele combina os níveis de integração e de sistema para validar o cadastro de livros ainda inexistentes, a busca e os filtros do catálogo e o sistema de avaliação, incluindo o cálculo da média das notas. A rejeição ocorre se o livro não for cadastrado, se os filtros falharem ou se a média for calculada incorretamente.

### CT03

*Quadro 20 – Caso de Teste CT03: Manter Comunidade e Interface da Página*

| Item | Descrição |
| ---- | --------- |
| Código do Teste | CT03 |
| Nome do Teste | Manter Comunidade e Interface da Página |
| Requisitos Associados | R09, R10 (Sprint 3) |
| Objetivo do Teste | Validar a página de comunidade e todas as ações de "manter": criação, configuração de privacidade (aberta/fechada), aprovação e remoção de membros e exclusão/arquivamento da comunidade. |
| Nível do Teste | Sistema |
| Tipo de Teste | Funcional |
| Precondições | Usuário autenticado no sistema com perfil de Leitor/Cliente. |
| Critério de Aceito / Rejeitado | **Aceito:** A página da comunidade exibe todas as informações e o moderador consegue gerenciar membros, aprovar solicitações ou excluir a comunidade.<br>**Rejeitado:** Falha ao carregar a página da comunidade ou negação de acesso nas funções do moderador. |
| Responsável pela execução | Letícia (líder de Qualidade) |
| Auditoria | Letícia (líder de Qualidade) |
| Ambiente de execução | Local e branch sprint3 |
| Registro dos resultados | docs/sprints/sprint3.md |
| Esforço estimado | 2,5 h |

O Quadro 20 descreve o caso de teste CT03, que valida os requisitos R09 e R10 da Sprint 3. O teste verifica a página da comunidade e as ações de manutenção, como criação, definição de privacidade, aprovação e remoção de membros e exclusão ou arquivamento. Parte-se de um usuário autenticado com perfil de leitor, e o teste é rejeitado se a página não carregar ou se o moderador não tiver acesso às suas funções.

### CT04

*Quadro 21 – Caso de Teste CT04: Metas de Leitura, Manter e Moderar Fórum*

| Item | Descrição |
| ---- | --------- |
| Código do Teste | CT04 |
| Nome do Teste | Metas de Leitura, Manter e Moderar Fórum |
| Requisitos Associados | R11, R12, R13, R14 (Sprint 4) |
| Objetivo do Teste | Testar a criação de metas por capítulos, a visualização de metas ativas/encerradas, a criação/arquivamento de fóruns por meta e as ferramentas de moderação (fixar, trancar, editar e excluir tópicos). |
| Nível do Teste | Sistema |
| Tipo de Teste | Funcional |
| Precondições | Comunidade criada e usuário autenticado como Moderador. |
| Critério de Aceito / Rejeitado | **Aceito:** A meta é criada com datas/capítulos, o progresso é listado na visão de metas ativas/encerradas e o moderador consegue fixar/trancar/editar/excluir tópicos do fórum.<br>**Rejeitado:** Metas não diferenciam status ativo/encerrado ou falha nas permissões de moderação do fórum. |
| Responsável pela execução | Letícia (líder de Qualidade) |
| Auditoria | Letícia (líder de Qualidade) |
| Ambiente de execução | Local e branch sprint4 |
| Registro dos resultados | docs/sprints/sprint4.md |
| Esforço estimado | 4,5 h |

O Quadro 21 descreve o caso de teste CT04, que abrange os requisitos R11 a R14 da Sprint 4. Com uma comunidade já criada e um moderador autenticado, verifica-se a criação de metas por capítulos, a separação entre metas ativas e encerradas, a criação e o arquivamento dos fóruns de cada meta e as ferramentas de moderação (fixar, trancar, editar e excluir tópicos).

### CT05

*Quadro 22 – Caso de Teste CT05: Registro de Progresso, Livro Lido, Página de Leitura e Ofensivas*

| Item | Descrição |
| ---- | --------- |
| Código do Teste | CT05 |
| Nome do Teste | Registro de Progresso, Livro Lido, Página de Leitura e Ofensivas |
| Requisitos Associados | R15, R16, R17, R18 (Sprint 5) |
| Objetivo do Teste | Validar a página de leitura com abas distintas (leitura do dia vs. livros já lidos), o registro diário de progresso, a marcação do livro como lido e o cálculo das ofensivas (pessoal e da comunidade). |
| Nível do Teste | Integrado / Sistema |
| Tipo de Teste | Funcional |
| Precondições | Usuário possui livros vinculados à sua conta ("em andamento" ou "lidos"). |
| Critério de Aceito / Rejeitado | **Aceito:** A página de leitura alterna corretamente entre as abas, o progresso/livro lido é registrado com data/porcentagem e a ofensiva (streak) acumula os dias consecutivos.<br>**Rejeitado:** Erro de navegação entre abas, falha ao registrar status "lido" ou cálculo incorreto da ofensiva. |
| Responsável pela execução | Letícia (líder de Qualidade) |
| Auditoria | Letícia (líder de Qualidade) |
| Ambiente de execução | Local e branch sprint5 |
| Registro dos resultados | docs/sprints/sprint5.md |
| Esforço estimado | 5 h |

O Quadro 22 descreve o caso de teste CT05, que valida os requisitos R15 a R18 da Sprint 5. O teste, nos níveis de integração e de sistema, confere a navegação entre as abas da página de leitura, o registro diário de progresso, a marcação de livros como lidos e o cálculo das ofensivas pessoal e da comunidade. Ele é rejeitado se houver erro entre as abas, falha no registro do status ou cálculo incorreto da ofensiva.

### CT06

*Quadro 23 – Caso de Teste CT06: Insígnias, Recomendações por Tema e Notificações*

| Item | Descrição |
| ---- | --------- |
| Código do Teste | CT06 |
| Nome do Teste | Insígnias, Recomendações por Tema e Notificações |
| Requisitos Associados | R19, R20, R21 (parte de notificações) (Sprint 6) |
| Objetivo do Teste | Avaliar a atribuição de insígnias/conquistas, as sugestões do motor de recomendação por temas/tags e o envio de notificações do sistema (aprovações em comunidades, novos ciclos de metas). |
| Nível do Teste | Sistema |
| Tipo de Teste | Funcional e Não Funcional |
| Precondições | Histórico de leituras/avaliações no perfil e ações disparadoras de notificação disponíveis. |
| Critério de Aceito / Rejeitado | **Aceito:** O leitor recebe insígnias ao bater conquistas, visualiza recomendações alinhadas ao seu perfil e recebe alertas/notificações de aprovações e novos ciclos.<br>**Rejeitado:** Recomendações desconexas com o perfil, não concessão de insígnias devidas ou falha no envio de notificações. |
| Responsável pela execução | Letícia (líder de Qualidade) |
| Auditoria | Letícia (líder de Qualidade) |
| Ambiente de execução | Local e branch sprint6 |
| Registro dos resultados | docs/sprints/sprint6.md |
| Esforço estimado | 1,5 h |

O Quadro 23 descreve o caso de teste CT06, que cobre os requisitos R19, R20 e a parte de notificações do R21, da Sprint 6. Por envolver também o envio de notificações, é classificado como funcional e não funcional. São avaliadas a concessão de insígnias, a aderência das recomendações ao perfil do leitor e o envio de alertas de aprovações e de novos ciclos.

### CT07

*Quadro 24 – Caso de Teste CT07: Gestão Administrativa e Inicialização via Seed*

| Item | Descrição |
| ---- | --------- |
| Código do Teste | CT07 |
| Nome do Teste | Gestão Administrativa e Inicialização via Seed |
| Requisitos Associados | R02, R03 (Sprint 1 / Gestão Geral) |
| Objetivo do Teste | Validar a criação automática do perfil Administrador via seed/migration no banco zerado e testar os privilégios de editar, bloquear usuários. |
| Nível do Teste | Integração (requisições simuladas com django.test.Client, sem interface) |
| Tipo de Teste | Funcional e Não Funcional |
| Precondições | executando python manage.py migrate |
| Critério de Aceito / Rejeitado | **Aceito:** O admin realiza login com as credenciais padrão do sistema e consegue executar ações restritas (editar adicionar e remover usuários).<br>**Rejeitado:** Falha na geração do admin via seed ou ausência de permissões administrativas na interface. |
| Responsável pela execução | Letícia (líder de Qualidade) |
| Auditoria | Letícia (líder de Qualidade) |
| Ambiente de execução | Local e branch sprint7 |
| Registro dos resultados | docs/sprints/sprint7.md |
| Esforço estimado | 1 h |

O Quadro 24 descreve o caso de teste CT07, que retoma os requisitos R02 e R03 com foco na administração do sistema. O teste verifica se o comando de migração cria automaticamente o administrador padrão em um banco vazio e se esse perfil consegue executar as ações restritas de gestão de usuários. A rejeição ocorre se o administrador não for gerado ou se faltarem permissões administrativas na interface.
