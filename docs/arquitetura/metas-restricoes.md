# Metas e Restrições Arquiteturais

Resumo do documento *CoLecture: Arquitetura do Produto de Software*, **versão 1.3** (24/11/2026). [Baixar o PDF completo](../documentos/arquitetura-do-produto-de-software.pdf){ target="_blank" rel="noopener" }.

A fim de garantir que a solução consiga cumprir com os objetivos declarados no documento de visão de maneira satisfatória e eficiente, é necessário que seja construída com as metas arquiteturais a seguir especificadas:

## Metas Arquiteturais

● **Desempenho:** O servidor deve processar e enviar a resposta das páginas principais em até 0,8 segundo, sem considerar o tempo de recebimento pelo cliente. Esta meta baseia-se em diretrizes de usabilidade para manter o fluxo de pensamento do usuário ininterrupto (JOSEPH, 2026), e será verificada por meio de ferramentas de análise de rede no navegador e testes de carga básicos no ambiente local.  
● **Testabilidade:** as regras de negócio (como cálculo de ofensivas e de média de avaliações) devem poder ser testadas de forma unitária e isolada, conforme os objetivos do GQM do documento de visão. Por isso, essas regras ficam em métodos dos models e não nas views, o que permite testá-las sem uma requisição HTTP.  
● **Responsividade:** a interface deve se adaptar às seguintes faixas de largura de tela: dispositivos móveis (320 px a 767 px), tablets (768 px a 1023 px) e desktops (a partir de 1024 px). Os breakpoints de 768 px e 1024 px devem determinar as mudanças no layout, garantindo a adequada apresentação dos elementos em cada faixa.  
● **Segurança:** autenticação obrigatória para interação, senhas armazenadas com hash, proteção contra CSRF e XSS (recursos nativos do Django) e permissões por perfil.  
● **Manutenibilidade:** cada módulo é um app Django independente, com baixo acoplamento e sem dependências circulares.  

## Restrições Arquiteturais

As restrições arquiteturais visam padronizar o desenvolvimento do projeto, de forma a melhor orientar os desenvolvedores em relação às boas práticas e facilitar o entendimento mútuo durante o trabalho em conjunto. São elas:

● O back-end deve ser desenvolvido em Python, em conjunto com o framework Django.  
● O front-end será servido por templates do Django (HTML, CSS e JavaScript).  
● As requisições devem ser analisadas e validadas antes do processamento (por exemplo, com Django Forms), verificando se o formato é adequado.  
● O banco de dados inicial será o SQLite, pela simplicidade de configuração e por dispensar servidor de banco.  
● Os commits devem seguir o padrão Conventional Commits.  
● Os identificadores (variáveis, funções, classes e tabelas) devem ser escritos em inglês, e os comentários e a documentação em português. A padronização reduz o contraste de idiomas com as palavras reservadas do Python e facilita a compreensão imediata das regras de negócio.  

## Restrições Adicionais

O CoLecture é uma aplicação web executada em ambiente local e acessada por navegador, exigindo autenticação para interagir em fóruns e comunidades. As características de qualidade relevantes são:

● **Segurança:** autenticação obrigatória, senhas com hash, proteção contra CSRF e XSS e controle de acesso por perfil. Dados pessoais, como nome de usuário e senha, serão tratados conforme a Lei Geral de Proteção de Dados Pessoais, Lei nº 13.709/2018 (BRASIL, 2018).  
● **Portabilidade e responsividade:** interface com layout adaptável a diferentes tamanhos de tela.  
● **Usabilidade:** pelo menos 80% dos participantes dos testes de usabilidade devem conseguir concluir as principais tarefas do sistema sem auxílio de terceiros, incluindo cadastro, entrada em comunidades, registro de progresso de leitura e participação em fóruns.  

### Permissões por perfil de acesso

As permissões por perfil são apresentadas na Tabela 3.

*Tabela 3 – Permissões por perfil de acesso*

| Perfil | Permissões |
| ------ | ---------- |
| Visitante | Visualizar páginas públicas, cadastrar-se e entrar |
| Leitor | Tudo do visitante, além de criar e entrar em comunidades, registrar progresso, avaliar livros, cadastrar livros e participar de fóruns e metas coletivas e individuais |
| Moderador | Tudo do leitor, além de remover e editar conteúdo e gerenciar membros das comunidades que modera |
| Administrador | Tudo do moderador, além de gerenciar comunidades, usuários e livros (editar e aprovar livros e edições) pelo painel administrativo. |
