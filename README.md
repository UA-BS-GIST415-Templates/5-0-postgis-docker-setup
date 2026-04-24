# Assignment: PostGIS Docker Setup
## Worth: 40 Points

## Overview

PostGIS is an extension to the open-source PostgreSQL database that adds support for geographic objects — points, lines, polygons, and rasters. It transforms PostgreSQL into a powerful spatial database engine that can answer questions like "which neighborhoods are within 500 meters of a subway station?" using SQL.

In this assignment you will run PostGIS inside a Docker container, configure it to persist data to your local disk using a volume, connect to it using PgAdmin, and create a simple table to verify everything is working.

In a real production environment, PostGIS would run on dedicated server hardware or a cloud VM. Docker lets you replicate that server environment on your own laptop in a clean, isolated container.

## Prerequisites

1. Docker Desktop is installed and running (from Assignment 4-0)
2. [PgAdmin 4](https://www.pgadmin.org/download/) is installed — this is the GUI client you will use to connect to and manage your PostGIS database

## Deliverables

Submit a Pull Request from a branch named `solution` → `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `data_dir.png` | 10 pts | Screenshot of your local `postgres_data/data` directory showing its contents |
| `screenshot_connection.png` | 10 pts | Screenshot of PgAdmin showing an active connection to the PostGIS container |
| `screenshot_table.png` | 10 pts | Screenshot of PgAdmin showing the table you created in Step 2 |
| Pull Request | 10 pts | PR from `solution` → `master`, not merged |

---

## Assignment

### 1. Pull and Run the PostGIS Docker Image

Pull the official PostGIS image from Docker Hub:

```
docker pull postgis/postgis
```

> **Why `postgis/postgis` and not `mdillon/postgis`?** The `mdillon/postgis` image was a popular community image that is now **abandoned and unmaintained**. The official image maintained by the PostGIS development team is `postgis/postgis`. Always use the official image for new work.

Run a quick test to confirm the container starts:

```
docker run -p 25432:5432 -e POSTGRES_PASSWORD=postgres postgis/postgis
```

This maps the container's PostgreSQL port (5432) to port 25432 on your machine. We use a non-standard host port (25432 instead of 5432) to avoid conflicts with any locally installed PostgreSQL instance.

Watch the terminal output. When you see a line like:
```
database system is ready to accept connections
```
PostgreSQL is up and ready. Press `Ctrl+C` to stop it.

### 2. Create a Table to Test Persistence

With the container running, connect to it using PgAdmin (see Step 4 below for connection details) and run the following SQL in the Query Tool:

```sql
CREATE TABLE test_persistence (
    id SERIAL PRIMARY KEY,
    name TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO test_persistence (name) VALUES ('Hello PostGIS');
```

### 3. Test Data Persistence with a Volume

**Without a volume**, all data is lost when the container is stopped and removed. Stop the container and start it again:

```
docker ps
docker rm -f CONTAINER_ID
docker run -p 25432:5432 -e POSTGRES_PASSWORD=postgres postgis/postgis
```

Reconnect with PgAdmin. Is your `test_persistence` table still there? It should not be — that is the problem volumes solve.

#### Set Up a Persistent Volume

First, stop and remove any running PostGIS container:

```
docker ps
docker rm -f CONTAINER_ID
```

Pick a directory on your computer to store your database data. In the examples below, replace `$DATA_DIR` with an actual path on your machine (e.g., `C:/gist415_data` on Windows or `/Users/yourname/gist415_data` on Mac/Linux).

Create the directory if it doesn't exist:
```
mkdir -p $DATA_DIR/postgres_data/data
```

Run the container with the volume mounted:

```
docker run -d \
  --name postgis \
  -e POSTGRES_PASSWORD=postgres \
  -v $DATA_DIR/postgres_data/data:/var/lib/postgresql/data \
  -p 25432:5432 \
  postgis/postgis
```

**Breaking down this command:**
- `-d` — run in detached mode (background)
- `--name postgis` — give the container a name so other containers can refer to it by hostname
- `-e POSTGRES_PASSWORD=postgres` — set the database superuser password
- `-v $DATA_DIR/postgres_data/data:/var/lib/postgresql/data` — map your local directory to where PostgreSQL stores its data files inside the container. The left side is your machine; the right side is the container.
- `-p 25432:5432` — expose the database on port 25432 of your machine
- `postgis/postgis` — the Docker image to run

### 4. Verify Your Data Directory

In Explorer (Windows) or Finder (Mac), navigate to `$DATA_DIR/postgres_data/data`. The directory should exist and contain PostgreSQL configuration and data files (created automatically by the container).

**Deliverable:** Take a screenshot showing the folder path and its contents. Name it `data_dir.png`.

### 5. Connect to the Database with PgAdmin

Open PgAdmin. If this is your first time, it will ask you to set a **master password** for PgAdmin itself — set it to something you'll remember. This is PgAdmin's own password, not the database password.

**Add a new server connection:**

1. Right-click on `Servers` in the left panel → `Register` → `Server`
2. **General tab:**
   - Name: `localhost:25432`
3. **Connection tab:**
   - Host: `localhost`
   - Port: `25432`
   - Username: `postgres`
   - Password: `postgres`
4. Click **Save**

You should see the connection appear in the Servers panel and be able to expand it to see databases.

**Deliverable:** Take a screenshot of PgAdmin showing the active connection. Name it `screenshot_connection.png`.

Now reconnect and verify your `test_persistence` table still exists after restarting with a volume. Take a screenshot of PgAdmin showing the table. Name it `screenshot_table.png`.

### 6. Submit via Pull Request

1. Add all three screenshots to a branch named `solution`
2. Commit: `Add PostGIS setup screenshots`
3. Push and open a Pull Request from `solution` → `master`
4. Do NOT merge — leave the PR open for instructor review

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `docker pull postgis/postgis` fails | Make sure Docker Desktop is running and you have an internet connection |
| PgAdmin can't connect | Confirm the container is running with `docker ps`. Check that the port is `25432` (not `5432`) |
| `data_dir` is empty after running | Make sure you included the `-v` flag in your `docker run` command. The directory must be mapped before the container initializes |
| Container starts but crashes immediately | Check that you included `-e POSTGRES_PASSWORD=postgres`. This is required by the image |
| Port 25432 already in use | You may have a previous container running. Use `docker ps` to find it and `docker rm -f CONTAINER_ID` to remove it |
