# CI/CD Pipeline with Jenkins & Docker (Elevate Labs DevOps Internship – Task 2)

This repository demonstrates an end-to-end automated **CI/CD Pipeline** built using **Jenkins**, **GitHub**, and **Docker** on a **CentOS Stream 9** virtual machine. Whenever source code changes are detected in the GitHub repository, Jenkins automatically checks out the code, validates project files, builds a Docker image for the Node.js application, and pushes the image to **Docker Hub**.

---

## Project Overview

- **Author:** Muhammad Samar
- **GitHub Repository:** `muhammadsamar1042/elevate-devops-task2-jenkins`
- **Docker Hub Image:** `muhammadsamar/jenkins-demo-app:latest`
- **Host Environment:** CentOS Stream 9 VM (`192.168.223.129`)
- **Tech Stack:** Node.js, Docker, Jenkins, Java 21, Git, CentOS Linux (`dnf`, `systemd`, `firewalld`)

---

## Architecture & Workflow

1. **Developer Push:** Code and pipeline definitions (`index.js`, `package.json`, `Dockerfile`, `Jenkinsfile`) are pushed to the `main` branch on GitHub.
2. **SCM Polling:** Jenkins polls the GitHub repository every 2 minutes (`H/2 * * * *`) for new commits.
3. **Checkout Stage:** Jenkins clones the repository into its workspace (`/var/lib/jenkins/workspace/elevate-task2-pipeline`).
4. **Test Stage:** Runs basic file integrity verification (`package.json` and `Dockerfile`).
5. **Build Stage:** Builds a lightweight Docker image (`muhammadsamar/jenkins-demo-app:latest`) using `node:20-alpine`.
6. **Deploy Stage:** Authenticates securely with Docker Hub using stored Jenkins credentials (`dockerhub-creds`) and pushes the built image to Docker Hub.

---

## Step-by-Step Implementation (A to Z)

### Phase 1: CentOS VM Preparation & Java 21 Installation

Jenkins requires Java to run. On the CentOS Stream 9 VM (`192.168.223.129`), system packages were updated and OpenJDK 21 was installed:

```bash
sudo dnf update -y
sudo dnf install -y java-21-openjdk java-21-openjdk-devel git
java -version
```

---

### Phase 2: Jenkins Installation, Firewall Configuration & Account Setup

1. **Added the official Jenkins repository and installed Jenkins:**
   ```bash
   sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
   sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
   sudo dnf install -y jenkins
   ```

2. **Enabled and started the Jenkins service:**
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now jenkins
   sudo systemctl status jenkins
   ```

3. **Opened port `8080` in the CentOS firewall so Jenkins could be accessed from the host browser:**
   ```bash
   sudo firewall-cmd --add-port=8080/tcp --permanent
   sudo firewall-cmd --reload
   sudo firewall-cmd --list-ports
   ```

4. **Unlocked Jenkins & Created Admin Account:**
   - Retrieved the initial administrator password from the VM:
     ```bash
     sudo cat /var/lib/jenkins/secrets/initialAdminPassword
     ```
   - Opened `[http://192.168.223.129:8080](http://192.168.223.129:8080/)` in Google Chrome.
   - Entered the initial admin password, selected **Install suggested plugins**, created the primary admin user account (**Muhammad Samar**), and completed the Jenkins instance URL configuration (`[http://192.168.223.129:8080/](http://192.168.223.129:8080/)`).

---

### Phase 3: Docker Engine Setup & Jenkins Permission Configuration

To allow Jenkins pipelines to execute `docker build`, `docker login`, and `docker push` without permission errors:

1. **Configured Docker repository and installed Docker Engine:**
   ```bash
   sudo dnf install -y dnf-plugins-core
   sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   sudo dnf install -y docker-ce docker-ce-cli containerd.io
   ```

2. **Started Docker and granted `jenkins` user access to the Docker daemon:**
   ```bash
   sudo systemctl enable --now docker
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   ```

3. **Verified Docker access for the `jenkins` user:**
   ```bash
   sudo -u jenkins docker ps
   ```

---

### Phase 4: Repository Structure & Application Files

Created the public GitHub repository **`elevate-devops-task2-jenkins`** containing the following files:

```text
elevate-devops-task2-jenkins/
├── Dockerfile       # Multi-step container build instructions using node:20-alpine
├── Jenkinsfile      # Declarative CI/CD pipeline script
├── index.js         # Lightweight Node.js HTTP server listening on port 3000
├── package.json     # Project metadata and scripts
└── README.md        # Complete project documentation
```

- **`index.js`:** Runs an HTTP server on port `3000` returning `"Hello from Jenkins + Docker CI/CD Pipeline!"`.
- **`Dockerfile`:** Uses `node:20-alpine`, installs production dependencies, exposes port `3000`, and starts the app via `npm start`.
- **`Jenkinsfile`:** Defines four declarative stages (`Checkout`, `Test`, `Build`, `Deploy`) along with `post` success/failure notifications.

---

### Phase 5: Docker Hub Credentials & Jenkins Pipeline Job Configuration

1. **Stored Docker Hub Credentials in Jenkins:**
   - Navigated to **Manage Jenkins -> Credentials -> (global) -> Add Credentials**.
   - **Kind:** `Username with password`
   - **Username:** `muhammadsamar`
   - **Password:** Docker Hub Access Token
   - **ID:** `dockerhub-creds`

2. **Created the Pipeline Job (`elevate-task2-pipeline`):**
   - Selected **New Item -> Pipeline** and named it `elevate-task2-pipeline`.
   - **Build Triggers:** Enabled **Poll SCM** with schedule `H/2 * * * *`.
   - **Pipeline Definition:** `Pipeline script from SCM`
   - **SCM:** `Git`
   - **Repository URL:** [https://github.com/muhammadsamar1042/elevate-devops-task2-jenkins.git](https://github.com/muhammadsamar1042/elevate-devops-task2-jenkins.git)
   - **Branch Specifier:** `*/main`
   - **Script Path:** `Jenkinsfile`

---

## Troubleshooting & Verification

- **Repository URL Validation Fix:** Cleaned a duplicated markdown-formatted URL in the Jenkins Git SCM field to resolve `git ls-remote` status `128` (`repository not found`).
- **Build Execution & Verification:**
  - Triggered the pipeline build (`#2`).
  - Verified all stages (`Declarative: Checkout SCM`, `Checkout`, `Test`, `Build`, `Deploy`) completed with **SUCCESS** status.
  - Confirmed on Docker Hub [https://hub.docker.com/r/muhammadsamar/jenkins-demo-app](https://hub.docker.com/r/muhammadsamar/jenkins-demo-app) that the `latest` tag was successfully pushed and publicly available.

---

## How to Run the Published Image Locally

Anyone with Docker installed can pull and run the deployed container image directly from Docker Hub:

```bash
docker pull muhammadsamar/jenkins-demo-app:latest
docker run -d -p 3000:3000 --name jenkins-demo muhammadsamar/jenkins-demo-app:latest
curl http://localhost:3000
```
