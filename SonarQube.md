## CI/CD — DevSecOps
The repository contains GitHub Actions Workflows configured with SonarQube (SAST) and OWASP ZAP (DAST) Scanning.

### How to Install and Set Up SonarQube on EC2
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


