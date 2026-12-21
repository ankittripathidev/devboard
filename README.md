# DevBoard – DevSecOps CI/CD Pipeline

DevBoard is a three-tier application built with React, Go, and PostgreSQL. It uses GitHub Actions to automate code quality checks, testing, security scanning, Docker image publishing, deployment, and runtime security testing.

## DevSecOps CI/CD Architecture

![DevBoard DevSecOps CI/CD Architecture](frontend/public/diagram.png)


### Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Go |
| Database | PostgreSQL 16 |
| Web Server | Nginx |
| Containerization | Docker |
| Orchestration | Docker Compose |
| CI/CD | GitHub Actions |
| Container Registry | Docker Hub |
| Code Security | CodeQL |
| Secret Scanning | Gitleaks |
| Dependency Scanning | npm audit, govulncheck |
| Dockerfile Linting | Hadolint |
| Image Scanning | Trivy |
| Code Quality & SAST | SonarQube |
| DAST | OWASP ZAP |
| Deployment | AWS EC2 |
| Runner | Self-hosted GitHub Actions Runner |

---

## 1. Application Architecture

DevBoard follows a three-tier architecture.

### Frontend – React + Nginx
- React application built using Vite.
- Nginx serves the production frontend on port 80.
- Proxies `/api/` requests to the Go backend at `http://backend:8080`.

### Backend – Go
- Handles business logic and API requests.
- Connects to PostgreSQL using `POSTGRES_URL`.
- Runs internally on port 8080.

### Database – PostgreSQL
- Uses PostgreSQL 16 Alpine.
- Stores application data.
- Uses a Docker volume for persistent storage.
- Accessible internally through the private Docker network.

**Request Flow:**

Browser → Nginx → React Frontend → Nginx API Proxy → Go Backend → PostgreSQL

---

## 2. Docker Configuration

### 2.1 Backend Dockerfile

Uses a multi-stage build:

**Build stage**
- Uses Go Alpine.
- Downloads dependencies.
- Compiles the Go application into a binary.

**Production stage**
- Copies the compiled binary.
- Runs as a non-root user.
- Exposes port 8080.
- Starts the Go application.

### 2.2 Frontend Dockerfile

Uses a multi-stage build:

**Build stage**
- Uses Node.js 24 Alpine.
- Installs dependencies using `npm ci`.
- Builds the React application using `npm run build`.

**Production stage**
- Uses Nginx Alpine.
- Updates Alpine packages.
- Copies the React build and custom Nginx configuration.
- Serves the frontend on port 80.

### 2.3 Nginx Configuration

Nginx:
- Serves static React files from `/usr/share/nginx/html`.
- Proxies `/api/` requests to `http://backend:8080`.

The backend is resolved through its Docker Compose service name.

### 2.4 Manual Docker Build and Run

Run all commands from the project root directory.

#### Step 1 – Create a Docker Network

Create a network so containers can communicate using their container names.

```bash
docker network create devboard-net
```

#### Step 2 – Build Docker Images

Build the frontend and backend images separately.

```bash
docker build -t devboard-frontend ./frontend
docker build -t devboard-backend ./backend

docker images
```

#### Step 3 – Run PostgreSQL

Start the PostgreSQL database container.

```bash
docker run -d \
  --name postgres \
  --network devboard-net \
  --env-file .env \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16-alpine
```

#### Step 4 – Run the Backend

Start the Go backend and connect it to PostgreSQL using the container name `postgres`.

```bash
docker run -d \
  --name backend \
  --network devboard-net \
  --env-file .env \
  -e PORT=8080 \
  -p 8081:8080 \
  devboard-backend
```

#### Step 5 – Run the Frontend

Nginx serves the application on port 80 and proxies API requests to the backend.

```bash
docker run -d \
  --name frontend \
  --network devboard-net \
  -p 80:80 \
  devboard-frontend
```

#### Step 6 – Open and Test the Application

Open the application:

```text
http://localhost
```

Check backend health:

```bash
curl http://localhost:8081/health
```

Check the application API:

```bash
curl "http://localhost/api/tasks?project_id=1"
```

#### Step 7 – Stop and Clean Up

Remove the running containers and network.

```bash
docker rm -f frontend backend postgres
docker network rm devboard-net
```

The named volume `pgdata` remains available, preserving database data.

### 2.5 Docker Compose

Docker Compose automates the same process: creating networks, building images, starting containers, configuring environment variables, and managing dependencies.

**Services:**

| Service | Responsibility |
|---|---|
| frontend | React + Nginx |
| backend | Go application |
| postgres | PostgreSQL database |

**Networks:**
- `frontend-network`: Frontend and backend.
- `database-network`: Backend and PostgreSQL.

**Storage:**
- `pgdata`: Persistent PostgreSQL data.

**Dependencies:**
- Backend waits for PostgreSQL health check.
- Frontend depends on backend for startup ordering.

**Important Commands:**

Create the environment file if it doesn't already exist:

```bash
cp .env.example .env
```

Update the database password in `.env` before starting.

```bash
# Start services
docker compose up -d --build

# Pull latest images
docker compose pull

# Check containers
docker compose ps

# View logs
docker compose logs -f

# Stop services
docker compose down

# Remove services and volumes
docker compose down -v
```

`docker compose down -v` deletes the database volume and its stored data.

---

## 3. GitHub Actions – DevSecOps Pipeline

The pipeline uses reusable workflows.

**Main workflow:**

`.github/workflows/devSecOps.yml`

**Pipeline Execution Flow:**

1. Code Quality, Testing & CodeQL
2. Secrets Scanning – Gitleaks
3. Dependency Security Scanning
4. Dockerfile Linting & Image Scanning
5. SonarQube Analysis
6. Docker Image Build & Push
7. Deployment to AWS EC2
8. OWASP ZAP DAST Scanning

### Goal 1 – Code Quality, Testing & CodeQL

**Frontend:**
- Setup Node.js 24.
- Install dependencies using `npm ci`.
- Run ESLint and frontend tests.

**Backend:**
- Setup Go.
- Check formatting using `gofmt`.
- Run golangci-lint and `go vet`.
- Execute tests using `go test -v -race ./...`.

**CodeQL:**
- Analyzes JavaScript/TypeScript and Go.
- Performs static security analysis.
- Uploads findings to GitHub Code Scanning.

### Goal 2 – Secrets Scanning

**Tool: Gitleaks**

- Checkout complete Git history using `fetch-depth: 0`.
- Scan repository commits for exposed secrets.
- Detect accidentally committed credentials, tokens, and API keys.

### Goal 3 – Dependency Security Scanning

**Frontend – npm audit**
- Install Node.js dependencies.
- Run `npm audit`.
- Generate a vulnerability report.

**Backend – govulncheck**
- Setup Go.
- Install govulncheck.
- Scan Go dependencies and application packages.

Reports are uploaded as GitHub Actions artifacts.

### Goal 4 – Dockerfile Linting & Image Scanning

**Tools: Hadolint and Trivy**

Uses a matrix strategy for frontend and backend.

**Hadolint:**
- Checks Dockerfile syntax and best practices.

**Docker Build:**
- Builds frontend and backend images.

**Trivy:**
- Scans OS packages and application libraries.
- Checks HIGH and CRITICAL vulnerabilities.
- Ignores vulnerabilities without available fixes.
- Applies the configured failure threshold.

### Goal 5 – SonarQube Analysis

**Tool: SonarQube**

- Connects to the SonarQube server.
- Authenticates using `SONAR_TOKEN`.
- Runs analysis using the configured project properties.
- Reports code quality issues, vulnerabilities, security hotspots, and maintainability findings.

### Goal 6 – Docker Image Build & Push

**Registry: Docker Hub**

Steps:
1. Checkout repository.
2. Authenticate with Docker Hub.
3. Build frontend and backend images.
4. Push images to Docker Hub.

**Image names:**

```text
ankittripathidocker/devboard-frontend:latest
ankittripathidocker/devboard-backend:latest
```

### Goal 7 – Continuous Deployment to AWS EC2

**Runner: Self-hosted GitHub Actions Runner**

Steps:
1. Checkout repository.
2. Use the existing `.env` configuration on EC2.
3. Authenticate with Docker Hub.
4. Pull application images.
5. Deploy using Docker Compose.
6. Verify running containers.

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Do not overwrite an existing production `.env` with `.env.example` during deployment.

### Goal 8 – DAST with OWASP ZAP

**Tool: OWASP ZAP**

Runs after deployment against the live application.

Steps:
1. Wait for the application to become available.
2. Run the ZAP Baseline Scan.
3. Scan for common web security issues.
4. Generate and publish the DAST report.

**Current configuration:** `fail_action: false`, so ZAP findings are reported without automatically failing the workflow.

---

## 4. SonarQube Server Setup on AWS EC2

SonarQube performs code quality analysis and SAST.

### Prerequisites
- Ubuntu EC2 instance.
- Docker installed.
- At least 4 GB RAM as a starting point.
- Port 9000 available.

### Step 1 – Start SonarQube

```bash
docker run -d \
  --name SonarQube-Server \
  --restart always \
  -p 9000:9000 \
  sonarqube:community
```

For long-term use, configure persistent Docker volumes.

### Step 2 – Access SonarQube

```text
http://<EC2_PUBLIC_IP>:9000
```

Allow port 9000 in the EC2 Security Group.

Default credentials:

```text
Username: admin
Password: admin
```

Change the default password after login.

### Step 3 – Generate Token

Navigate to:

`Profile → My Account → Security → Generate Tokens`

Generate and securely store the token.

### Step 4 – Configure GitHub

Navigate to:

`Repository → Settings → Secrets and variables → Actions`

Add:

**Secret:**

```text
SONAR_TOKEN
```

**Variable:**

```text
SONAR_HOST_URL
```

Example:

```text
http://<EC2_PUBLIC_IP>:9000
```

### Step 5 – Configure SonarQube Project

Create `sonar-project.properties` in the repository root:

```properties
sonar.projectKey=devboard
sonar.projectName=DevBoard-DevSecOps
sonar.projectVersion=1.0

sonar.sources=.

sonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/.github/**
```

### Step 6 – GitHub Actions Integration

Create the reusable workflow:

`.github/workflows/sonar-scan.yml`

Configure the scanner with:

```yaml
env:
  SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
```

**Notes:**
- SonarQube must be running before analysis.
- Restrict port 9000 to trusted IP addresses.
- Use an Elastic IP or stable DNS to avoid URL changes.
- Keep the token in GitHub Secrets.

---

## 5. Docker Hub Configuration

Docker Hub stores the frontend and backend images.

### Step 1 – Generate Access Token

Create a Personal Access Token from Docker Hub.

### Step 2 – Configure GitHub

Add the following:

**Secret:**

```text
DOCKERHUB_TOKEN
```

**Variable:**

```text
DOCKERHUB_USERNAME
```

Example:

```text
ankittripathidocker
```

### Step 3 – Image Repositories

```text
devboard-frontend
devboard-backend
```

GitHub Actions uses these credentials to build and push images.

---

## 6. Self-Hosted GitHub Actions Runner on AWS EC2

The self-hosted runner executes deployment jobs directly on EC2 and provides access to its Docker Engine.

### Step 1 – Create Runner in GitHub

Navigate to:

`Repository → Settings → Actions → Runners → New self-hosted runner`

Select:

```text
Operating System: Linux
Architecture: x64
```

### Step 2 – Configure Runner on EC2

Connect to EC2 using SSH and execute the commands provided by GitHub:

1. Create a runner directory.
2. Download and extract the runner.
3. Configure it using the registration command.
4. Set the runner name.
5. Install and start the service.

### Step 3 – Install Docker and Docker Compose

On Ubuntu EC2:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2

sudo systemctl enable docker
sudo systemctl start docker

docker --version
docker compose version
```

### Step 4 – Configure Docker Permissions

Add the Ubuntu user to the Docker group:

```bash
sudo usermod -aG docker ubuntu
```

Restart the runner service after applying the group membership.

Verify:

```bash
groups ubuntu
docker ps
docker compose version
```

### Step 5 – Install Runner Service

From the runner directory:

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

### Step 6 – Verify Runner

Navigate to:

`Settings → Actions → Runners`

Expected runner:

```text
DevBoard-DevSecOps-Runner
```

Status: `Idle / Online`

### Troubleshooting

```bash
sudo ./svc.sh status
sudo ./svc.sh start

journalctl -u <runner-service-name> -f
```

Check EC2 status, internet connectivity, runner registration, service status, and Docker permissions.

**Security:** Docker group membership provides root-level privileges. Restrict runner access to trusted workflows.

---

## 7. GitHub Actions Secrets & Variables

Navigate to:

`Settings → Secrets and variables → Actions`

### Repository Secrets

| Name | Purpose |
|---|---|
| `DOCKERHUB_TOKEN` | Docker Hub authentication |
| `SONAR_TOKEN` | SonarQube authentication |

### Repository Variables

| Name | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `SONAR_HOST_URL` | SonarQube server URL |
| `EC2_HOST` | Deployed application host or URL |

Example:

```text
DOCKERHUB_USERNAME=ankittripathidocker
EC2_HOST=<EC2_PUBLIC_IP>
```

Use the host format expected by your deployment workflow.

`GITHUB_TOKEN` is automatically provided by GitHub Actions and normally does not need to be added manually.

---

## 8. Environment Configuration

The `.env.example` file provides the environment variable template.

```env
# PostgreSQL
POSTGRES_USER=devboard
POSTGRES_PASSWORD=CHANGE_ME
POSTGRES_DB=devboard

# Go Backend
POSTGRES_URL=postgres://devboard:CHANGE_ME@postgres:5432/devboard?sslmode=disable

# Docker Image
IMAGE_TAG=latest
```

Create `.env` only if it doesn't already exist:

```bash
cp .env.example .env
```

Update `CHANGE_ME` with a strong, unique password. Ensure the password in `POSTGRES_URL` matches `POSTGRES_PASSWORD`.

**Security Notes:**
- Keep production credentials out of Git.
- Add `.env` to `.gitignore`.
- Keep `.env` on EC2 in the same directory as the Compose file.
- Keep `.env.example` limited to placeholders or development values.
- Use GitHub Secrets or AWS Secrets Manager for production credentials.

---

## 9. Deployment & Security Considerations

### CI vs CD

**Continuous Integration (CI):**
- Code quality and application testing.
- CodeQL and Gitleaks.
- Dependency scanning.
- Hadolint and Trivy.
- SonarQube analysis.
- Docker image build and publishing.

**Continuous Deployment (CD):**
- Pull Docker images.
- Configure environment variables.
- Deploy using Docker Compose.
- Verify application availability.
- Run OWASP ZAP against the deployed application.

### Security Scanning Overview

| Stage | Tool | Purpose |
|---|---|---|
| Code Quality | ESLint, gofmt, golangci-lint | Code quality |
| Testing | Vitest, Go tests | Application testing |
| Source Security | CodeQL | SAST |
| Secrets | Gitleaks | Secret detection |
| Dependencies | npm audit, govulncheck | Vulnerability scanning |
| Dockerfiles | Hadolint | Dockerfile linting |
| Images | Trivy | Image vulnerability scanning |
| Code Analysis | SonarQube | Quality and SAST |
| Runtime | OWASP ZAP | DAST |

### Operational Notes

1. SonarQube must be accessible before analysis.
2. Docker Hub credentials must be configured before image publishing.
3. The EC2 runner must be online and have Docker permissions.
4. The application must be running before ZAP scanning.
5. Update `EC2_HOST` and `SONAR_HOST_URL` if the EC2 public IP changes.
6. Prefer commit-SHA image tags over relying only on `latest`.
7. Add a timeout to application readiness checks.
8. Keep production database credentials separate from `.env.example`.
9. Review scanner reports, including findings from non-blocking scans.

---

## 10. Final Pipeline Architecture

```text
                 Developer
                     |
                     v
                GitHub Push
                     |
                     v
              GitHub Actions CI
                     |
        +------------+------------+
        |            |            |
        v            v            v
   Code Quality  Gitleaks   Dependency Scan
        |            |            |
        +------------+------------+
                     |
        +------------+------------+
        |            |            |
        v            v            v
      CodeQL     SonarQube     Hadolint
                                  |
                                  v
                                Trivy
                     |
                     v
              CI Security Gates
                     |
                     v
             Docker Build & Push
                     |
                     v
                 Docker Hub
                     |
                     v
            Self-Hosted Runner
                 (AWS EC2)
                     |
                     v
              Docker Compose
                     |
         +-----------+-----------+
         |           |           |
         v           v           v
      Frontend    Backend   PostgreSQL
         |
         v
     Application
         |
         v
      OWASP ZAP
        DAST
         |
         v
    Security Report
```

---

## 11. EC2 Restart – Important Checklist

**Important:** After stopping and starting an EC2 instance, its public IP may change unless an Elastic IP is attached.

### Step 1 – Update GitHub Variables

Navigate to:

`GitHub Repository → Settings → Secrets and variables → Actions → Variables`

Update:

```text
EC2_HOST=<NEW_EC2_PUBLIC_IP>
SONAR_HOST_URL=http://<NEW_EC2_PUBLIC_IP>:9000
```

Use the format expected by your workflow.

### Step 2 – Connect to EC2

```bash
ssh -i <your-key.pem> ubuntu@<NEW_EC2_PUBLIC_IP>
```

### Step 3 – Start the GitHub Actions Runner

Go to the runner directory:

```bash
cd ~/actions-runner
```

If the runner is installed as a service:

```bash
sudo ./svc.sh status
sudo ./svc.sh start
```

If you are running the runner interactively instead of as a service:

```bash
./run.sh
```

**Note:** Use either the service method or `./run.sh`, not both at the same time.

### Step 4 – Check SonarQube

```bash
docker ps
docker start SonarQube-Server
```

If it is already running, no action is needed.

### Step 5 – Verify Application

Go to your application directory:

```bash
cd ~/devops

docker compose ps
docker compose up -d
```

Check application logs if required:

```bash
docker compose logs -f
```

**Remember:**
- Update `EC2_HOST` after the public IP changes.
- Update `SONAR_HOST_URL` after the public IP changes.
- Start the GitHub Actions runner.
- Verify SonarQube and application containers.
- Keep the existing `.env` file and PostgreSQL volume.

### Important EC2 Reminder

1. **EC2 IP Change:** After every EC2 stop/start, update these GitHub repository secrets:
   - `EC2_HOST`
   - `SONAR_HOST_URL`

2. **Start GitHub Runner:** After starting EC2, go to the runner directory and execute:
   ```bash
   ./run.sh
   ```

3. **Check SonarQube Container:**
   ```bash
   docker ps -a
   ```
   - Running → Continue.
   - Stopped → Start the container.
   - Deleted → Recreate the SonarQube container. & update  `SONAR_TOKEN` in Project Secrets & variable


**Recommendation:** Attach an Elastic IP to EC2 to avoid updating GitHub variables after every stop/start.

---

## Project Objective

Build an automated DevSecOps CI/CD pipeline that integrates code quality, testing, security scanning, Docker image publishing, AWS EC2 deployment, and runtime security testing throughout the software delivery lifecycle.

=========================================================================================================
## Install SonarQube on EC2
To run your own self-hosted SonarQube server on your AWS EC2 instance:

- Your EC2 Instance Must have atleast 4Gb RAM

1. **Start the SonarQube Container**:
   Ensure Docker is installed on your EC2 instance, then run:

   ```bash
   docker run -d --name SonarQube-Server -p 9000:9000 sonarqube:community
   ```

2. **Access the Web Interface**:
   - Make sure port `9000` is open in your **AWS EC2 Security Group** inbound rules.
   - Access `http://<YOUR_EC2_PUBLIC_IP>:9000` in your browser.
   - Log in using default credentials: Username: `admin` / Password: `admin` (you will be prompted to change it)
   - Create New Password: `SonarQube@12345`

### How to configure SonarQube Secrets
To enable SonarQube scanning in your GitHub Actions pipeline:

1. **Get the Host URL**:
   - If using a self-hosted instance, your `SONAR_HOST_URL` is the URL where SonarQube is hosted (e.g., `http://your-sonarqube-ip:9000`).
   - If using SonarCloud, use `https://sonarcloud.io`.

2. **Generate a SonarQube Token**:
   - In SonarQube: Go to your **Profile (User Icon) > My Account > Security**.
   - Under **Generate Tokens**, enter a token name, select the **User Token** type, and click **Generate**.
   - Copy the generated token string.

3. **Add Secrets to GitHub**:
   - Go to your GitHub Repository settings.
   - Navigate to **Settings > Secrets and variables > Actions**.
   - Under **Secrets**, Add New Repository Secrets.
     - `SONAR_TOKEN`: Paste the SonarQube token you copied.

   - Under **Variables**, Add New Repository Variables.
     - `SONAR_HOST_URL`: Paste your SonarQube server URL.

4. **Create a file name sonar-project-properties at root folder/project**
- Add Some of Your Project Information 

5. **Create Sonar-scan.yml file**
- Follow Documentation of SonarQube for GitHub Actions


# Notes to Remember:
- When you stopped & start your EC2 Instance Again, You need to update the `SONAR_HOST_URL` Every time.
- Example: `http://your-sonarqube-ip:9000`


