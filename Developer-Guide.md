# 1. Introduction

## Objective

The startup PlanetPulse you are working at, as a Software Developer apprentice, is specialising in ecology and environmental monitoring, the company wants to develop a web application to track various environmental indicators by country, such as CO₂ emissions.

You and your team are tasked with designing a functional prototype of this web application; implement, test and deploy it for a presentation of the product to investors.

## Project Arborescence
```text
├── README.md
├── .gitignore
├── backend/
│   ├── pom.xml
│   ├── mvnw, mvnw.cmd, .mvn/
│   └── src/
│       ├── main/
│       │   ├── java/co/simplon/planetpulse/
│       │   │   ├── PlanetPulseApplication.java           # Entry point
│       │   └── resources/
│       │       └── application.properties
│       └── test/java/co/planetpulse/                     # Same arborescence
├── frontend/
│   ├── index.html
│   ├── indicators.html                                   # 1 HTML page (MPA)
│   ├── css/
│   │   └── app.css
│   └── js/
│       ├── pages/
│       │   └── indicators-page.js            # 1 css file by page
│       ├── components/                       # Web Component
│       │   ├── app-navbar.js
│       │   └── indicators-table.js 
│       └── utils/
│           └── api.js
├── database/
└── docs/
    ├── mcd/
    └── excalidraw/                           # drafts 
```

## Documentation

In docs and in the code : javadoc

# 2. Configuration

- Backend : 
  * Java 25
  * Spring Boot 4.1.1.
  * Maven 3.3.4.
- Frontend :
  * Native Javascript
  * Hybrid MPA/CSR approach
  * Web Components and modules
  * Web UI mandatory libraries: Bootstrap, Bootstrap Icons ans Google Fonts (latest versions)
- Database : PostgreSQL 18

Tools : 
- IDEA Intellij IDE
- Postman

# 3. Getting started

- [ ] Clone the repository
- [ ] Install dependencies
- [ ] Environment variables
- [ ] Database setup
- [ ] Run the application

# 4. Development workflow

- [x] Modeling
- [x] Branching strategy
- [x] Commit conventions
- [x] Branching Workflow
- [x] Pull requests
- [x] PR & Code review

## 4.1. Modelling

1. Take a subissue
2. Create the subissue
3. Analyze the po issue
4. Write the business rules
5. Create data dctionnary
6. Create Merise MCD
7. Create Zoning
8. Create Wireframes

Detailed step : 
After you took an PO issue, create an new issue :
- sub issue of the given PO issue 
- labelled `dev`,
- with same name suffixe by tasks
Analyze the selected po issue, and talk with PO to clarify Business rules.
Write the business rules
Once, you are confident in the business rules, create the data dictionnary.
Next you can create the Merise MCD.
You can work on zoning
Next you can create the wireframes.



## 4.2. Branch strategy

Git flow

## 4.3. Commit Conventions

Commit messages must follow this format:

```text
[category] Description #<issue_number>
```

### Categories

| Category   | Description                             |
| ---------- | --------------------------------------- |
| `frontend` | Frontend-related changes                |
| `backend`  | Backend-related changes                 |
| `database` | Database schema, queries, or migrations |
| `scripts`  | Scripts and automation                  |
| `docs`     | Documentation updates                   |
| `test`     | Tests and test-related changes          |

### Examples

```text
[docs] Add README.md #1
[backend] Add endpoint /users #12
[frontend] Add login page #8
[database] Add users table #5
[test] Add unit tests for authentication #15
[scripts] Add database setup script #7
```

:warning: Include the issue number (`#<issue_number>`) whenever the commit is related to an issue.

## 4.4. Branching Workflow

Follow this workflow when developing a new feature:

1. **Create a feature branch** from `develop`.
2. **Develop the feature** on your feature branch. Commit your changes following the commit convention.
3. **Merge the feature branch** into `develop` once the feature is complete and validated.
4. **Open a Pull Request** from `develop` to `integration` to integrate the changes.

## 4.5. Pull request & Code Review

Template Pull Request :

```

```

The one who made the PR, can't be the one who review it.

A review, is a chat with the PR developper and its reviewer. The reviewer can ask about precision, revision if the code principles are not respected.
Chacun doit faire l'effort d'argumenter son avis et d'être précis dans son argumentation.

# 5. Coding Guidelines

- [ ] Naming conventions
- [ ] Code style
- [ ] Architecture principles
- [ ] Error handling
- [ ] Documentation

## Naming conventions

### General 

Constantes : UPPER_SNAKE_CASE
The UI is in English
The code is in English

### Java

1 file each class, with the same name

Classes : PascalCase
function/methods/variabes : camelCase

### Javascript

files and directory in kebab-case
function/methods/variabes :	camelCase
Classes	: PascalCase

## Architecture principles

### Good practices

No Magic numbers !

### API

RESTful principles

# 6 Testing

# 7 Database

Scripts to initiate the database and the tables