<img src="banner.svg" alt="Leonardo Costa Ferreira, Desenvolvedor Back-end Java, Spring Boot e Node.js" width="100%">

<!-- Banner aqui: nome, "Back-end Java · Spring Boot", Fortaleza/CE -->

**Português** · [English](README.en.md)

Desenvolvedor Back-end formado em Análise e Desenvolvimento de Sistemas.
Gosto de transformar uma regra de negócio confusa em uma API simples de usar,
segura e testada.

**Agora:** aprofundando Spring Security e testes automatizados, e estudando
Docker e CI/CD para colocar meus projetos no ar de forma mais profissional.

## Stack

| | |
|---|---|
| **Uso no dia a dia** | Java · Spring Boot · Spring Security · PostgreSQL · Hibernate · JUnit 5 · Git |
| **Full-Stack** | Node.js · Express · Prisma · React · Tailwind CSS |
| **Dados** | SQL · Power BI · DAX · Power Query |
| **Estudando** | Docker · CI/CD · Cloud |

## Projetos

**EventBook** · Java, Spring Boot, Spring Security, PostgreSQL, Flyway, Docker, JUnit, Cypress
Plataforma de eventos e venda de ingressos, desenvolvida em equipe no curso do Geração Tech (turma Full-Cycle). Fui responsável pelo back-end: modelagem do banco com 7 tabelas e migrações com Flyway, cadastro de usuários com senha criptografada (BCrypt), fluxo de cancelamento de pedidos e tratamento de erros da API. A autenticação começou com HTTP Basic e evoluiu para JWT. Também escrevi os testes unitários dos componentes que desenvolvi e testes E2E com Cypress cobrindo login e criação de evento.
**Desafio:** impedir que o estoque de ingressos ficasse errado quando várias operações acontecem ao mesmo tempo, e cancelar pedidos sem apagar o histórico.
**Aprendi:** controle de concorrência (bloqueio pessimista e versionamento), transações, regras de integridade no banco (como a CHECK que impede vender mais do que a capacidade do lote), testes automatizados em duas camadas (unitários e E2E) e a preservar histórico em vez de excluir registros.
[Repositório](https://github.com/WilliamSoares21/event-book) · [Demo](https://event-book-flame.vercel.app/shop-events)

**CRUDJS** · Node.js, Express, Prisma, PostgreSQL, React
Sistema de gerenciamento de serviços (clientes, funcionários e ordens de serviço), feito para as disciplinas de back-end e banco de dados.
**Desafio:** trabalhar com três tipos de usuário, cada um com permissões diferentes, e modelar o banco para que tudo se relacionasse corretamente.
**Aprendi:** autenticação com JWT, controle de acesso por perfil e modelagem de banco relacional.
[Repositório](https://github.com/LeonardoFerreira096/CRUDJS)

**TaskManager** · Java 21, JavaFX, PostgreSQL, JDBC, JUnit 5
Gerenciador de tarefas feito em um módulo do curso de Java do Irede. Começou rodando no terminal e depois passou a salvar os dados em banco.
**Desafio:** sair dos dados em memória para a persistência em banco sem misturar o acesso aos dados com as regras do programa.
**Aprendi:** padrão DAO, Generics para reaproveitar código e testes com JUnit.
[Repositório](https://github.com/LeonardoFerreira096/task-manager-controle-de-tarefas-irede-proj01)

**Dashboard Ideb Fortaleza** · Power BI, Power Query, DAX, Figma

Por que a maior rede municipal de ensino do Ceará tem desempenho abaixo de municípios com menos de mil alunos? Foi a pergunta do meu projeto final do curso de Analista de Dados, um dashboard sobre a rede de Fortaleza comparada aos outros 183 municípios do Ceará no Ideb 2025, com dados públicos do Inep e da Prefeitura.

**Desafio:** ir além do ranking e entender o que diferencia os municípios de melhor resultado de Fortaleza, partindo de dados públicos que precisaram ser tratados e organizados antes da análise.

**Aprendi:** tratamento de dados com Power Query, modelagem em esquema estrela, medidas em DAX, prototipação do layout no Figma e a transformar indicadores em perguntas úteis para a gestão pública.

**Achado:** o bom desempenho dos municípios pequenos parece vir menos do tamanho da rede e mais da proximidade entre gestão, escolas e sala de aula. Em uma rede do porte de Fortaleza, o desafio é transformar essa proximidade em processos que funcionem em escala.

[Repositório](https://github.com/LeonardoFerreira096/dashboard-ideb-fortaleza)

## Formação

**Graduação**
- Análise e Desenvolvimento de Sistemas, UNINASSAU
- Marketing, UNIATENEU

**Cursos**
- Geração Tech: Full-Stack e Full-Cycle
- Capacita iRede: trilha Java
- Digital College: Análise de dados com IA

## Contato

[LinkedIn](https://www.linkedin.com/in/leonardo-costa-ferreira-22a5a2160/) · leonardoferreira096@gmail.com


