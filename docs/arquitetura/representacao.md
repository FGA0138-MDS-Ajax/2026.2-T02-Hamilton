# Representação Arquitetural

Resumo do documento *CoLecture: Arquitetura do Produto de Software* (Grupo Hamilton, 2026), **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/arquitetura-do-produto-de-software.pdf){ target="_blank" rel="noopener" }.


## Histórico de Revisões

| Data | Versão | Descrição | Autor(es) |
| :--: | :----: | --------- | --------- |
| 07/10/2026 | 1.0 | Versão inicial com o detalhamento arquitetural, escopo e bibliografias | Grupo Hamilton |
| 13/10/2026 | 1.1 | Reintroduzir a camada de serviços nos textos e nas figuras, e atualizar a meta de testabilidade | Ricieri |
| 23/11/2026 | 1.2 | Ajustes das ponderações feitas pelo professor | Arthur Miguel |
| 24/11/2026 | 1.3 | Correções de normas ABNT apontadas na inspeção (DEF-001, DEF-002, DEF-004 e DEF-005) | Ana Clara |

## Introdução

### Propósito

Este documento descreve a arquitetura do sistema CoLecture, desenvolvido pelo Grupo Hamilton na disciplina Métodos de Desenvolvimento de Software (MDS), no segundo semestre de 2026. Seu objetivo é oferecer uma visão geral das decisões arquiteturais, tecnologias e restrições do projeto a desenvolvedores, testadores e demais interessados, servindo de referência para a implementação e a manutenção do sistema.

### Escopo

O CoLecture é uma plataforma web de leitura social. Seu escopo inclui: cadastro e gerenciamento de usuários e livros; comunidades de leitura e fóruns de discussão; registro de progresso e sistema de ofensiva (dias consecutivos de leitura); metas individuais e coletivas; avaliações de livros; conquistas; e controle de conteúdo, com níveis de acesso distintos para visitantes, leitores, moderadores e administradores. O detalhamento completo encontra-se no documento [CoLecture: Visão do Produto e do Projeto](../visao/produto.md) (GRUPO HAMILTON, 2026).

### Glossário

A Tabela 1 reúne os termos específicos do domínio do CoLecture utilizados ao longo deste documento.

*Tabela 1 – Glossário*

| Termo | Definição |
| ----- | --------- |
| Comunidade | Conjunto de usuários que leem e discutem o mesmo livro ou tema. Termo adotado em substituição a "grupo", "sala" e "sala de leitura”. |
| Leitor | Usuário autenticado comum. |
| Moderador | Usuário com permissão para remover conteúdo e gerenciar as comunidades que modera. |
| Administrador | Usuário distinto do leitor, que gerencia comunidades, usuários e livros. |
| Visitante | Usuário não autenticado. |
| Ofensiva | Número de dias consecutivos em que o leitor registrou progresso de leitura. |
| Conquistas | Superação de desafios estabelecidos que liberam um ícone no perfil. |
| MTV | Model-Template-View, variação do MVC adotada pelo Django. |

## Representação Arquitetural

### Definições

O CoLecture adota o estilo monolítico em camadas, cliente-servidor (BASS; CLEMENTS; KAZMAN, 2021), no qual o framework Django organiza a aplicação segundo o padrão MTV (Model-Template-View), baseado conceitualmente no MVC (Model-View-Controller). No Django, o roteador de URLs (URLconf) cumpre parte do papel do controller, e a View concentra o tratamento das requisições (DJANGO SOFTWARE FOUNDATION, [s.d.]).

Os models representam os componentes do domínio (como livros e usuários) e definem e persistem os dados. As views recebem as requisições dos clientes, articulam a lógica necessária para atendê-las e produzem uma resposta, de modo semelhante ao controller do MVC. Os templates estruturam a interface gráfica e apresentam os dados ao usuário.

### Justificativa da escolha arquitetural

A arquitetura MTV (Model-Template-View) do Django, de base conceitual MVC, foi escolhida por quatro razões que se reforçam:

1. **Experiência da equipe:** os integrantes já conhecem Python e Django, o que reduz a curva de aprendizado e permite concentrar o esforço nas regras de negócio.
2. **Recursos nativos do Django:** o Django oferece, de forma nativa, recursos essenciais ao escopo definido na Seção 1.2, como autenticação, controle de permissões para leitores e moderadores, painel administrativo, proteção contra CSRF e um ORM que simplifica a persistência no SQLite.
3. **Separação em camadas:** permite aos oito integrantes trabalhar em paralelo na interface (templates), na lógica de requisição (views e forms) e nos dados e regras de negócio (models), reduzindo conflitos de integração.
4. **Aderência às metas da Seção 2.4.1:** a renderização no servidor e o uso do ORM contribuem para uma arquitetura simples e organizada, facilitando o desenvolvimento e a manutenção do sistema.

### Detalhamento

A arquitetura do CoLecture é instanciada com o MTV anteriormente mencionado e com seu motivo justificado nos tópicos anteriores e será trabalhada da seguinte forma:

● **Model:** responsável pela estrutura de dados, pela persistência e pelas regras de negócio do domínio, expressas como métodos (como a média de avaliações do livro, a contagem de dias consecutivos da ofensiva e o progresso de uma meta). Representa as entidades do domínio (Profile, Book, ReadingSession, BookReview, BookStatus, Community, Membership, Invitation, Forum, Message, Goal, GoalParticipation, AuditLog, Notification, Insignia e Award) e interage com o SQLite por meio do ORM do Django.  
● **Template:** responsável pela interface gráfica (HTML, CSS e JavaScript), a camada que o usuário vê. Exemplos: página de login, catálogo de livros, página de leitura (com abas de progresso) e página da comunidade.  
● **View:** recebe as requisições HTTP, valida a entrada (Django Forms), consulta ou altera os Models, que aplicam as regras de negócio, e renderiza o Template de resposta.  

A Figura 1 apresenta o fluxo de uma requisição: o navegador envia uma requisição HTTP; o roteador de URLs a encaminha à View; a View consulta ou altera dados via Model; e, por fim, renderiza um Template que retorna HTML ao navegador.

![Fluxo da arquitetura MTV](../img/arq-fig1-fluxo-mtv.png)

*Figura 1: Fluxo da arquitetura MTV. Fonte: Elaborado pelos autores (2026).*

### Elementos do estilo arquitetural

A Tabela 2 mostra os elementos do estilo arquitetural para o CoLecture, com suas responsabilidades, interfaces e regras de uso.

*Tabela 2 – Elementos do estilo arquitetural MTV no CoLecture*

| Elemento | Responsabilidade | Entrada → Saída | Regras de uso |
| -------- | ---------------- | --------------- | ------------- |
| Navegador | Interface com o usuário; envia requisições e exibe HTML | Ações do usuário → requisição HTTP | Suporte a layout adaptativo. |
| URLs (`urls.py`) | Mapear rotas para views | URL e método HTTP → view | Toda rota exposta deve estar mapeada; rotas protegidas exigem login |
| View (`views.py`) | Validar a requisição, acionar os models e escolher o template | HttpRequest → HttpResponse | Não escreve SQL diretamente (usa o ORM); mantém as regras de negócio nos métodos dos models; valida entradas com Django Forms |
| Model (`models.py`) | Definir entidades do domínio (Profile, Book, ReadingSession, BookReview, BookStatus, Community, Membership, Invitation, Forum, Message, Goal, GoalParticipation, AuditLog, Notification, Insignia e Award), suas regras de negócio e a persistência | Objetos Python ↔ registros no SQLite | Alterações de esquema somente por migrations; regras de negócio como métodos testáveis sem requisição HTTP |
| Template | Apresentar dados em HTML, CSS e JavaScript (login, catálogo, leitura, comunidades) | Contexto da view → HTML | Sem regra de negócio; apenas lógica de exibição |
| Banco de dados (SQLite) | Armazenamento persistente | Consultas do ORM → dados | Acesso apenas via ORM |

!!! note
    Os termos "Template (Visão)" e "View (Controle)" são analogias ao MVC e devem ser entendidos como aproximações.
