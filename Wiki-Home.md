# Planet Pulse wiki

This wiki is the central reference for the Planet Pulse project, covering the entire development lifecycle, from requirements gathering and data modeling to implementation, testing, and production deployment.

It supports collaboration across the team by documenting business rules, technical decisions, development practices, and operational procedures.

## Project Overview

- [Lien](https://github.com/rlossec/planet-pulse/wiki/0.-Project-Overview)

### Project Arborescence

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
│   ├── css/
│   │   └── app.css
│   └── js/
│       ├── pages/
│       │   └── indicator/            # each page is a folder and contain 3 files (html, css, js)
│       |       └── Indicator.js
|       |       └── Indicator.html
|       |       └── Indicator.css           
│       ├── components/               # each component is a folder and contain 3 files (html, css, js)
│       │   ├── app-navbar/
│       │   └── indicator-table/
│       |       └── IndicatorTable.js
|       |       └── IndicatorTable.html
|       |       └── IndicatorTable.css 
│       └── utils/
│           └── api.js
├── database/
└── docs/
    ├── mcd/
    └── excalidraw/                           # Draft  diagrams
```

## 0. Project Overview
Project context, scope, glossary, and technology stack.

## 1. Requirements & Data Modeling
Requirements gathering, business rules, data dictionary, and data modeling using the Merise methodology (MCD, MLD, MPD).

## 2. Architecture & Design
System architecture, backend and frontend design, API contracts, security, and architectural decisions.

## 3. Development & Contribution
Development environment setup, project structure, coding conventions, Git workflow, and pull request guidelines.

## 4. Testing & Quality
Testing strategy, code quality standards, and validation criteria.

## 5. Deployment & Operations
Infrastructure, CI/CD, deployment procedures, monitoring, and maintenance.

## 6. Project Management & Collaboration
Backlog management, roles and responsibilities, progress tracking, team decisions, and retrospectives.
