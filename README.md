# Travel Planner

A complete desktop travel planner application with a **JavaFX** frontend and an embedded **Spring Boot** backend, running in a single JVM. The JavaFX UI talks to the in-process backend through a REST API served on `http://127.0.0.1:8080`.

## Features

- **Authentication** – register, login (email or username), JWT bearer tokens (BCrypt-hashed passwords), "remember me" session persistence.
- **Discover** – 12 curated destinations with photos, tags, ratings, budget estimates, food, and activities. Weather is fetched live from [Open-Meteo](https://open-meteo.com/) (no API key).
- **Saved places** – save favorite destinations for later.
- **Trips** – plan trips with start/end dates, number of travelers, budget, and travel style.
- **Itinerary** – auto-generated day-by-day plan; add/complete/reorder activities with time and cost hints.
- **Budget tracker** – log expenses by category and track total spent vs. budget; budget alerts as notifications.
- **Maps** – OpenStreetMap embed inside the app (via JavaFX WebView, no API key) plus "open in browser" fallback.
- **Search** – global search across destinations, trips, and activities.
- **Profile & preferences** – update profile, email, preferred currency/language/travel style, and dark mode.
- **Notifications** – welcome, trip created, and budget-warning notifications.
- **Themes** – light and dark themes (follows your preference automatically).

## Tech Stack

| Layer       | Technology                                             |
|-------------|--------------------------------------------------------|
| UI          | JavaFX 25, FXML, CSS                                   |
| Backend     | Spring Boot 3.5, Spring Security, Spring Data JPA      |
| Persistence | H2 (default, file-based), optional PostgreSQL/MySQL    |
| Auth        | JWT (jjwt 0.12), BCrypt                                |
| Build       | Maven, Lombok                                          |

## Requirements

- **JDK 21+** (developed and tested with JDK 25). JavaFX is bundled, so no extra install is needed.
- **Maven 3.9+** (or use the included Maven wrapper `mvnw` / `mvnw.cmd`).

## Getting Started

### Option A – Maven wrapper (recommended)

```bash
mvnw spring-boot:run
```

On first run the wrapper downloads Maven automatically (requires internet).

### Option B – System Maven

```bash
mvn spring-boot:run
```

The application starts the embedded backend and opens the JavaFX window. First launch seeds the database (12 destinations and a demo account).

> Demo account: **demo@travel.com** / **Demo1234!**

### Build a runnable jar

```bash
mvn -DskipTests package
java -jar target/travel-planner-1.0.0.jar
```

### Run the backend tests

```bash
mvn test
```

The smoke tests spin up the full Spring context against an in-memory H2 database and exercise the complete API flow (register, login, destinations, trips, itinerary, budget, search, profile).

## Configuration

All settings live in `src/main/resources/application.properties` and can be overridden with environment variables.

| Environment variable   | Default                                              | Description                                   |
|------------------------|------------------------------------------------------|-----------------------------------------------|
| `APP_JWT_SECRET`       | dev secret (see properties file)                     | Secret for signing JWTs (min 32 bytes). **Set this in production.** |
| `DB_URL`               | `jdbc:h2:file:~/travelplanner/db/travel;AUTO_SERVER=TRUE` | JDBC URL                              |
| `DB_USERNAME`          | `sa`                                                 | Database user                                |
| `DB_PASSWORD`          | *(empty)*                                            | Database password                            |
| `DB_DRIVER`            | `org.h2.Driver`                                      | JDBC driver class                            |
| `SERVER_PORT`          | `8080`                                               | Backend port (bound to 127.0.0.1 only)       |
| `APP_WEATHER_ENABLED`  | `true`                                               | Enable live weather lookups                  |

### Switching to PostgreSQL or MySQL

```bash
$env:DB_URL="jdbc:postgresql://localhost:5432/travel"; $env:DB_USERNAME="postgres"; $env:DB_PASSWORD="secret"; $env:DB_DRIVER="org.postgresql.Driver"
mvnw spring-boot:run
```

Schemas are created automatically (`ddl-auto=update`). The default H2 database file is stored in `~/travelplanner/db/travel`.

### Where your data lives

- Database: `~/travelplanner/db/`
- Remembered session token: `~/travelplanner/session.properties`

## Project Structure

```
src/main/java/com/travelplanner/
├── TravelPlannerApplication.java   # JavaFX Application + Spring Boot bootstrap
├── config/                         # Security config, data seeder
├── controller/                     # REST controllers (auth, trips, destinations, ...)
├── dto/                            # Request/response records
├── exception/                      # Business exceptions + global error handler
├── model/                          # JPA entities + enums
├── repository/                     # Spring Data repositories
├── security/                       # JWT, filters, user details
├── service/                        # Business logic (incl. weather, search)
├── util/                           # DTO mapper, map links, security helpers
└── fx/                             # JavaFX UI
    ├── screens/                    # Login, Register, Dashboard, Trips, ...
    ├── ApiClient.java              # async HTTP client to the embedded backend
    ├── FxApp.java, ViewManager, SessionManager, ThemeManager, UiFactory, ...
src/main/resources/
├── fxml/                           # FXML layouts
├── css/                            # app.css (light), dark.css (dark theme)
└── application.properties
```

## Notes

- The backend binds only to `127.0.0.1`, and the UI always talks to the embedded server, so nothing leaves your machine.
- Images for destinations are loaded from Unsplash URLs when online; a generated placeholder is used as fallback.
- Maps are embedded via OpenStreetMap; no API keys required.
