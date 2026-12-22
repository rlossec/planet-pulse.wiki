## Installation

No installation is required. The project includes the **Maven Wrapper**, which downloads Maven 3.9.16 on first use. The version is set in `backend/.mvn/wrapper/maven-wrapper.properties`.

From the `backend/` folder, check the version:

```bash
./mvnw -v
```

In PowerShell:

```powershell
.\mvnw.cmd -v
```

Use `./mvnw` instead of `mvn` in every command, so that everyone builds with the same version.

To install Maven on your machine anyway, download version 3.9.16 from the [Maven download page](https://maven.apache.org/download.cgi) and add its `bin` folder to the `PATH`.

## Maven Phases

Although hardly a comprehensive list, these are the most common default lifecycle phases executed.

- `validate` : validate the project is correct and all necessary information is available
- `compile` : compile the source code of the project
- `test` : test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
- `package` : take the compiled code and package it in its distributable format, such as a JAR.
- `integration-test` : process and deploy the package if necessary into an environment where integration tests can be run
- `verify` : run any checks to verify the package is valid and meets quality criteria
- `install` : install the package into the local repository, for use as a dependency in other projects locally
- `deploy` : done in an integration or release environment, copies the final package to the remote repository for sharing with other developers and projects.

There are two other Maven lifecycles of note beyond the default list above. They are

- `clean`: cleans up artifacts created by prior builds
- `site` : generates site documentation for this project

## Dependencies

Les dépendances sont déclarées dans [`backend/pom.xml`](https://github.com/rlossec/planet-pulse/blob/develop/backend/pom.xml). La plupart des versions ne sont pas écrites dans ce fichier : elles sont fixées par `spring-boot-starter-parent` 4.1.1.

| Dépendance                        | Scope     | Rôle                                  |
| --------------------------------- | --------- | ------------------------------------- |
| `spring-boot-starter-webmvc`      | `compile` | API REST, serveur Tomcat, JSON        |
| `spring-boot-starter-validation`  | `compile` | Validation des données reçues         |
| `spring-boot-starter-data-jpa`    | `compile` | Accès à la base de données            |
| `postgresql`                      | `runtime` | Pilote JDBC PostgreSQL                |
| `spring-boot-starter-test`        | `test`    | JUnit, Mockito, AssertJ               |
| `spring-boot-starter-webmvc-test` | `test`    | Tests des controllers                 |

Pour afficher l'arbre complet, depuis `backend/` :

```bash
./mvnw dependency:tree
```

### 1. Web — `spring-boot-starter-webmvc`

```text
spring-boot-starter-webmvc
├── spring-boot-starter
├── spring-boot-starter-jackson
├── spring-boot-starter-tomcat
├── spring-boot-http-converter
└── spring-boot-webmvc
```

#### 1.1. Serveur Apache Tomcat

`spring-boot-starter-tomcat` · `tomcat-embed-core`

Tomcat reçoit les connexions HTTP et les transmet à l'application web. La version embarquée permet de démarrer l'application sans installer un serveur Tomcat séparément.

[Documentation Apache Tomcat](https://tomcat.apache.org/)

#### 1.2. Framework web — Spring MVC

`spring-webmvc` · `spring-web` · `spring-context`

C'est le cœur du traitement des requêtes dans l'application : controllers, gestion des routes, composants Spring et intégration web.

[Documentation Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)

#### 1.3. Sérialisation — Jackson

`spring-boot-starter-jackson` · `jackson-databind`

Convertit les objets Java en JSON pour les réponses HTTP et, dans les configurations adaptées, le JSON reçu en objets Java.

[Jackson sur GitHub](https://github.com/FasterXML/jackson)

#### 1.4. Journalisation — SLF4J et Logback

`spring-boot-starter-logging` · `logback-classic` · `slf4j-api`

Permet d'émettre des logs pour comprendre ce qui se passe dans l'application, diagnostiquer des erreurs et suivre son exécution.

[Journalisation dans Spring Boot](https://docs.spring.io/spring-boot/reference/features/logging.html)

### 2. Validation — `spring-boot-starter-validation`

Vérifie les données reçues avant d'entrer dans la logique métier. Les règles sont des annotations placées sur les DTO (`@NotNull`, `@Min`, `@Pattern`), déclenchées par `@Valid` dans les controllers.

Le projet ajoute ses propres annotations dans `dtos/constraints`, par exemple `@IsYearNotInFuture`. Le validateur sert aussi à écarter les pays incomplets pendant l'import.

[Documentation Bean Validation](https://beanvalidation.org/)

### 3. Accès aux données — `spring-boot-starter-data-jpa`

Fournit Spring Data JPA et Hibernate. Les entités décrivent les tables, et les repositories fournissent les requêtes sans écrire de SQL dans la plupart des cas.

Hibernate ne crée pas les tables : avec `ddl-auto=validate`, il vérifie au démarrage qu'elles correspondent aux entités.

[Documentation Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)

### 4. Pilote PostgreSQL — `postgresql`

Permet à Java de communiquer avec PostgreSQL. Son scope est `runtime` : il est nécessaire à l'exécution, mais le code du projet ne l'utilise jamais directement.

[Documentation du pilote JDBC](https://jdbc.postgresql.org/)

### 5. Tests

#### 5.1. JUnit, Mockito, AssertJ — `spring-boot-starter-test`

JUnit exécute les tests, Mockito permet de simuler des dépendances et AssertJ facilite l'écriture d'assertions lisibles.

[JUnit](https://junit.org/) · [Tests dans Spring Boot](https://docs.spring.io/spring-boot/reference/testing/index.html)

#### 5.2. Tests web — `spring-boot-starter-webmvc-test`

Permet de tester les controllers avec `MockMvc`, sans démarrer de serveur HTTP.

## Build plugin

`spring-boot-maven-plugin` lance l'application avec `./mvnw spring-boot:run` et construit un JAR exécutable qui contient toutes les dépendances.

[Documentation du plugin](https://docs.spring.io/spring-boot/maven-plugin/index.html)
