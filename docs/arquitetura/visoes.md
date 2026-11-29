# Visões da Arquitetura

Resumo do documento *CoLecture: Arquitetura do Produto de Software*, **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/arquitetura-do-produto-de-software.pdf){ target="_blank" rel="noopener" }.

Esta seção apresenta a arquitetura segundo quatro visões: de uso, de organização lógica, estrutural e de implantação. A descrição por múltiplas visões complementares permite mostrar o sistema sob diferentes perspectivas, já que nenhuma visão isolada representa toda a arquitetura (SOMMERVILLE, 2018).

## Visão de uso

O CoLecture permite que leitores criem e participem de comunidades de leitura, registrem seu progresso diário, interajam em fóruns, avaliem livros, cadastrem obras ainda ausentes do catálogo (livros recentes ou pouco conhecidos) e recebam recomendações baseadas em seus temas preferidos. Moderadores acompanham os fóruns e removem conteúdo inadequado. O diagrama de caso de uso da plataforma é apresentado na Figura 2.

![Diagrama de caso de uso da plataforma](../img/arq-fig2-casos-de-uso.png)

*Figura 2: Diagrama de caso de uso da plataforma. Fonte: Elaborado pelos autores (2026).*

A Figura 2 apresenta três atores:

- **Leitor:** pode cadastrar-se e entrar, criar comunidades, entrar em comunidades (o que inclui a busca de comunidades), registrar o progresso diário, definir metas de leitura, consultar sua ofensiva e suas conquistas, receber recomendações (o que inclui a escolha de temas), avaliar livros (o que inclui a busca de livros), cadastrar livros novos e enviar mensagens no fórum. A relação «extend» entre Cadastrar livro novo e Buscar livro indica que o cadastro é um comportamento opcional, acionado quando a obra procurada não existe no catálogo.
- **Moderador:** é uma especialização do Leitor: herda todos os seus casos de uso e acrescenta Moderar fórum, que pode ser estendido por Remover conteúdo, e Gerenciar comunidade.
- **Administrador:** gerencia usuários, comunidades e livros e suas edições.

Três características do projeto influenciaram a escolha do MTV/Django:
1. O sistema é orientado a páginas e formulários (cadastro, avaliação, fórum), o que combina com a renderização no servidor;
2. Há perfis distintos (leitor, moderador de comunidade e administrador), atendidos pela autenticação e pelas permissões nativas do Django e pelo papel de cada membro na comunidade;
3. A equipe de oito integrantes já conhece Python e Django.

A funcionalidade mais complexa é o registro do progresso diário, que envolve validação, atualização da ofensiva, das metas e das conquistas. O diagrama de atividades é apresentado na Figura 3.

![Diagrama de atividades](../img/arq-fig3-atividades.png)

*Figura 3: Diagrama de atividades. Fonte: Elaborado pelos autores (2026).*

O fluxo da Figura 3 começa quando o leitor informa o livro e as páginas lidas. Se os dados forem inválidos, o leitor volta ao passo inicial; se forem válidos, o progresso é salvo. Em seguida, o sistema verifica se já houve registro no mesmo dia: se não, o sistema verifica se há registro de ofensiva no dia anterior e incrementa a ofensiva caso positivo; se sim, ela é apenas mantida, o que impede que vários registros no mesmo dia inflem a contagem. Depois, as metas individuais e da comunidade são atualizadas e, se alguma meta ou conquista for atingida, a conquista é registrada e o usuário é notificado. O fluxo termina com a exibição do progresso atualizado.

## Visão de organização lógica

Ao acessar o aplicativo, o usuário será direcionado para a página inicial, onde será possível acessar as comunidades de leitura de que participa, usar um mecanismo de busca para procurar comunidades já existentes no CoLecture, acessar a sua própria conta e as configurações do aplicativo, e criar uma nova comunidade ou entrar em uma já existente. O objetivo é oferecer fácil acesso às funcionalidades de comunidades e a configurações rápidas da conta.

Ao entrar em uma comunidade (nova ou já existente), haverá um fórum de mensagens para interagir com outras pessoas e as informações da comunidade (nome, data de criação, moderadores, livro ou tema atual e participantes), de modo que as novas mensagens fiquem visíveis logo ao entrar e a troca de opiniões comece imediatamente. A busca cobre livros e comunidades públicas. Os status são só **Quero ler**, **Lendo** e **Lido**. O próprio usuário poderá alterar essas informações em seu perfil. O perfil não tem foto nem livro favorito. O propósito é permitir que os usuários encontrem pessoas com gostos parecidos e se aproximem por meio de comunidades de interesse em comum. A Figura 4 apresenta o diagrama dos pacotes do sistema.

![Pacotes do sistema CoLecture](../img/arq-fig4-modulos.png)

*Figura 4: Pacotes do sistema CoLecture (MTV/Django). Fonte: Elaborado pelos autores (2026).*

Para sustentar esse fluxo, o sistema organiza-se nos seguintes módulos lógicos (pacotes UML):
- **accounts:** Gerencia a autenticação e os dados de perfil (`User` e `Profile`).
- **books:** Centraliza o catálogo de obras, avaliações e sessões de leitura.
- **communities:** Lida com a criação e gestão de comunidades de leitura e as associações dos usuários.
- **forums:** Gerencia as interações e mensagens.
- **goals:** Responsável pelo acompanhamento de metas.
- **rewards:** Administra a gamificação, conquistas e insígnias.
- **notifications** e **logs:** Módulos utilitários para avisos assíncronos e auditoria.

## Visão estrutural

A estrutura do CoLecture segue a organização de um projeto Django: cada módulo da Seção 2.5.2 é um app independente, com seus próprios models, views, templates e testes:

- A classe `DjangoUser` (também referida como `User`) ocupa a posição central: cada usuário possui exatamente um `Profile` (relação 1 para 1) e pode estar associado a várias avaliações (`BookReview`), status de leitura (`BookStatus`), registros de leitura (`ReadingSession`), notificações (`Notification`), conquistas (`Award`), participações em comunidades (`Membership`), metas (`Goal`), comunidades (por meio do `Membership` ou diretamente caso seja criador), registros de auditoria (`AuditLog`) e mensagens (`Message`), todas relações de 1 para muitos.
- O livro (`Book`) possui atributos que o descrevem — como gênero, quantidade de páginas e autor —, é avaliado (`BookReview`) e associado a usuários que o marquem como "lido", "lendo" ou "quero ler" (`BookStatus`), além de sessões de leitura (`ReadingSession`) em relações de 1 para muitos.
- A comunidade (`Community`) reúne usuários por meio do modelo de filiação (`Membership`), cujos atributos cargo (`role`) e status definem se o membro é leitor ou moderador e se a participação está ativa atualmente. Uma comunidade possui também convites (`Invitation`) e metas de leitura (`Goal`).
- Cada meta coletiva (`Goal`) possui o seu fórum (`Forum`), que contém as mensagens (`Message`) enviadas pelos usuários elegíveis, além de participações (`GoalParticipation`). Metas individuais relacionam-se diretamente ao perfil (`Profile`).
- O método herdado da classe `Model` nativa do Django, `clean`, enfatiza as regras de negócio, impedindo a inserção de dados incorretos ou mal formados.
- Além da visão de classes, o sistema apoia-se em uma arquitetura de serviços e componentes que detalha o fluxo de execução e a infraestrutura tecnológica: comunicação entre a interface (HTML/CSS/JS), o roteamento HTTP (`urls.py`, `views.py`), os serviços de negócio (leitura e recomendação, auditoria e notificações, metas e gamificação, comunidades e fórum), processamento assíncrono (Celery Beat e Worker), persistência via ORM do Django e infraestrutura (Redis e SQLite/PostgreSQL).

![Diagrama UML](../img/arq-fig5-uml.png)

*Figura 5: Diagrama UML geral do sistema. Fonte: Elaborado pelos autores (2026).*

## Visão de implantação

O CoLecture será executado **apenas em ambiente local**, na máquina de cada integrante do grupo, sem hospedagem em provedor externo. O código-fonte é versionado no GitHub e obtido por `git clone` e `git pull`. Em cada máquina, a aplicação roda em um ambiente virtual Python (`venv`), com as dependências instaladas a partir do arquivo `requirements.txt`, e é iniciada pelo servidor de desenvolvimento do Django (`python manage.py runserver`).

O banco de dados é um arquivo SQLite (`db.sqlite3`) criado localmente pelo comando `migrate`, não versionado, o que dispensa a instalação de um servidor de banco. O acesso se dá pelo navegador em `http://127.0.0.1:8000`.

Para demonstrar e validar o compartilhamento de grupos, mensagens e progresso exigido pelo escopo social da plataforma, a interação será simulada no ambiente local por meio do acesso simultâneo de múltiplas sessões no navegador (utilizando perfis ou abas anônimas) a interagir com a mesma instância do banco de dados. Essa escolha atende ao escopo da disciplina, pela simplicidade de configuração e pela independência de infraestrutura, e mantém a arquitetura compatível com uma futura implantação em servidor (Gunicorn, Nginx e PostgreSQL), caso o produto fosse levado ao mercado.

![Diagrama de implantação](../img/arq-fig6-implantacao.png)

*Figura 6: Diagrama de implantação. Fonte: Elaborado pelos autores (2026).*
