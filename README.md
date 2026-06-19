# Vote Bem — Projeto Original 2017

Projeto desenvolvido originalmente em **2017** com o objetivo de criar uma plataforma web de conscientização política, reunindo informações sobre candidatos, partidos, notícias, agenda, galeria, quiz e projetos de lei.

Esta versão representa o projeto em sua estrutura original, preservando o contexto acadêmico/social da época e a base técnica utilizada no desenvolvimento inicial.

---

## Sobre o projeto

O **Vote Bem** nasceu como uma iniciativa voltada à educação política e ao incentivo do voto consciente. A proposta era facilitar o acesso a informações públicas e apresentar conteúdos de forma organizada para que os usuários pudessem conhecer melhor candidatos, partidos e temas relacionados ao processo eleitoral.

Mesmo tendo sido desenvolvido em 2017, o projeto já contava com uma estrutura ampla para a época, incluindo páginas públicas, área administrativa, autenticação, gerenciamento de conteúdos e integração com banco de dados.

---

## Objetivo

Criar uma plataforma informativa e interativa para apoiar a conscientização política, oferecendo ao usuário acesso a conteúdos sobre:

- Candidatos;
- Partidos;
- Notícias;
- Agenda de eventos;
- Projetos de lei;
- Galeria de imagens;
- Quiz de conhecimento político;
- Informações institucionais.

---

## Funcionalidades principais

- Página inicial institucional;
- Listagem de candidatos;
- Listagem de partidos;
- Página de notícias;
- Agenda de eventos;
- Galeria de imagens;
- Quiz interativo;
- Página de projetos de lei;
- Login e cadastro de usuários;
- Painel administrativo;
- Cadastro, edição e exclusão de conteúdos;
- Integração com banco de dados MySQL.

---

## Tecnologias utilizadas

- PHP
- MySQL
- HTML
- CSS
- JavaScript
- Materialize CSS
- Estrutura procedural em PHP

---

## Banco de dados

O projeto utiliza o banco de dados **MySQL**, com estrutura já definida no arquivo:

```bash
vote_bem.sql
```

A conexão com o banco está localizada em:

```bash
PaginasProcessamento/conexao.php
```

Para executar o projeto, é necessário importar o arquivo SQL em um servidor MySQL e configurar os dados de conexão conforme o ambiente local.

---

## Como executar localmente

1. Instale um ambiente local com suporte a PHP e MySQL, como:
   - XAMPP;
   - WAMP;
   - Laragon.

2. Copie a pasta do projeto para o diretório do servidor local.

   Exemplo no XAMPP:

```bash
htdocs/votebem15-master
```

3. Importe o banco de dados `vote_bem.sql` no phpMyAdmin ou em outro gerenciador MySQL.

4. Confira as credenciais de conexão no arquivo:

```bash
PaginasProcessamento/conexao.php
```

5. Acesse o projeto pelo navegador:

```bash
http://localhost/votebem15-master
```

---

## Contexto da versão

Esta versão deve ser entendida como o projeto original desenvolvido em 2017. Por isso, o layout, a organização visual e algumas escolhas de interface refletem o padrão técnico e estético da época.

A versão original foi preservada para demonstrar a evolução do projeto e servir como registro histórico da construção inicial.

---

## Destaques para portfólio

Este projeto é relevante para portfólio porque demonstra:

- Desenvolvimento de uma aplicação web com PHP e MySQL;
- Criação de páginas dinâmicas;
- Integração com banco de dados;
- Estrutura de painel administrativo;
- Organização de conteúdo público;
- Desenvolvimento de funcionalidades interativas;
- Participação em projeto com impacto social.

---

## Autoria

Projeto desenvolvido em equipe em 2017.

Participação de **Maria Eduarda da Rocha** no desenvolvimento do projeto, com atuação em programação, estruturação de páginas e construção de funcionalidades web.

---

## Observação

Esta é a versão original do Vote Bem. Para uma apresentação mais atualizada em portfólio, foi criada uma versão modernizada com layout responsivo, identidade visual atual e melhorias de interface, mantendo a estrutura do banco de dados.
