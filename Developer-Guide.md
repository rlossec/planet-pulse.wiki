# Developper Guide

## Project Arborescence

```text
planet-pulse/
├── README.md
├── .env.example                      # Copy to .env
├── backend/
│   ├── pom.xml
│   ├── mvnw, mvnw.cmd, .mvn/         # Maven Wrapper
│   └── src/
│       ├── main/
│       │   ├── java/co/simplon/planetpulse/
│       │   │   └── PlanetPulseApplication.java   # Entry point
│       │   └── resources/
│       │       └── application.properties
│       └── test/
│           ├── java/co/simplon/planetpulse/      # Same packages as main
│           └── resources/mocks/
├── database/
│   ├── scripts/                      # Bash runners
│   └── sql/                          # SQL files, grouped by feature
├── docs/
└── frontend/
    ├── import-data/, indicators/...  # One folder per URL, with index.html
    ├── assets/
    ├── css/
    ├── i18n/
    ├── js/
    │   ├── config.js                 # API base URL
    │   ├── base/                     # Parent components and layout
    │   ├── pages/                    # One web component per page
    │   ├── components/               # Grouped by feature
    │   ├── services/                 # API calls
    │   └── utils/
    └── vendor/                       # Bootstrap, Bootstrap Icons
```

## Documentation

Documentation should be maintained both in the project documentation (README.md in folders) and directly in the code when appropriate.

Java code should be documented using Javadoc when the purpose or behaviour of a class, method, or public API is not self-explanatory.

# 2. Configuration

## Backend

- Java 25
- Spring Boot 4.1.1
- Maven 3.9.16, provided by the Maven Wrapper (`mvnw`)
- JDK : 25.0.4

## Frontend

- Native JavaScript
- Hybrid MPA/CSR approach
- JavaScript modules and Web Components
- Mandatory UI libraries:
  - Bootstrap
  - Bootstrap Icons
  - Google Fonts
- Use the latest available versions of the required frontend libraries.

## Database

- PostgreSQL 18

## Development Tools

- IntelliJ IDEA
- Postman

# 3. Getting started

Follow [Getting Started](https://github.com/rlossec/planet-pulse/wiki/Getting-Started) to install and run the application: prerequisites, environment variables, database, backend, frontend and country import.

# 4. Development workflow

- [x] Modelling
- [x] Branching strategy
- [x] Commit conventions
- [x] Branching Workflow
- [x] Pull requests
- [x] PR & Code review

## 4.1. Modelling

The modelling process is divided into the following steps, order for guidance purposes only :

1. Take a Product Owner issue.
2. Create a development sub-issue.
3. Analyse the Product Owner issue.
4. Write and validate the business rules.
5. Create the data dictionary.
6. Create the Merise MCD.
7. Create the zoning.
8. Create the wireframes.

[Detailled process](https://github.com/rlossec/planet-pulse/wiki/Modelling-Detailed-Process)

The development should start only after the requirements and modelling elements necessary for the task have been sufficiently clarified.

## 4.2. Branch Strategy

The project follows a Git Flow-inspired branching strategy.

The main development branches are:

- `develop`: integration branch for completed development work.
- `integration`: branch used to integrate and validate the current development state.

Feature branches are created from `develop`.

## 4.3. Commit Conventions

Commit messages must follow this format:

```text
[category] Description #<issue_number>
```

### Categories

| Category      | Description                                   |
| ------------- | --------------------------------------------- |
| `frontend`    | Frontend-related changes                      |
| `backend`     | Backend-related changes                       |
| `database`    | Database schema, queries, or migrations       |
| `scripts`     | Scripts and automation                        |
| `docs`        | Documentation updates                         |
| `test`        | Tests and test-related changes                |
| `fix`         | Bug fix                                       |
| `refactoring` | Code restructuring without changing behaviour |
| `general`     | General app changes                           |

### Examples

```text
[docs] Add README.md #1
[backend] Add endpoint /users #12
[frontend] Add login page #8
[database] Add users table #5
[test] Add unit tests for authentication #15
[scripts] Add database setup script #7
[fix] Restore country lookup by ISO code #16
[refactoring] Group indicator components by feature #19
```

> :warning: Include the issue number (`#<issue_number>`) whenever the commit is related to an issue.

## 4.4. Branching Workflow

Follow this workflow when developing a new feature:

1. **Create a feature branch** from `develop`.
2. **Develop the feature** on your feature branch. Commit your changes following the commit convention.
3. **Merge the feature branch** into `develop` once the feature is complete and validated.
4. **Open a Pull Request** from `develop` to `integration` to integrate the changes.

## 4.5. Pull request & Code Review

A Pull Request should include enough information for another developer to understand what was changed and how the changes were validated.

### Pull Request Template

```
## Description

Description of the modifications

## Changes

- Add ****
- Refactor ***

## Checklist

- [ ] Code follows project conventions
- [ ] Documentation updated
- [ ] No unrelated changes included

## Related issue

Closes #<issue_number>
```

The developer who creates a Pull Request cannot be the reviewer of that same Pull Request.

A code review is a discussion between the developer who created the Pull Request and the reviewer.

The reviewer may:

- ask for clarification;
- point out potential issues;
- request changes when project conventions or coding principles are not respected;
- suggest improvements when they are relevant to the task.

Everyone involved in the review should make an effort to explain their opinion clearly and support their suggestions with precise arguments.

Once the PR is merged : delete the feature branch.

# 5. Coding Guidelines

- [ ] Naming conventions
- [ ] Code style
- [ ] Architecture principles
- [ ] Error handling
- [ ] Documentation

## Naming conventions

### General

- Constants use `UPPER_SNAKE_CASE`.
- The user interface is written in English.
- Source code is written in English.
- Names should be explicit and meaningful rather than abbreviated.

### Java

- One public class per file.
- The file name must match the class name.
- Classes use `PascalCase`.
- Methods and variables use `camelCase`.

Examples:

```
public class UserService {

    private static final int MAX_RETRY_COUNT = 3;

    public User findUserById(Long userId) {
        // ...
    }
}
```

### JavaScript

- Files that define a web component use `PascalCase` and have the same name as the class.
- All other files, and all directories, use `kebab-case`.
- Custom element tags use `kebab-case` and contain at least one hyphen.
- Classes use `PascalCase`.
- Functions, methods, and variables use `camelCase`.

| File                   | Content                                 | Convention   |
| ---------------------- | --------------------------------------- | ------------ |
| `IndicatorList.js`     | Web component `<indicator-list>`        | `PascalCase` |
| `ImportDataPage.js`    | Page web component `<import-data-page>` | `PascalCase` |
| `indicator-service.js` | API calls                               | `kebab-case` |
| `form-validation.js`   | Shared functions                        | `kebab-case` |

> Some existing files do not follow this rule yet, such as `indicatorForm.js` (component) and `indicatorService.js` (service). Apply the rule to new files; existing files will be renamed separately.

Examples:

```
class IndicatorsTable {
    // ...
}

function loadIndicators() {
    // ...
}
```

## Architecture principles

### General Practices

- Avoid magic numbers and magic strings. Use named constants when a value has a specific meaning.
- Keep each component responsible for a clear purpose.
- Prefer simple and readable solutions over unnecessary complexity.
- Keep business logic separate from presentation and infrastructure concerns.

### API

The API should follow RESTful principles.

Endpoints should use meaningful resource names and appropriate HTTP methods and status codes.

Existing routes are listed in [API Endpoints](https://github.com/rlossec/planet-pulse/wiki/API-Endpoints).

# 6 Testing

# 7 Database

The scripts that create the database and its tables are described in the [database README](https://github.com/rlossec/planet-pulse/blob/develop/database/README.md).
