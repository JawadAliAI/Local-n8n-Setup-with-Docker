# Local n8n Setup with Docker

This repository contains a simple and efficient setup to run [n8n](https://n8n.io/) locally using Docker. n8n is a powerful workflow automation tool that allows you to connect apps and automate tasks.

## Prerequisites

Before you begin, ensure you have the following installed on your machine:

*   **Docker Desktop**: Download and install it from [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/).

## Getting Started

### 1. Clone the Repository

If you haven't already, clone this repository to your local machine:

```bash
git clone <your-repo-url>
cd n8n-local-docker
```

### 2. Run n8n

Open your terminal (PowerShell, Command Prompt, or Terminal) in the project directory and run:

```bash
docker compose up -d
```

This command downloads the necessary n8n image and starts the container in the background (detached mode).

### 3. Access n8n

Once the container is running, open your web browser and go to:

**[http://localhost:5678](http://localhost:5678)**

*   **First Run**: You will be asked to set up an owner account (email and password). This is local to your machine.

## Stopping n8n

To stop the n8n container, run:

```bash
docker compose down
```

## Data Persistence

This setup uses a Docker **named volume** (`n8n_storage`) to persist your data.
*   Your workflows, credentials, and execution history are saved in this volume.
*   Even if you stop or remove the container (`docker compose down`), your data remains safe.
*   To completely reset everything (WARNING: this deletes all your workflows), you would run `docker compose down -v`.

## Upgrading n8n

To update to the latest version of n8n:

1.  Pull the latest image:
    ```bash
    docker compose pull
    ```
2.  Restart the container:
    ```bash
    docker compose up -d
    ```

## License

n8n is **fair-code distributed**.
*   **Free for personal use**: You can use it for yourself, your internal business tasks, and non-commercial projects for free.
*   **Commercial use**: If you plan to sell n8n hosting or use it in a way that competes with n8n, you need a commercial license.

See [n8n's license page](https://n8n.io/license) for more details.
