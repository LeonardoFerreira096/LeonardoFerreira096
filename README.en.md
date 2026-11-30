<img src="banner.svg" alt="Leonardo Costa Ferreira, Desenvolvedor Back-end Java, Spring Boot e Node.js" width="100%">

[Português](README.md) · **English**

Back-end developer with a degree in Systems Analysis and Development. I like turning a messy business rule into an API that is simple to use, secure and tested.

**Now:** going deeper into Spring Security and automated testing, and learning Docker and CI/CD to ship my projects in a more professional way.

## Stack

| | |
|---|---|
| **Daily driver** | Java · Spring Boot · Spring Security · PostgreSQL · Hibernate · JUnit 5 · Git |
| **Full-Stack** | Node.js · Express · Prisma · React · Tailwind CSS |
| **Testing** | JUnit 5 · Cypress |
| **Data** | SQL · Power BI · DAX · Power Query |
| **Learning** | Docker · CI/CD · Cloud |

## Projects

**EventBook** · Java, Spring Boot, Spring Security, PostgreSQL, Flyway, Docker, JUnit, Cypress

Event management and ticket sales platform, built by a team during college (Full-Cycle class). I owned the back-end: database modeling with 7 tables and Flyway migrations, user registration with encrypted passwords (BCrypt), the order cancellation flow and API error handling. Authentication started with HTTP Basic and evolved to JWT. I also wrote unit tests for the components I built and Cypress E2E tests covering login and event creation.

**Challenge:** keeping ticket inventory correct when many operations happen at the same time, and cancelling orders without erasing their history.

**Learned:** concurrency control (pessimistic locking and versioning), transactions, database integrity rules (like the CHECK that prevents selling beyond a batch's capacity), two layers of automated testing (unit and E2E), and why preserving history beats deleting records.

[Repository](https://github.com/WilliamSoares21/event-book) · [Live demo](https://event-book-flame.vercel.app/shop-events)

---

**CRUDJS** · Node.js, Express, Prisma, PostgreSQL, React

Service management system (clients, employees and service orders), built for my back-end and database courses.

**Challenge:** handling three user types with different permissions, and modeling the database so everything related correctly.

**Learned:** JWT authentication, role-based access control and relational database modeling.

[Repository](https://github.com/LeonardoFerreira096/CRUDJS)

---

**TaskManager** · Java 21, JavaFX, PostgreSQL, JDBC, JUnit 5

Task manager built in a Java course module. It started as a terminal app and later moved to saving data in a database.

**Challenge:** moving from in-memory data to database persistence without mixing data access with the program's rules.

**Learned:** the DAO pattern, Generics for code reuse, and testing with JUnit.

[Repository](https://github.com/LeonardoFerreira096/task-manager-controle-de-tarefas-irede-proj01)

---

**Ideb Fortaleza Dashboard** · Power BI, Power Query, DAX, Figma

Why does the largest municipal school network in Ceará perform below municipalities with fewer than a thousand students? That was the question behind my final project for the Data Analyst course: a dashboard on Fortaleza's network compared with the other 183 municipalities in Ceará on the 2025 Ideb, using public data from Inep and the city government.

**Challenge:** going beyond the ranking to understand what sets the best-performing municipalities apart from Fortaleza, starting from public data that had to be cleaned and organized before analysis.

**Learned:** data preparation with Power Query, star schema modeling, DAX measures, layout prototyping in Figma, and turning indicators into useful questions for public management.

**Finding:** the strong results of small municipalities seem to come less from network size and more from closeness between management, schools and classrooms. In a network the size of Fortaleza, the challenge is turning that closeness into processes that work at scale.

[Repository](https://github.com/LeonardoFerreira096/dashboard-ideb-fortaleza)

## Education

**Degrees**

- Systems Analysis and Development, UNINASSAU
- Marketing, UNIATENEU

**Courses and training**

- Geração Tech: Full-Stack and Full-Cycle
- Capacita iRede: Java track
- Digital College: Data Analysis with AI

## Contact

[LinkedIn](https://www.linkedin.com/in/leonardo-costa-ferreira-22a5a2160/) · leonardoferreira096@gmail.com
