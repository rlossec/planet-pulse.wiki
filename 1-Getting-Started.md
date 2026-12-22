# Getting Started

This page takes you from an empty folder to a running application. Follow the steps in order.

Run the commands from the repository root unless stated otherwise. On Windows, use **Git Bash**: the database scripts need it.

## 1. Prerequisites

| Tool                      | Version | Used for                                           |
| ------------------------- | ------- | -------------------------------------------------- |
| JDK                       | 25      | Backend                                            |
| PostgreSQL                | 18      | Database. `psql` must be in the `PATH`             |
| VS Code, with Live Server | Any     | Serving the frontend locally                       |
| Git                       | Any     | Cloning. Git Bash is included with Git for Windows |

Maven does not need to be installed: the Maven Wrapper (`mvnw`) downloads version 3.9.16 on first use. The frontend is native JavaScript: it has no dependencies to install and no build step.

You also need a **REST Countries API key** to import the countries.

Check Java:

```bash
java -version
```

Check PostgreSQL:

```bash
psql --version
```

## 2. Clone the repository

```bash
git clone https://github.com/rlossec/planet-pulse
```

```bash
cd planet-pulse
```

Development starts from the `develop` branch:

```bash
git switch develop
```

## 3. Configure the environment

```bash
cp .env.example .env
```

Fill in these two values in `.env`:

| Variable                 | Value                            |
| ------------------------ | -------------------------------- |
| `POSTGRES_PASSWORD`      | Password of your PostgreSQL user |
| `REST_COUNTRIES_API_KEY` | Your REST Countries API key      |

The other values can keep their defaults. `.env` is ignored by Git: never commit it.

## 4. Create the database

> :warning: This script **drops** the database named in `POSTGRES_DB` before recreating it.

```bash
bash database/scripts/scenarios/01_full_restart.sh
```

The tables are created empty. The countries are imported in step 7.

More details: [database README](https://github.com/rlossec/planet-pulse/blob/develop/database/README.md).

## 5. Start the backend

```bash
cd backend
```

```bash
./mvnw spring-boot:run
```

In PowerShell, use this command instead:

```powershell
.\mvnw.cmd spring-boot:run
```

The API listens on `http://localhost:8080`. Keep this terminal open.

## 6. Start the frontend

The frontend is currently served with the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension for VS Code.

1. Open the repository root (`planet-pulse/`) in VS Code.
2. Create the file `.vscode/settings.json` with this content:

```json
{
  "liveServer.settings.root": "/frontend",
  "liveServer.settings.port": 5500
}
```

3. Click **Go Live** in the status bar.

- `root` must be `/frontend`, because the pages use absolute paths such as `/vendor/...`.
- `port` must be `5500`: it is the one allowed by `APP_CORS_ALLOWED_ORIGINS`.
- `.vscode/` is ignored by Git, so each developer creates this file once.

## 7. Import the countries

Indicators and targets belong to a country, so this step is required on a new database.

Open <http://localhost:5500/import-data/> and click **Import**, or call the API directly:

```bash
curl -X POST http://localhost:8080/import-data
```

The import can be run again safely: existing countries are skipped.

## 8. Check that everything works

| Page             | URL                                               |
| ---------------- | ------------------------------------------------- |
| Import data      | <http://localhost:5500/import-data/>              |
| Indicators       | <http://localhost:5500/indicators/?iso_code_2=FR> |
| Targets          | <http://localhost:5500/targets/?iso_code_2=FR>    |
| Monitoring notes | <http://localhost:5500/monitoring-notes/>         |

Add an indicator for a country: if it appears in the list, the frontend, the API and the database are all connected.

Known limits at this stage:

- There is no home page, and the **Countries** link in the header leads to a page that does not exist yet.
- The monitoring notes page is a form only. It is not connected to the API.
- The import loads the first 100 countries only.

## 9. Start developing

Development starts from the `develop` branch. Create your feature branch from it:

```bash
git switch -c feature-<name>
```

The full workflow is described in the [Developer Guide](https://github.com/rlossec/planet-pulse/wiki/Developer-Guide).

## Next steps

- [Architecture](https://github.com/rlossec/planet-pulse/wiki/Architecture): how the application is organised.
- [API Endpoints](https://github.com/rlossec/planet-pulse/wiki/API-Endpoints): list of the available routes.
- [Developer Guide](https://github.com/rlossec/planet-pulse/wiki/Developer-Guide): workflow and conventions.
