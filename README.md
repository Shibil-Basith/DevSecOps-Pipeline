# DevSecOps CI/CD Pipeline Using Jenkins, SonarQube and Trivy

## 1. Project Overview

This practical builds a security-gated CI/CD pipeline using **one Ubuntu EC2 instance**. Jenkins, Docker, Trivy and the SonarQube container all run on this same instance. No separate Jenkins agent or application server is required.

The pipeline performs:

1. **SAST with SonarQube** – analyzes application source code.
2. **SonarQube Quality Gate** – decides whether the analysis meets the configured conditions.
3. **Docker build** – builds the application image locally.
4. **Image scanning with Trivy** – checks the image for known vulnerabilities.
5. **Docker Hub push** – publishes the image only when both security checks pass.

SCA using `pip-audit` is not part of this practical.

## 2. Architecture

```text
                         One Ubuntu EC2 instance
+----------------------------------------------------------------+
|                                                                |
|  Jenkins (port 8080)                                           |
|       |                                                        |
|       +--> Checkout source from GitHub                         |
|       |                                                        |
|       +--> SonarScanner --> SonarQube container (port 9000)    |
|       |                         |                              |
|       |                         +--> Quality Gate result       |
|       |                                                        |
|       +--> Docker build --> Trivy image scan                   |
|       |                                                        |
|       +--> Push image -----------------------------------------+----> Docker Hub
|                                                                |
+----------------------------------------------------------------+
```

## 3. Prerequisites

- AWS account and an Ubuntu EC2 instance.
- GitHub account and a repository for the application.
- Docker Hub account and a personal access token.
- SSH key pair to connect to EC2.

### EC2 sizing

Use an instance with **at least 8 GiB RAM** as a practical starting point for running Jenkins and SonarQube together. Larger projects or concurrent builds may need more memory. Allocate at least 30 GiB of disk space and monitor disk usage.

### Security group

Add inbound rules, restricting access to your own IP wherever possible:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | My IP | EC2 administration |
| Custom TCP | 8080 | My IP | Jenkins UI and webhook |
| Custom TCP | 9000 | My IP | SonarQube UI |

Port 5000 is not needed for the pipeline. Add it only if you later want to access the sample application from outside the instance.

## 4. Connect to EC2 and Update Ubuntu

```bash
ssh -i devsecops-key.pem ubuntu@YOUR_EC2_PUBLIC_IP

sudo apt update
sudo apt upgrade -y
```

## 5. Install Java for Jenkins

Install Java 21:

```bash
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

## 6. Install Jenkins

Add the Jenkins repository key and package source:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
```

Start Jenkins and enable it at boot:

```bash
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

Get the initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open Jenkins:

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

Enter the initial password, install the suggested plugins, and create the administrator account.

## 7. Install Docker

Install Docker Engine from Ubuntu's package repository for this lab:

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
docker --version
sudo docker run --rm hello-world
```

Allow Jenkins to access Docker:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo reboot
```

Verify access as the Jenkins user:

```bash
sudo -u jenkins docker ps
```

If this reports a permission error, confirm that the Jenkins service has picked up the `docker` supplementary group. Restart Jenkins and check:

```bash
sudo systemctl show jenkins -p SupplementaryGroups
```

> **Security warning:** Membership in the Docker group effectively grants root-level control of the host. This is acceptable only for a controlled lab server. Protect Jenkins access and do not expose it publicly without appropriate controls.

## 8. Install Trivy

Install the required packages and add the official Trivy APT repository:

```bash
sudo apt install -y wget apt-transport-https gnupg

wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/trivy.gpg

echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" \
  | sudo tee /etc/apt/sources.list.d/trivy.list

sudo apt update
sudo apt install -y trivy
trivy --version
```

Download the vulnerability database as the Jenkins user:

```bash
cd /tmp && sudo -u jenkins trivy image --download-db-only
```

Trivy can also update its database automatically during a scan. The Jenkins user must be able to write to Trivy's cache directory.

## 9. Configure SonarQube Kernel Requirements

SonarQube uses Elasticsearch internally. Configure the required Linux kernel settings:

```bash
sudo tee /etc/sysctl.d/99-sonarqube.conf > /dev/null <<'EOF'
vm.max_map_count=524288
fs.file-max=131072
```
Make the kernel settings permanent:

```bash
sudo tee /etc/sysctl.d/99-sonarqube.conf > /dev/null <<'SYSCTL_EOF'
vm.max_map_count=524288
fs.file-max=131072
SYSCTL_EOF
sudo sysctl --system
```

Verify:

```bash
sysctl vm.max_map_count
sysctl fs.file-max
```

## 10. Run SonarQube Using Docker

Pull the Community Build image:

```bash
sudo docker pull sonarqube:community
```

Run SonarQube:

```bash
sudo docker run -d \
  --name sonarqube \
  --restart unless-stopped \
  --add-host=host.docker.internal:host-gateway \
  -p 9000:9000 \
  sonarqube:community
```

Check the container and logs:

```bash
sudo docker ps
sudo docker logs -f sonarqube
```

Wait for SonarQube to finish starting. Press `Ctrl+C` to leave the log view; this does not stop the container.

Open `http://YOUR_EC2_PUBLIC_IP:9000`.

Initial credentials:

```text
Username: admin
Password: admin
```

Change the default password when prompted.

> **Lab limitation:** This simple container command uses SonarQube's embedded database and does not configure persistent volumes. It is intended for a disposable learning environment, not production. For a longer-lived installation, configure supported PostgreSQL storage and persistent volumes. Check the current SonarQube system requirements for the selected image version.

## 11. Create a SonarQube Project

1. Open SonarQube and sign in.
2. Go to **Projects** and select **Create Project**.
3. Choose **Manually**.
4. Enter these example values:

| Field | Value |
|---|---|
| Display name | Python DevSecOps Demo |
| Project key | `python-devsecops-demo` |
| Main branch | `main` |

5. Create the project.

The project key must match `SONAR_PROJECT_KEY` in the Jenkinsfile.

## 12. Generate a SonarQube Token

Jenkins needs a token to submit analysis to SonarQube.

1. In SonarQube, open your profile menu.
2. Select **My Account** → **Security**.
3. Enter a token name, such as `jenkins-token`.
4. Generate a token with suitable analysis permissions. If project-scoped tokens are available, prefer one limited to this project.
5. Copy the token immediately and store it securely.

Do not put this token in the Git repository or Jenkinsfile.

## 13. Create a Quality Gate

A Quality Gate is a set of conditions SonarQube evaluates after analysis. The pipeline stops if the Quality Gate fails.

1. Open **Quality Gates** in SonarQube.
2. Create a gate named `DevSecOps Quality Gate`.
3. Add a condition for **New Vulnerabilities**: fail when the value is greater than `0`.
4. Optionally add conditions for new bugs and security hotspot review, according to your exercise requirements.
5. Open the Quality Gate's project assignment section and assign it to `Python DevSecOps Demo`.

Example condition:

| Metric | Operator | Threshold |
|---|---|---:|
| New Vulnerabilities | is greater than | 0 |

Available metrics depend on the SonarQube edition and version. Conditions on **New Code** are evaluated against the project's configured New Code definition. Check the project overview after the first analysis.

## 14. Configure the SonarQube Webhook

The Jenkins `waitForQualityGate` step waits for SonarQube to report the completed Quality Gate result. A webhook sends that result to Jenkins.

1. In SonarQube, open **Administration** → **Configuration** → **Webhooks**.
2. Add a webhook named `Jenkins`.
3. Set its URL to:

```text
http://host.docker.internal:8080/sonarqube-webhook/
```

4. Save it.

Why this address?

- Jenkins runs directly on the Ubuntu EC2 host.
- SonarQube runs inside a Docker container.
- `localhost` inside the SonarQube container refers to the container, not the EC2 host.
- The `--add-host=host.docker.internal:host-gateway` option used when starting SonarQube lets the container reach services on the host.

The SonarQube container must be able to connect to the host on port 8080. If Jenkins uses a reverse proxy, context path, or webhook authentication, adjust the URL and configuration accordingly.

## 15. Install Jenkins Plugins

Open `http://YOUR_EC2_PUBLIC_IP:8080`.

Go to **Manage Jenkins** → **Plugins** → **Available plugins** and install:

- SonarQube Scanner
- Pipeline
- Credentials Binding

Restart Jenkins if requested.

## 16. Add the SonarQube Token to Jenkins Credentials

1. In Jenkins, go to **Manage Jenkins** → **Credentials**.
2. Open **System** → **Global credentials**.
3. Select **Add Credentials**.
4. Choose **Secret text**.
5. Paste the SonarQube token into the Secret field.
6. Set the ID to `sonar-token`.
7. Save.

## 17. Configure SonarQube Server in Jenkins

1. Go to **Manage Jenkins** → **System**.
2. Find **SonarQube servers**.
3. Add a server with these values:

| Setting | Value |
|---|---|
| Name | `SonarQube` |
| Server URL | `http://localhost:9000` |
| Server authentication token | Select `sonar-token` |

4. Save.

Jenkins uses `localhost:9000` because Jenkins runs directly on the EC2 host and SonarQube publishes container port 9000 to the host.

## 18. Configure SonarQube Scanner Tool in Jenkins

1. Go to **Manage Jenkins** → **Tools**.
2. Find **SonarQube Scanner installations**.
3. Add an installation named `SonarScanner`.
4. Enable automatic installation and select an available scanner version if offered.
5. Save.

The name must match the `tools` section in the Jenkinsfile.

## 19. Add Docker Hub Credentials to Jenkins

### Create a Docker Hub access token

1. Sign in to Docker Hub.
2. Open **Account Settings** → **Personal access tokens**.
3. Create a token with permission to push to your repository.
4. Copy the token.

### Store credentials in Jenkins

1. Go to **Manage Jenkins** → **Credentials** → **System** → **Global credentials**.
2. Select **Add Credentials**.
3. Choose **Username with password**.
4. Enter:

| Field | Value |
|---|---|
| Username | Your Docker Hub username |
| Password | Docker Hub access token |
| ID | `dockerhub-creds` |
| Description | Docker Hub credentials |

5. Save.

## 20. Create the Python Application Repository

Create a GitHub repository named `python-devsecops-demo` and add these files in its root directory:

```text
python-devsecops-demo/
├── app.py
├── requirements.txt
├── Dockerfile
└── Jenkinsfile
```

### `app.py`

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "DevSecOps Pipeline Demo"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### `requirements.txt`

```text
Flask==3.0.3
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000
CMD ["python", "app.py"]
```

Push these files to the `main` branch of your GitHub repository.

## 21. Create the Jenkinsfile

Create a file named `Jenkinsfile` in the root of the repository:

```groovy
pipeline {
    agent any

    tools {
        sonarScanner 'SonarScanner'
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_REPO = 'YOUR_DOCKERHUB_USERNAME/python-devsecops-demo'
        IMAGE_TAG = "${BUILD_NUMBER}"
        SONAR_PROJECT_KEY = 'python-devsecops-demo'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('SAST - SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        sonar-scanner \\
                          -Dsonar.projectKey=$SONAR_PROJECT_KEY \\
                          -Dsonar.sources=. \\
                          -Dsonar.exclusions=**/__pycache__/** \\
                          -Dsonar.sourceEncoding=UTF-8
                    '''
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \\
                      -t $DOCKERHUB_REPO:$IMAGE_TAG \\
                      -t $DOCKERHUB_REPO:latest .
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    echo "Starting Trivy image scan..."
                    trivy image \\
                      --exit-code 1 \\
                      --severity HIGH,CRITICAL \\
                      --no-progress \\
                      $DOCKERHUB_REPO:$IMAGE_TAG
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login \\
                          --username "$DOCKER_USER" \\
                          --password-stdin

                        docker push $DOCKERHUB_REPO:$IMAGE_TAG
                        docker push $DOCKERHUB_REPO:latest
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'All security checks passed. Image pushed successfully.'
        }
        failure {
            echo 'Pipeline failed. The image was not pushed by this pipeline.'
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
```

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username before committing the Jenkinsfile.

### Important Jenkinsfile notes

- `checkout scm` checks out the repository configured in the Jenkins job.
- `withSonarQubeEnv('SonarQube')` loads the SonarQube server configuration saved in Jenkins.
- `sonar-scanner` submits the source analysis to SonarQube.
- `waitForQualityGate abortPipeline: true` waits for the webhook result and fails the pipeline if the gate fails.
- `--exit-code 1` makes Trivy return a failing exit code when it finds vulnerabilities in the selected severity levels.
- `--severity HIGH,CRITICAL` makes HIGH and CRITICAL findings fail this scan. Other severities do not fail it.
- `--no-progress` disables progress display; it does not skip or shorten the scan.
- `set +x` disables shell command tracing in the credential-handling block. Jenkins also masks bound credentials, but secrets should never be printed.
- `--password-stdin` passes the Docker Hub token through standard input rather than as a command-line password argument.
- `docker image prune -f` removes dangling images. `|| true` prevents a cleanup error from changing the pipeline result.

## 22. Create the Jenkins Pipeline Job

1. Open the Jenkins dashboard.
2. Select **New Item**.
3. Enter the job name `python-devsecops-pipeline`.
4. Select **Pipeline** and click OK.
5. Scroll to the Pipeline section.
6. Set **Definition** to `Pipeline script from SCM`.
7. Set SCM to `Git`.
8. Enter your GitHub repository URL, for example:

```text
https://github.com/YOUR_GITHUB_USERNAME/python-devsecops-demo.git
```

9. Set the branch specifier to `*/main`.
10. Set Script Path to `Jenkinsfile`.
11. Save.

If the GitHub repository is private, configure Git credentials in Jenkins and select them in the job configuration.

## 23. Execute the Pipeline

1. Open the Jenkins pipeline job.
2. Select **Build Now**.
3. Open the running build.
4. Select **Console Output** to see the commands and scan results.

Expected stage order:

```text
Checkout
    |
    v
SAST - SonarQube
    |
    v
SonarQube Quality Gate
    |
    v
Docker Build
    |
    v
Trivy Image Scan
    |
    v
Push to Docker Hub
```

## 24. Test the Three Outcomes

### Scenario A: Both scans pass

```text
Checkout                  SUCCESS
SAST - SonarQube          SUCCESS
SonarQube Quality Gate    SUCCESS
Docker Build              SUCCESS
Trivy Image Scan          SUCCESS
Push to Docker Hub        SUCCESS
```

The image is pushed with both the Jenkins build number and `latest` tags.

### Scenario B: SonarQube Quality Gate fails

```text
Checkout                  SUCCESS
SAST - SonarQube          SUCCESS
SonarQube Quality Gate    FAILURE
Docker Build              SKIPPED
Trivy Image Scan          SKIPPED
Push to Docker Hub        SKIPPED
```

The scanner can complete successfully while the Quality Gate fails. The scanner submits the analysis; the Quality Gate evaluates it.

### Scenario C: Trivy finds HIGH or CRITICAL vulnerabilities

```text
Checkout                  SUCCESS
SAST - SonarQube          SUCCESS
SonarQube Quality Gate    SUCCESS
Docker Build              SUCCESS
Trivy Image Scan          FAILURE
Push to Docker Hub        SKIPPED
```

The image exists locally on EC2 but is not pushed by this pipeline.

## 25. Verify the Docker Hub Image

After a successful build, open Docker Hub and find your repository. You should see tags similar to:

```text
YOUR_DOCKERHUB_USERNAME/python-devsecops-demo:1
YOUR_DOCKERHUB_USERNAME/python-devsecops-demo:latest
```

The numeric tag is the Jenkins build number.

Pull the image on EC2:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/python-devsecops-demo:latest
```

Run it locally:

```bash
docker run -d \\
  --name python-app \\
  -p 5000:5000 \\
  YOUR_DOCKERHUB_USERNAME/python-devsecops-demo:latest
```

Test the application from the EC2 host:

```bash
curl http://localhost:5000
```

Expected response:

```text
DevSecOps Pipeline Demo
```

Stop and remove the test container:

```bash
docker rm -f python-app
```

## 26. Troubleshooting

### SonarQube container is not starting

```bash
docker ps -a
docker logs sonarqube
sysctl vm.max_map_count
```

Check the logs, memory availability and kernel settings. SonarQube may fail to start if the host does not meet its system requirements.

### Jenkins cannot run Docker commands

```bash
sudo -u jenkins docker ps
sudo systemctl show jenkins -p SupplementaryGroups
```

Confirm Jenkins is in the Docker group and restart the service if required.

### SonarScanner command is not found

Check **Manage Jenkins → Tools → SonarQube Scanner installations**. Confirm the installation name is exactly `SonarScanner` and matches the Jenkinsfile.

### Quality Gate stage times out

Check that:

1. SonarQube is running and analysis has completed.
2. The SonarQube server configured in Jenkins is named `SonarQube`.
3. The webhook URL is `http://host.docker.internal:8080/sonarqube-webhook/`.
4. The SonarQube container can reach the Jenkins host on port 8080.
5. The webhook delivery status in SonarQube shows successful delivery.

### Trivy command is not found

```bash
trivy --version
sudo -u jenkins trivy --version
```

Make sure Trivy is installed in a location available to the Jenkins service and that the Jenkins user can access its cache directory.

### Docker Hub push fails

Check that:

- The Jenkins credential ID is `dockerhub-creds`.
- The username and access token are correct.
- The Docker Hub repository name is correct.
- The access token has permission to push images.

## 27. Final Outcome

This practical demonstrates how to integrate security checks into a CI/CD pipeline using one Ubuntu EC2 instance.

| Stage | Tool | Responsibility |
|---|---|---|
| Source analysis | SonarQube | Analyze source code for issues |
| Quality decision | SonarQube Quality Gate | Pass or fail the source analysis |
| Image creation | Docker | Build the application image |
| Image security | Trivy | Scan for known image vulnerabilities |
| Image publishing | Docker Hub | Store the image after successful checks |

**Final rule:** The Docker image is pushed to Docker Hub only when the SonarQube Quality Gate passes and the Trivy scan finds no HIGH or CRITICAL vulnerabilities under the configured policy.

This demonstrates the DevSecOps principle of integrating security into the software delivery process rather than treating it as a final step after deployment.
