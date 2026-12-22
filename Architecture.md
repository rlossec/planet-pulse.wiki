# Architecture

## 1. Overview

PlanetPulse has three parts: a static frontend, a REST API and a PostgreSQL database. The countries come from an external API, REST Countries.

```mermaid
flowchart LR
    User(["User"]) --> Front

    subgraph Browser["Browser"]
        Front["Frontend<br/>HTML pages + Web Components<br/>localhost:5500"]
    end

    subgraph Server["Backend"]
        Api["REST API<br/>Spring Boot<br/>localhost:8080"]
    end

    Front -->|"HTTP / JSON"| Api
    Api -->|"JPA / JDBC"| Db[("PostgreSQL<br/>planet_pulse")]
    Api -->|"HTTPS, country import"| Rest["REST Countries API"]
```

The frontend never accesses the database or REST Countries directly: everything goes through the API.

## 2. Backend

### Layers

```mermaid
flowchart TD
    Client(["Frontend"]) -->|"JSON request"| Ctrl["controllers<br/>Routes and HTTP status codes"]
    Ctrl -.->|"@Valid"| Dto["dtos + dtos/constraints<br/>Input validation"]
    Ctrl --> Svc["services<br/>Business logic and transactions"]
    Svc --> Repo["repositories<br/>Spring Data JPA"]
    Repo --> Ent["entities<br/>Table mapping"]
    Ent --> Db[("PostgreSQL")]
    Svc --> Ext["RestCountriesService"]
    Ext --> Rest["REST Countries API"]
    Dto -.->|"invalid data"| Err["GlobalExceptionHandler<br/>Returns an ApiErrorDto"]
    Svc -.->|"exceptions"| Err
```

All packages are under `backend/src/main/java/co/simplon/planetpulse/`.

| Package            | Responsibility                                                              |
| ------------------ | --------------------------------------------------------------------------- |
| `controllers`      | Expose the routes, trigger validation, choose the success status            |
| `dtos`             | Records exchanged with the frontend. Entities are never returned            |
| `dtos/constraints` | Custom validation annotations and their validators                          |
| `dtos/integration` | Records matching the REST Countries response                                |
| `services`         | Business logic, transactions, conversion between DTOs and entities          |
| `repositories`     | Database access                                                             |
| `entities`         | JPA mapping of the tables                                                   |
| `mappers`          | Convert a REST Countries record into a `Country`                            |
| `validators`       | Discard incomplete countries during the import                              |
| `exceptions`       | Turn every exception into an `ApiErrorDto`                                  |
| `configs`          | CORS and REST Countries settings                                            |
| `utils`            | Shared helpers                                                              |

### Example: creating an indicator

```mermaid
sequenceDiagram
    participant F as indicatorService.js
    participant C as AnnualIndicatorController
    participant V as Bean Validation
    participant S as AnnualIndicatorService
    participant D as PostgreSQL

    F->>C: POST /indicators
    C->>V: AnnualIndicatorCreateDto
    V->>D: Does this country and year exist?
    alt Invalid data
        V-->>F: 400 VALIDATION_FAILED
    else Already exists
        V-->>F: 409 INDICATOR_ALREADY_EXISTS
    else Valid
        C->>S: create(dto)
        S->>D: Find the country
        S->>D: Insert the indicator
        S-->>C: Done
        C-->>F: 201 Created
    end
```

## 3. Frontend

There is no framework and no build step. Each URL is a folder with an `index.html` that loads one page component (MPA). The component then renders its content in the browser (CSR).

```mermaid
flowchart TD
    Html["indicators/index.html"] --> Page["js/pages<br/>Page component"]
    Page --> Comp["js/components<br/>Forms, lists, buttons"]
    Page -->|"extends"| PageBase["js/base/PageComponent<br/>Header and main layout"]
    Comp -->|"extends"| Base["js/base/AppComponent<br/>Lifecycle, state, props"]
    PageBase -->|"extends"| Base
    Comp --> Srv["js/services<br/>API calls"]
    Page --> Srv
    Page --> I18n["i18n/en<br/>Displayed texts"]
    Comp --> I18n
    Srv --> I18n
    Srv --> Conf["js/config.js<br/>API_BASE_URL"]
    Srv -->|"fetch"| Api["REST API"]
```

| Folder                                | Responsibility                                                  |
| ------------------------------------- | --------------------------------------------------------------- |
| `import-data/`, `indicators/`, ...    | One folder per URL, containing `index.html`                     |
| `js/base/`                            | Parent classes and shared layout                                |
| `js/pages/`                           | One component per page                                          |
| `js/components/`                      | Reusable components, grouped by feature                         |
| `js/services/`                        | API calls, and translation of error codes into messages         |
| `js/utils/`                           | Shared helpers                                                  |
| `i18n/en/`                            | Displayed texts                                                 |
| `vendor/`                             | Local copies of Bootstrap and Bootstrap Icons                   |

A component goes through three steps: `beforeRender()` prepares the data, `template()` returns the HTML, and `afterRender()` adds listeners and child components.

## 4. Database

```mermaid
erDiagram
    t_regions ||--o{ t_subregions : contains
    t_subregions ||--o{ t_countries : contains
    t_countries ||--o{ t_annual_indicators : "is measured by"
    t_countries ||--o{ t_annual_targets : "aims for"
```

- The SQL scripts own the schema. Hibernate only checks it (`spring.jpa.hibernate.ddl-auto=validate`), so a new column must be added to both the SQL script and the entity.
- Indicators and targets reference a country by `iso_code_2`, not by `country_id`.
- There is one indicator entry and one target entry at most per country and year.
- `t_monitoring_notes` has a script, but `02_create.sh` does not run it yet.

## 5. Going further

- [Data Modeling](https://github.com/rlossec/planet-pulse/wiki/1.-Data-Modeling)
- [API Endpoints](https://github.com/rlossec/planet-pulse/wiki/API-Endpoints)
- [Database scripts](https://github.com/rlossec/planet-pulse/blob/develop/database/README.md)
- [Base component `AppComponent`](https://github.com/rlossec/planet-pulse/blob/develop/docs/frontend/app-component.md) (in French)
- [Country import](https://github.com/rlossec/planet-pulse/blob/develop/docs/backend/import-countries.md) (in French)
