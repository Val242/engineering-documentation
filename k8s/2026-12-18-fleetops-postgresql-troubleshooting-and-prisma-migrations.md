# 2026-12-18 — FleetOps: PostgreSQL Troubleshooting and Prisma Migrations

## Today's Focus
Troubleshooting PostgreSQL connectivity and authentication in the FleetOps Kubernetes deployment, then understanding how Prisma migrations work in a replicated application.

## 1. PostgreSQL Troubleshooting

- Investigated the PostgreSQL connection error coming from the FleetOps API.
- Verified that the `fleetops-pgsql` Kubernetes Service resolved correctly through cluster DNS.
- Confirmed that PostgreSQL port `5432` was reachable from the API pod.
- Used a direct Node.js PostgreSQL connection test to isolate the problem.
- Identified that the issue was related to PostgreSQL password authentication rather than Kubernetes networking or DNS.
- Discovered inconsistencies between the credentials stored in the Kubernetes Secret and the database connection URL.
- Corrected the database configuration and successfully connected to PostgreSQL.

## 2. Prisma Database Migrations

- Inspected the PostgreSQL database and discovered that the application tables had not yet been created.
- Located the existing Prisma migration files inside the API project.
- Successfully executed:

  ```bash
  npx prisma migrate deploy
  ```

- Applied the existing migration to the PostgreSQL database.
- Confirmed that Prisma migrations are responsible for bringing the database schema in line with the application's Prisma models.

## 3. Understanding Migrations in a Replicated Application

Clarified an important Kubernetes concept: application replicas do not each need their own database migration.

FleetOps currently runs multiple API replicas, but they all connect to the same PostgreSQL database.

Therefore:

- A migration only needs to be applied once to the shared database.
- All API replicas use the updated database schema.
- Running migrations independently in every API replica is unnecessary and can introduce deployment problems.
- A dedicated Kubernetes Job or CI/CD migration step is a better production approach.

## 4. Understanding Docker Images and Deployment Order

Clarified the difference between building an application image and applying database migrations.

- Building the API image packages the application and its required files.
- PostgreSQL runs independently as a database container.
- Prisma migrations must execute against an actual, running database.
- Database migrations should not be executed during the Docker image build process.

A suitable deployment sequence is:

1. Build and push the API image.
2. Ensure PostgreSQL is running and ready.
3. Execute Prisma migrations once.
4. Deploy or update the API replicas.
5. Verify application health.

## Key Takeaways

- Kubernetes DNS and network connectivity can work correctly even when database authentication fails.
- A successful TCP connection does not guarantee successful database authentication.
- Prisma migrations update the shared database schema; they are not performed separately for each API replica.
- Docker image creation and database schema migration are separate operations.
- A dedicated migration Job is a useful production deployment pattern.

## Next Session

**Objective: Integrate Prometheus and Grafana into FleetOps.**

Planned focus:
- Understand how to collect Kubernetes node and pod metrics.
- Set up Prometheus for metrics collection.
- Integrate Grafana for visualization.
- Explore monitoring the health and resource usage of FleetOps pods.

---

**Session outcome:** Successfully resolved the PostgreSQL authentication issue, applied the Prisma migration, and improved understanding of database migrations in a replicated Kubernetes application.