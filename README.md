# TeamProject-Integrated-Car-Rental-and-Purchase-System
# Integrated Car Rental and Purchase System

A unified web platform where users can **browse, compare, rent, and purchase** vehicles through a single interface.

**Team**
- Ekin Barış Gündüz
- Alper Gündüz
- Mert Seyhan

**Course:** Software Engineering Project — Spring 2026

---

## Project description

Existing car-rental and car-sales platforms are fragmented — users must visit multiple
sites to compare vehicles, prices and availability. This project consolidates both
rental and sales flows in one responsive web application, backed by a Spring Boot
REST API and a MySQL database.

Primary users:
- **Customer** — rents or buys vehicles through the public catalog.
- **Rental Company / Seller** — publishes listings, manages availability and incoming requests.
- **System Administrator** — moderates listings and users.

Core features (MVP scope):
1. Browse and filter vehicles (brand, model, price, location, rent/sale).
2. Make a rental reservation with date-range conflict detection.
3. Publish / update a listing from the provider dashboard.

Design documents (architecture diagram, use case diagram, scenarios, MVP plan) live
in [`/docs`](./docs).

---

## Tech stack

| Layer        | Technology                                          |
| ------------ | --------------------------------------------------- |
| Backend      | Java 17, Spring Boot 3.x, Spring Security, JPA      |
| Database     | MySQL 8                                             |
| Migrations   | Flyway                                              |
| Frontend     | HTML5, CSS3, vanilla JavaScript, Bootstrap 5        |
| Build        | Maven                                               |
| Auth         | JWT (stateless) + BCrypt password hashing           |
| Local runtime| Docker Compose                                      |

---

## Repository layout

```
car-rental-purchase-system/
├── api/                    # Spring Boot backend (REST API)
│   ├── src/main/java/com/crps/
│   │   ├── CarRentalApplication.java
│   │   ├── controller/     # REST controllers
│   │   ├── model/          # JPA entities
│   │   ├── repository/     # Spring Data repositories
│   │   ├── service/        # Business logic
│   │   └── config/         # Security & app config
│   ├── src/main/resources/
│   │   ├── application.properties
│   │   └── db/migration/   # Flyway SQL migrations
│   └── pom.xml
├── app/                    # Frontend (static web UI)
│   ├── index.html
│   ├── css/style.css
│   └── js/main.js
├── docs/                   # Deliverables (PDFs) and design notes
│   ├── 01_Project_Topic_Proposal.pdf
│   ├── 02_Problem_Analysis.pdf
│   ├── 03_Scope_Definition.pdf
│   ├── 04_Design_Package.pdf
│   └── architecture.md
├── docker-compose.yml      # MySQL (+ optional api) for local dev
├── .gitignore
└── README.md
```

---

## Run instructions

### Prerequisites
- Java 17+
- Maven 3.9+
- Docker & Docker Compose *(for MySQL; alternatively, install MySQL locally)*
- A modern browser (Chrome, Firefox, Edge — latest two versions)

### 1. Start MySQL

```bash
docker compose up -d mysql
```

This starts MySQL 8 on `localhost:3306` with credentials set in `docker-compose.yml`.

### 2. Run the backend

```bash
cd api
./mvnw spring-boot:run        # or:  mvn spring-boot:run
```

The API boots on `http://localhost:8080`. Flyway applies the migrations in
`api/src/main/resources/db/migration/` on the first run.

Health check:

```bash
curl http://localhost:8080/api/health
# -> {"status":"ok"}
```

### 3. Open the frontend

The frontend is plain static files. Either open `app/index.html` directly in a browser,
or serve it with any tiny web server:

```bash
cd app
python3 -m http.server 5173
# then visit http://localhost:5173
```

### 4. Demo data

Demo users, vehicles and reservations are seeded by the `V2__seed_data.sql` migration.
Default accounts:

| Role       | Email                | Password     |
| ---------- | -------------------- | ------------ |
| Customer   | alper@example.com    | password123  |
| Provider   | mert@example.com     | password123  |
| Admin      | admin@example.com    | password123  |

> Passwords are BCrypt-hashed in the seed SQL; the clear-text values above are
> *only* for the local demo.

---

## Development workflow

- `main` is always deployable; feature work happens on short-lived branches
  (`feature/<short-name>`).
- Each change goes through a pull request reviewed by at least one teammate.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) where
  practical (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- We commit regularly throughout the semester — at least after every working
  feature, not only at deadlines.

---

## Project status

This repository is **actively being developed**. The README, scaffolding and design
documents are complete; feature implementation is in progress. Progress is tracked in
the GitHub Issues board.

## License

Academic project — not licensed for commercial use.
