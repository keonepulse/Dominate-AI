# DealCrest

DealCrest is an open-source CRM built for high-ticket B2B sales. It is designed for businesses where every deal counts — long sales cycles, account-based selling, and high-value relationships. Whether you're a tech company managing SaaS clients or a consultancy nurturing strategic partnerships, DealCrest keeps your team organized and helps close deals faster.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [CLI Tools](#cli-tools)
- [Local Development Setup](#local-development-setup)
- [Production Setup](#production-setup)
- [Invite Flow](#invite-flow)
- [Database Initialization](#database-initialization)
- [Documentation Site](#documentation-site)
- [License](#license)

## Features

- **Lead Management** — organize and track leads with ease, ensuring no potential opportunity is overlooked.
- **Deal Pipelines** — visualize your sales process and monitor the progress of every deal.
- **Follow-Up Scheduling** — set reminders to follow up with prospects at the right time, so you never miss a touchpoint.
- **Account Tracking** — manage and view key details of all your accounts in one place for better relationship building.
- **Task Management** — stay on top of your to-dos with an intuitive task manager built for sales workflows.
- **Analytics & Graphs** — lead-source breakdowns and pipeline statistics for data-driven selling.
- **Real-Time Updates** — live collaboration powered by WebSockets.
- **Customizable CRM** — fully open source, giving you the flexibility to tailor features to your unique business needs.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Redux, SASS, Tailwind CSS, Chakra UI |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Cache / Sessions | Redis |
| File Storage | MinIO (S3-compatible) |
| Real-Time | Socket.io |
| Auth | JWT |
| API Docs | Swagger / Postman |
| Infrastructure | Docker, Nginx, Prometheus |
| Docs Site | Docusaurus |

## Architecture

```
┌────────────────┐    REST + WebSockets    ┌────────────────┐        ┌────────────────┐
│    Frontend    │ ──────────────────────► │    Backend     │ ─────► │    MongoDB     │
│ React + Redux  │ ◄────────────────────── │    Express     │ ◄───── │                │
└────────────────┘                         └───┬────────┬───┘        └────────────────┘
                                               │        │
                                               ▼        ▼
                                        ┌──────────┐  ┌──────────────┐
                                        │  Redis   │  │    MinIO     │
                                        │  cache   │  │ (S3 storage) │
                                        └──────────┘  └──────────────┘
```

- The Express backend exposes REST APIs (`/api/*`), public endpoints for the invite flow, and Socket.io channels for real-time updates.
- MongoDB stores CRM data (leads, deals, accounts, tasks); Redis handles caching and sessions; MinIO provides S3-compatible file storage.
- A scheduler service handles reminders and recurring jobs.
- Nginx serves the built frontend and proxies API traffic in production.

## Project Structure

```
.
├── backend/            # Express API, services, schemas, scheduler
│   ├── api/            # Routes, models, schemas, services, integrations
│   ├── common/         # Shared constants and utilities
│   ├── config/         # Configuration and local container scripts
│   └── schedular/      # Scheduled jobs service
├── frontend/           # React application
├── cli-code/           # CLI tool source
├── cli-binaries/       # Prebuilt CLI binaries (Windows, macOS, Linux)
├── docs/               # Docusaurus documentation site
├── e2e/                # End-to-end tests
├── nginx/              # Nginx configuration
├── docker-compose.yaml # Container orchestration
└── TASKS.md            # Engineering task list
```

## CLI Tools

DealCrest ships command-line tools for managing your development environment, available in the `cli-binaries` directory for Windows, macOS, and Linux.

### Installation

**Windows**

1. Get `dominate-cli-win.exe` from the `cli-binaries` directory.
2. Add the binary's location to your system `PATH` (or move it to a directory already in `PATH`).
3. Run:

   ```batch
   dominate-cli-win.exe help
   ```

**macOS**

```bash
chmod +x dominate-cli-macos
sudo mv dominate-cli-macos /usr/local/bin/dominate-cli
dominate-cli help
```

**Linux**

```bash
chmod +x dominate-cli-linux
sudo mv dominate-cli-linux /usr/local/bin/dominate-cli
dominate-cli help
```

### Available Commands

| Command | Description |
|---|---|
| `start` | Start the backend locally |
| `stop` | Stop the backend |
| `install` | Pull the latest backend code |
| `logs` | View logs of the running backend containers |
| `help` | Display help information |

## Local Development Setup

### Option 1: Manual Setup

1. Install **NVM** and set up **Node.js** version `16.20.2`.
2. Install system dependencies: `build-essential`, `node-gyp`.
3. Install `concurrently` globally:

   ```bash
   npm install -g concurrently
   ```

4. Start the required services using Docker:

   - MongoDB (port `27017`)
   - Redis (port `6379`)
   - MinIO (ports `9000` and `9001`)

   Example command to run MinIO:

   ```bash
   docker run -d --name minio -p 9000:9000 -p 9001:9001 \
     -e "MINIO_ROOT_USER=minioadmin" \
     -e "MINIO_ROOT_PASSWORD=minioadmin" \
     bitnami/minio:latest
   ```

5. Access the MinIO web console at `http://localhost:9001` (username `minioadmin`, password `minioadmin`).
6. From the `backend` directory, run the local server:

   ```bash
   npm run local
   ```

7. Verify the logs show successful connections to MongoDB and Redis. If you see S3 or socket hang-up errors, check the MinIO configuration.

### Option 2: Automated Script

```bash
cd backend
chmod +x config/local_containers_setup/start_containers.sh
./config/local_containers_setup/start_containers.sh

# When finished:
chmod +x config/local_containers_setup/cleanup_containers.sh
./config/local_containers_setup/cleanup_containers.sh
```

### Option 3: Docker Compose

```bash
cd backend
docker-compose -f docker-compose-dev.yml up -d

# Scale the service:
docker-compose -f docker-compose-dev.yml up --scale dominate=3 -d

# Stop and clean up:
docker-compose -f docker-compose-dev.yml down
```

This starts MongoDB, Redis, MinIO, and the Node.js project inside Docker containers.

### Frontend

1. Ensure Redis and MongoDB are running in the background.
2. From the `frontend` directory:

   ```bash
   npm install --legacy-peer-deps
   npm run start
   ```

3. Open `http://localhost:3000` in your browser.

## Production Setup

1. Install Docker and Docker Compose.
2. Copy the frontend `dist` folder to `/var/dominate/dist/dominate-frontend/`.
3. Build and start the production environment:

   ```bash
   docker-compose build
   docker-compose up --scale dominate=2 -d
   ```

## Invite Flow

1. Send an invite using the `POST /api/users/invite` API:

   ```json
   {
     "recipients": ["email1@example.com", "email2@example.com"]
   }
   ```

2. Recipients receive an invite email with a link.
3. The invite link leads to a page where the user verifies their invite via the `GET /public/authCode/verify` API.
4. Upon successful verification, a new user is created using the `POST /public/user` API with the necessary details.

## Database Initialization

1. Ensure MongoDB is installed and running.
2. Execute the initialization script:

   ```bash
   ./scripts/init_dominate.js
   ```

## Documentation Site

A Docusaurus documentation site lives in `docs/`:

```bash
cd docs
npm install
npm run start
```

## License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.
