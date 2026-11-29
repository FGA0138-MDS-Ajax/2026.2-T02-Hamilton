# Visão do Produto

Resumo do documento *CoLecture: Visão do Produto e do Projeto* (Grupo Hamilton, 2026), **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/visao-do-produto-e-do-projeto.pdf){ target="_blank" rel="noopener" }.

## Problema

De acordo com a Rádio Senado (ABREU, 2026), foi constatado pela pesquisa Panorama do Consumo de Livros que 18% dos brasileiros acima de 18 anos compraram pelo menos um livro, seja físico ou virtual, no ano de 2025. Isso representa um aumento de 2 pontos percentuais em relação ao ano anterior, com um acréscimo de 3 milhões de novos leitores. Embora para a Comissão de Educação a baixa proficiência em leitura dos brasileiros ainda seja alarmante, esse aumento indica a existência de um público interessado no consumo de livros, mesmo em meio às constantes distrações presentes na era digital (redes sociais, plataformas de streaming, etc).

Nesse contexto, é válido pensar em formas de auxiliar pessoas interessadas em desenvolver e manter o hábito da leitura. Apesar de já existirem tecnologias que permitem o acompanhamento do progresso da leitura de livros e cronometrar o tempo dedicado à tarefa, essas funcionalidades estão predominantemente relacionadas ao progresso individual do usuário.

De acordo com Zhou et al. (2023), na pesquisa *“The promise of using study-together groups to promote engagement and performance in online courses: Experimental evidence on academic and non-cognitive outcomes”*, alunos que participam de grupos de estudo apresentam um maior senso de pertencimento e melhoria no desempenho acadêmico em contraste com os que estudam desacompanhados. Dessa forma, é notável que as atividades efetuadas coletivamente incentivam uma melhor manutenção dos hábitos, o que pode ser igualmente aplicado no contexto da leitura.

Apesar do interesse pela leitura de um indivíduo ser um ponto crucial para a construção do hábito, sua manutenção depende de diversos fatores como rotina, ambiente, motivação e, principalmente, da forma como o progresso é acompanhado. O usuário pode apresentar dificuldades em definir e cumprir horários consistentemente, avaliar sua evolução e manter-se envolvido com a leitura ao longo do tempo. Além disso, a ausência de um ambiente social que permita uma interação constante e significativa com outros leitores pode limitar oportunidades de compartilhamento e incentivo mútuo cruciais para o novo leitor.

![Diagrama de Ishikawa descrevendo o problema](../img/visao-fig1-ishikawa.png)

*Figura 1 - Diagrama Ishikawa (Espinha de Peixe) descrevendo o problema. Fonte: Elaborado pelos autores (2026).*

As causas raízes foram agrupadas em seis categorias, adaptadas do modelo clássico de Ishikawa ao contexto da leitura:

| Categoria | Causas |
| --------- | ------ |
| Ambiente | Iluminação inadequada e ruído |
| Leitor | Fadiga e dificuldades de compreensão |
| Método | Rotina mal estruturada, foco excessivo em métricas e metas irrealistas |
| Dispositivos e Estímulos | Distrações digitais (redes sociais e vídeos curtos) e pouco envolvimento social |
| Acompanhamento | Feedback insuficiente e falta de planejamento |
| Motivação | Baixo engajamento, temas difíceis ou incompatíveis e perspectiva negativa sobre a leitura |

Fatores como dificuldade de compreensão ou condições ambientais não podem ser diretamente intervenidos por uma solução de software. Outros, porém, podem ser otimizados por meio de uma aplicação: o planejamento da rotina, o acompanhamento do progresso, o fornecimento de feedback e, especialmente, o fornecimento de mecanismos de interação social que aproximem os leitores para impulsionar o desenvolvimento e manutenção mútuos de seus hábitos de leitura.

## Solução proposta

Diante das dificuldades e possibilidades identificadas, o software proposto consiste em uma solução com foco no incentivo e manutenção do hábito da leitura individual e coletiva, combinados com mecanismos de interação social. A solução deverá permitir que o usuário encontre títulos e comunidades relacionadas aos seus gostos e objetivos pessoais, registre e acompanhe seu progresso de leitura e participe de espaços dedicados ao contato e participação em atividades com outros leitores.

Entre suas principais funcionalidades, estão a apresentação e descoberta de livros por meio de um sistema de recomendação que leva em consideração os interesses do usuário, o registro e acompanhamento de seu progresso individual e coletivo (por comunidade) através de um mecanismo de “ofensiva” periódica (sequência de dias seguidos em que a pessoa manteve o hábito de leitura), além de ferramentas de interação social, como fóruns e espaços de discussão relacionados às leituras. Assim, a solução não apenas permite que o usuário registre sua atividade, mas também busca fornecer estímulos para a continuidade da prática.

*Quadro 1 - Associação problema/capacidade/efeito da solução:*

| Problema identificado | Capacidade do Software | Efeito pretendido |
| --------------------- | ---------------------- | ----------------- |
| Má organização | Metas de leitura | Auxiliar o leitor a orientar sua rotina. |
| Pouco envolvimento social | Comunidades, fóruns e objetivos coletivos | Aproximar leitores e estimular a participação. |
| Feedback insuficiente | Acompanhamento e retorno de progresso | Tornar a evolução mais perceptível. |
| Baixo engajamento/Temas incompatíveis | Descoberta de títulos e comunidades | Manter o usuário envolvido e interessado na prática da leitura. |
| Falta de constância | Sistema de ofensiva | Incentivar o hábito diário e manter a regularidade na leitura. |
| Desmotivação | Insígnias | Recompensar conquistas e estimular superação de desafios. |
| Esquecimento/Distração do dia a dia | Notificações | Lembrar o usuário de fazer a leitura para manter seu hábito constante. |

## Posição do produto

*Quadro 2: Declaração de posição do produto.*

| Elemento | Definição |
| -------- | --------- |
| **Para:** | Pessoas interessadas em desenvolver e/ou manter o hábito da leitura. |
| **Necessidade:** | Estabelecer e acompanhar metas de leitura, descobrir livros alinhados com seus interesses, interagir com outros leitores e obter estímulos contínuos como recompensas, constância e lembretes, para manter a continuidade do hábito ativo, inclusive por meio de objetivos colaborativos. |
| **O CoLecture:** | É uma aplicação WEB responsiva voltada para o desenvolvimento e manutenção do hábito da leitura. |
| **Que:** | Permite registrar e acompanhar o progresso individual e coletivo dos leitores, descobrir livros e comunidades de interesse e participar de objetivos compartilhados e manter a constância da prática por meio de sistemas de ofensivas, insígnias e notificações de acompanhamento. |
| **Ao contrário:** | De ferramentas isoladas como planilhas, registros pessoais ou plataformas que concentram as metas e o acompanhamento do progresso no usuário individual |
| **Nosso produto:** | Realiza a integração entre acompanhamento individual, sistema de recompensa, objetivos coletivos e interação social em um só ambiente, permitindo que o progresso de cada usuário contribua para os objetivos da comunidade. |

**Público-alvo:** pessoas interessadas em desenvolver e/ou manter o hábito de leitura, porém apresentam dificuldades relacionadas à organização da prática, definição de metas, acompanhamento do progresso, manutenção do engajamento e interação participativa com outros leitores:

a) *Interesse em leitura:* o indivíduo já possui algum interesse na prática, seja por gosto pessoal ou devido a fatores externos (como escola);  
b) *Dificuldade em desenvolver e manter a prática:* frequentemente apresentam dificuldades relacionadas a consistência, motivação e organização;  
c) *Interesse em objetivos e progresso:* demonstram gostar de completar metas e receber feedback;  
d) *Afinidade com interação social online:* dão valor a discussões com outros sobre interesses similares e participar em dinâmicas em grupo;  
e) *Compatibilidade com trabalho em equipe:* sentem-se motivadas a executar uma tarefa com outros membros de uma equipe.  

**Diferencial:** com base na investigação das plataformas existentes, como Goodreads (AMAZON, 2026), Storygraph (STORYGRAPH LTD, 2026), Literal (LITERAL..., 2024) e Fable (SCRIBD, INC., 2026), foi constatado que mecanismos de acompanhamento individual, recomendação de temas, avaliação e interação social são recursos presentes na maioria dos competidores. Portanto, a existência de tais mecanismos por si só não poderá configurar o diferencial da nossa solução. A distinção proposta seria a ênfase em objetivos de leitura coletivos e a relação próxima entre o progresso coletivo e o individual.

### Com e sem a solução

*Quadro 3 - Comparação do desenvolvimento e manutenção do hábito da leitura com e sem a solução proposta.*

| Com a solução proposta | Sem a solução proposta |
| ---------------------- | ---------------------- |
| Objetivos individuais e coletivos estão integrados na experiência de leitura | Pode ser necessário estabelecer objetivos manualmente |
| Progresso é registrado manualmente e apresentado automaticamente dentro da plataforma | Progresso pode ser acompanhado em planilhas manualmente |
| Objetivos compartilhados em comunidade oferecem uma estrutura e acompanhamento em comum | Coordenação com amigos/pares é informal |
| Comunidades são organizadas em torno de interesses | Encontrar outros leitores compatíveis pode ser difícil |
| Interação social e progresso coletivo fornece estímulo adicional e contínuo | Motivação depende da iniciativa do próprio indivíduo |
| A leitura se torna uma atividade compartilhada | A leitura pode ser isolada |

## Objetivos do Produto

**Principal:** apoiar o desenvolvimento e a manutenção do hábito de leitura através de mecanismos de acompanhamento individual, interação social e estabelecimento de objetivos coletivos. A proposta busca atuar sobre dificuldades relacionadas à organização e à continuidade da prática, permitindo que o usuário acompanhe sua evolução e, simultaneamente, participe de uma comunidade na qual possa compartilhar experiências e objetivos com outros leitores.

**Secundários:**

a) Permitir o estabelecimento e o acompanhamento das metas de leitura individuais e coletivas;  
b) Fornecer ferramentas de controle do progresso individual e coletivo dos usuários;  
c) Facilitar a interação entre leitores de interesses semelhantes;  
d) Oferecer mecanismos de descoberta de títulos e comunidades alinhados aos interesses dos usuários; e  
e) Prover estímulos sociais que favoreçam a continuidade da prática da leitura.  

## Tecnologias a Serem Utilizadas

*Quadro 4: Stack do projeto*

| Tecnologia | Finalidade | Justificativa da decisão |
| ---------- | ---------- | ------------------------ |
| Python | Linguagem principal do back-end | Familiaridade da equipe e integração com o framework escolhido |
| Django | Desenvolvimento do back-end e estrutura da aplicação web | Fornece uma estrutura integrada para desenvolvimento web, reduzindo a necessidade de implementar manualmente recursos comuns da aplicação tais como painel administrativo. |
| JavaScript | Desenvolvimento da interface gráfica e comportamentos do front-end | Familiaridade dos integrantes responsáveis pelo front-end e adequação ao desenvolvimento de interfaces web interativas |
| HTML/CSS | Estrutura e apresentação da interface | Tecnologias fundamentais para a construção da interface web responsiva |
| SQL | Manipulação e consulta de dados por meio do ORM do Django | Conhecimento prévio do integrante responsável e necessidade de persistência e consulta dos dados da aplicação |
| SQLite | Persistência dos dados | Compatibilidade com o framework |
