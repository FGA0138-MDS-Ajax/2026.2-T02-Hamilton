# Declaração de Escopo do Projeto

Resumo do documento *CoLecture: Visão do Produto e do Projeto*, **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/visao-do-produto-e-do-projeto.pdf){ target="_blank" rel="noopener" }.

## Backlog do produto

O backlog do produto foi organizado a partir de diferentes perfis de acesso e sua classificação de prioridade utilizando as classes Must, Should e Could (MARTINS, 2023), e foram definidos quais funcionalidades são essenciais e quais podem ser desenvolvidas com menos prioridade.

### Classificação dos requisitos

● **Must:** representa os requisitos obrigatórios, inegociáveis e que são essenciais para o funcionamento geral da plataforma e, por essa razão devem ser priorizados acima de qualquer outra funcionalidade.  
● **Should:** representa requisitos desejáveis que são importantes para complementar o projeto e aprimorar a experiência do usuário. Embora sua ausência não impeça o funcionamento geral do sistema, as funcionalidades de prioridade Should permanecem sendo de grande importância para o projeto.  
● **Could:** representa requisitos de menor prioridade, são funcionalidades que podem ser implementadas caso haja prazo suficiente após a implementação das funcionalidades de prioridade Must e Should. Esses requisitos não são a prioridade mas podem ser melhorias significativas.  

O levantamento dos requisitos foi obtido por meio de brainstorm entre os integrantes da equipe levando em consideração as necessidades do usuário e requisitos funcionais e não-funcionais e seus diferentes cenários. As escolhas dessas funcionalidades permitem identificar informações a respeito dos livros, gerenciamento de comunidades e metas de leitura e também seu progresso e conquistas.

## Perfis

Para melhor organização e segurança do sistema foram definidos perfis que representam a hierarquia de acesso ao sistema dividida nos papéis (Cliente, moderador e administrador) cada um com seu nível de autoridade dentro do sistema. Na tabela perfis de acesso estão apresentadas as características e permissões de cada perfil.

*Quadro 9 – Perfis de acesso*

| # | Nome do perfil | Características do perfil | Permissões de acesso |
| - | -------------- | ------------------------- | -------------------- |
| 1 | Cliente (Leitor) | Usuário autenticado | Criar/excluir comunidades, registrar livros inexistentes, sugerir edições, interagir no fórum, avaliar, registrar progresso |
| 2 | Moderador (papel do cliente) | Criador ou promovido em uma comunidade | Gerenciar membro, metas e fórum da comunidade |
| 3 | Administrador | Gestor do site | Gerenciar comunidades (criar, apagar etc.), editar usuários, editar livros |

## Cenários

*Quadro 10 – Cenários funcionais*

| Numeração do cenário | Nome do cenário | Sprints |
| :------------------: | --------------- | :-----: |
| C01 | Cadastro, login e perfil | Sprint 1 |
| C02 | Admin editar usuários | Sprint 1 |
| C03 | Registro de livro | Sprint 2 |
| C04 | Avaliação de livros | Sprint 2 |
| C05 | Criação de comunidade | Sprint 3 |
| C06 | Gerenciamento da comunidade | Sprint 3 |
| C07 | Criação de meta de leitura com capítulos | Sprint 4 |
| C08 | Perfil com tags e livros lidos | Sprint 5 |
| C09 | Fórum da comunidade por ciclo | Sprint 4 |
| C10 | Registro de progresso diário e livro já lido | Sprint 5 |
| C11 | Ofensiva pessoal | Sprint 5 |
| C12 | Insígnias de comunidade | Sprint 6 |
| C13 | Recomendação por temas | Sprint 6 |
| C14 | Notificações e logs do sistema | Sprint 6 |
| C15 | Validação de qualidade e documentação | Sprint 6 |
| C16 | Encerramento, ajustes finais | Sprint 7 |

## Tabela de Backlog do produto

*Quadro 11 – Backlog do produto*

| Numeração (Cenário / requisito) | Sprint | Nome do requisito | Tipo de requisito (Funcional / não funcional) | Priorização do requisito: Must, Should, Could | Descrição sucinta do requisito | User stories (U.S.) associadas |
| :-----------------------------: | :----: | ----------------- | :-------------------------------------------: | :-------------------------------------------: | ------------------------------ | ------------------------------ |
| C01/R01 | 1 | Cadastro e login | Funcional | Must | Cadastro, login, logout, editar perfil | US01- Eu como Cliente (leitor), desejo cadastrar meu perfil, fazer login/logout para acessar a plataforma e gerenciar minhas informações pessoais. |
| C02/R02 | 1 | Admin editar usuários | Funcional | Must | Editar, adicionar e excluir usuários | US02- Eu como Administrador, desejo adicionar, editar, excluir usuários no sistema, para gerenciar as contas cadastradas e manter a integridade da base de usuários. |
| C02/R03 | 1 | Admin inicial via seed | Não funcional | Must | Criar admin padrão via migration/seed, já que o banco inicia vazio | US03- Eu como Administrador, desejo que exista um usuário administrador inicial criado automaticamente para conseguir acessar e administrar a plataforma mesmo quando o banco iniciar vazio |
| C01/R04 | 1 | Página de login | Funcional | Must | Existir página de login, cadastro e edição de perfil | US04- Eu como Cliente (Leitor), desejo navegar pelas páginas de login, cadastro e edição de perfil, para acesso e atualização de informações da minha conta. |
| C03/R05 | 2 | Registrar livro inexistente | Funcional | Must | Formulário de livro | US05- Eu como Cliente (Leitor), desejo registrar um livro que ainda não exista no catálogo por meio de um formulário, para ampliar a biblioteca de livros disponíveis na plataforma. |
| C03/R06 | 2 | Pesquisar e filtrar catálogo | Funcional | Must | Busca por título, autor, tema, tag | US06- Eu como Cliente (Leitor), desejo pesquisar e filtrar livros do catálogo por título, autor, tema ou tag, para encontrar rapidamente obras alinhadas ao que quero ler. |
| C04/R07 | 2 | Avaliar livros | Funcional | Should | Nota 1-5, resenha, média | US07- Eu como Cliente (Leitor), desejo avaliar livros com notas de 1 a 5, escrever resenhas e visualizar a média das avaliações, para compartilhar minha opinião e consultar a opinião de outros leitores antes de escolher uma obra para leitura. |
| C03 e C04/R08 | 2 | Página de registro de livros e avaliação | Funcional | Must | Existir a página de registro de livros, avaliação e pesquisa. | US08- Eu como Cliente (Leitor), desejo utilizar páginas de registro de livros, avaliação e pesquisa, para consultar o catálogo, registrar obras e avaliar leituras de forma intuitiva. |
| C05 e C06/R09 | 3 | Manter comunidade | Funcional | Must | Nome, descrição, criador moderador, e moderadores poderão excluir/arquivar a comunidade, aprovar membros, remover membros, promover moderador. Comunidade fechada ou aberta se for fechada precisa de aprovação | US09- Eu como Cliente (Leitor), ou Moderador, desejo criar, gerenciar e excluir/arquivar comunidades, além de aprovar/remover membros e promover moderadores, para organizar espaços de leitura com regras para o grupo. |
| C05/R10 | 3 | Página de Comunidade | Funcional | Must | Página web com o R09 | US10- Eu como Cliente (Leitor), ou Moderador, desejo acessar a página da comunidade com suas informações, para participar das atividades coletivas e administrar a comunidade conforme meu papel. |
| C07/R11 | 4 | Criar meta de leitura com capítulos e data | Funcional | Must | Livro, data limite, fórum automático | US11- Eu como Cliente (leitor) ou Moderador, desejo criar uma meta de leitura com livro, data limite e fórum vinculado automaticamente, para estruturar o ritmo de leitura do grupo ao longo do ciclo. |
| C09/R12 | 4 | Manter fórum | Funcional | Must | Criar fórum novo, arquivar fórum antigo se existir, vinculado ao ciclo. Uma comunidade tem um ou mais fóruns, um fórum geral relacionado a comunidade e um fórum relacionado a uma meta. | US12- Eu como Cliente (Leitor), ou Moderador, desejo participar e gerenciar fóruns vinculados aos ciclos ou à comunidade (criando novos fóruns e arquivando os antigos quando necessário), para debater o livro e manter as discussões organizadas. |
| C07/R13 | 4 | Visualizar metas ativas/encerradas | Funcional | Must | Listar progresso, data, status | US13- Eu como Cliente (Leitor), desejo visualizar metas de leitura ativas e encerradas com progresso, prazos e status, para acompanhar o andamento das metas e meu histórico. |
| C07/R14 | 4 | Moderar fórum | Funcional | Should | Editar, excluir mensagens, trancar (silenciar chat) | US14- Eu como Moderador, desejo editar ou excluir mensagens e trancar (silenciar o fórum), para manter o ambiente de discussão respeitoso e dentro das regras da comunidade. |
| C08 e C10/R15 | 5 | Registrar livro como lido | Funcional | Must | Status lido data, páginas/percentual | US15- Eu como Cliente (Leitor), desejo marcar um livro como lido informando data e páginas ou percentual concluído, para registrar oficialmente as leituras finalizadas no meu histórico. |
| C10/R16 | 5 | Registrar progresso diário | Funcional | Must | Sessão do dia, páginas/% acumulado e tempo gasto estimado | US16- Eu como Cliente (Leitor), desejo registrar meu progresso diário de leitura (sessão do dia, páginas ou percentual acumulado e tempo estimado), para acompanhar minha evolução contínua e contribuir com os objetivos. |
| C11/R17 | 5 | Ofensivas | Funcional | Should | Dias consecutivos, calendário, notificações. | US17- Eu como Cliente (Leitor), desejo acompanhar minha ofensiva de dias consecutivos de leitura, visualizar um calendário e receber notificações relacionada à frequência, para manter a constância e evitar o abandono do hábito. |
| C10/R18 | 5 | Página | Funcional | Must | Abas distintas: registrar leitura, e botão de registrar na aba de perfil ou sidebar | US18- Eu como Cliente (Leitor), desejo acessar abas distintas para registrar leitura e um atalho de registro no perfil ou na sidebar, para lançar meu progresso de forma rápida em qualquer momento de uso. |
| C12/R19 | 6 | Insígnias | Funcional | Could | Conquistas automáticas | US19- Eu como Cliente (Leitor), desejo receber insígnias automaticamente ao cumprir marcos ou desafios de leitura, para ter minhas conquistas reconhecidas e me motivar a continuar. |
| C13/R20 | 6 | Recomendações por tema | Funcional | Must | Baseada em tags, lidos, avaliações | US20- Eu como Cliente (Leitor), desejo receber recomendações de livros com base nas minhas tags, livros já lidos e avaliações, para descobrir novas leituras compatíveis com o meu perfil. |
| C14/R21 | 6 | Notificações e logs | Não funcional | Should | Notificar aprovações, novos ciclos, logs de ações | US21- Eu como Cliente (Leitor) ou Administrador, desejo receber notificações relevantes (como aprovações e novos ciclos) e contar com registros de logs de ações, para acompanhar eventos importantes e garantir rastreabilidade no sistema. |
| C15/R22 | 6 | Teste e documentação | Não funcional | Must | Roteiro de testes, cobertura, manual | US22- Eu como Analista de Qualidade, desejo contar com roteiro de testes, cobertura adequada e documentação/manual do sistema, para validar a qualidade de software entregue e facilitar seu uso e manutenção. |
| C16/R23 | 7 | Ajustes finais e apresentação | Não funcional | Must | Correções | US23- Eu como Equipe do Projeto, desejo realizar as correções pós-inspeção, melhorias de responsividade e consolidação dos testes/CI, para garantir a estabilidade do sistema e o sucesso da apresentação final. |

## Critérios de Pronto

Para padronizar o que se espera dos itens do backlog antes e depois do desenvolvimento, a equipe definiu a Definição de Preparado (*Definition of Ready* – DoR) e a Definição de Pronto (*Definition of Done* – DoD), da seguinte forma.

### Um requisito só entra no planejamento de uma sprint se:

1. Possui prioridade definida (Must, Should ou Could);
2. Possui critérios de aceitação claros e verificáveis;
3. Tem dependências com outros requisitos identificadas e resolvidas ou planejadas;
4. Foi estimado e cabe no tempo da sprint (7 dias);
5. Foi compreendido pela equipe e validado pelo Dono do Produto.

### Um requisito só é considerado concluído se:

1. O código foi implementado e atende aos critérios de aceitação da user story, respeitando a meta mínima de conclusão de 70% por Sprint e 90% ao fim da Sprint 6;
2. Os testes unitários das regras de negócio foram escritos e executam com taxa de 100% de aprovação;
3. Todos os casos de teste correspondentes do Roteiro de Testes (Seção 6.2) foram executados e aprovados, assegurando 100% de cobertura sobre os requisitos implementados;
4. O código passou por revisão (*pull request*) de pelo menos dois outros integrantes;
5. Os commits seguem o padrão *Conventional Commits* e o código foi integrado à branch `sprintN` sem conflitos;
6. Nenhum defeito crítico permanece em aberto e a densidade de defeitos respeita o limite máximo de 0,2 (até 20% dos testes da funcionalidade com falha);
7. A documentação afetada (README e documentos de Visão e Arquitetura) foi atualizada;
8. O Dono do Produto validou a entrega na reunião de revisão da sprint.
