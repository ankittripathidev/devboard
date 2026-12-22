# SonarQube Setup & Self-Hosted Runner

## 1. Generate SonarQube Token

- Connect to EC2 via SSH.
- Run SonarQube container:

```bash
docker run -d --name SonarQube-Server \
-e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
-p 9000:9000 sonarqube:latest
```

- Allow inbound port `9000` in EC2 Security Group.
- Open `http://EC2-IP:9000`.
- Login: `admin / admin`.
- Change the default password.
- Navigate to **My Account → Security → Generate Token**.
- Select `User Token` and generate the token.

## 2. Configure GitHub Secrets & Variables

Go to **GitHub Repository → Settings → Secrets and variables → Actions**.

**Repository Secrets:**
- `SONAR_TOKEN` – Generated SonarQube token.

**Repository Variables:**
- `SONAR_HOST_URL` – `http://EC2-IP:9000`

## 3. Configure Self-Hosted Runner

- Go to **Repository → Settings → Actions → Runners**.
- Click **New self-hosted runner**.
- Select Linux and follow the provided EC2 setup commands.
- Configure the runner and verify its status is **Idle**.

## 4. Run Self-Hosted Runner

Navigate to the runner directory on EC2:

```bash
./run.sh
```

Update the deployment workflow:

```yaml
runs-on: self-hosted
```

## 5. Deploy

- Push code to GitHub.
- GitHub Actions will execute the deployment job on your EC2 self-hosted runner.

**Important:** After restarting EC2, check its public IP and update `EC2_HOST` and `SONAR_HOST_URL` in GitHub if the IP changes. Start the runner again using `./run.sh`.
