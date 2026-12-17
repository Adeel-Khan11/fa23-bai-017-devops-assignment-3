# CSC418 — DevOps Assignment 3

## Jenkins Pipeline Automation and Controller-Agent Architecture

**Student:** Adeel Khan (FA23-BAI-017)  
**Course:** DevOps for Cloud Computing  
**University:** COMSATS University Islamabad, Attock Campus

This project reuses the existing Flask and SQLite Assignment Submission Portal from the Midterm assignment. Jenkins replaces GitHub Actions for continuous integration (CI). The original application, tests, pytest result hook, JSON report generator and authenticated local receiver are retained.

## 1. Prerequisites

- Python 3.10 or newer, Git and a GitHub account.
- Docker Desktop running Linux containers on Windows (WSL 2 backend).
- Internet access for image downloads, GitHub checkout and Python dependencies.

## 2. Run the portal and tests locally

From the repository root in PowerShell:

```powershell
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. Enter a student name, registration number, assignment title and valid HTTP/HTTPS URL. The application validates input and stores accepted submissions in a local SQLite database. Stop the application with Ctrl+C before running:

```powershell
python -m pytest -v
```

The four existing automated tests cover successful submission and display, missing registration number, invalid URL, and missing assignment title. The pytest hook writes actual test outcomes to `test-results.json`.

## 3. Jenkins architecture

| Resource | Name / setting |
| --- | --- |
| Controller container | fa23-bai-017-jenkins-controller |
| Agent container | fa23-bai-017-jenkins-agent |
| Controller executors | 0 |
| Agent executors | 1 |
| Agent node and label | fa23-bai-017-linux |
| Agent remote root | /home/jenkins/agent |
| Pipeline job | fa23-bai-017-assignment-pipeline |
| Controller volume | fa23-bai-017-jenkins-home |
| Agent workspace volume | fa23-bai-017-agent-workspace |
| Docker network | fa23-bai-017-jenkins-network |

The controller schedules jobs and retains configuration, build history and artifacts. A separate Linux inbound agent runs the pipeline. Use separate named Docker volumes and configure CPU and memory limits for both containers.

### Controller setup (PowerShell)

```powershell
docker network create fa23-bai-017-jenkins-network
docker volume create fa23-bai-017-jenkins-home
docker volume create fa23-bai-017-agent-workspace
docker run -d --name fa23-bai-017-jenkins-controller --network fa23-bai-017-jenkins-network --cpus=2 --memory=2g -p 127.0.0.1:8080:8080 -v fa23-bai-017-jenkins-home:/var/jenkins_home jenkins/jenkins:lts-jdk21
docker exec fa23-bai-017-jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword
```

Open http://localhost:8080, complete the setup wizard, install the suggested plugins (including Pipeline and Git), and create an administrator account. Under Manage Jenkins > Nodes > Built-In Node > Configure, set executors to zero. Ensure the Credentials Binding plugin is installed.

### Agent setup

In Manage Jenkins > Nodes, create a permanent agent using the node name, remote root, label and executor count above. Select the inbound launch method (Launch agents by connecting it to the controller), and use WebSocket transport. Copy the node secret privately from its connection instructions.

Build a Linux inbound agent image with Python, venv and Git. The following Dockerfile can be saved as `Dockerfile.agent` in the repository root if it is not already present:

```dockerfile
FROM jenkins/inbound-agent:jdk21
USER root
RUN apt-get update && apt-get install -y --no-install-recommends python3 python3-venv git && rm -rf /var/lib/apt/lists/*
USER jenkins
```

From PowerShell:

```powershell
docker build -f Dockerfile.agent -t fa23-bai-017-jenkins-agent-image .
$agentSecret = Read-Host 'Paste the inbound agent secret'
docker run -d --name fa23-bai-017-jenkins-agent --network fa23-bai-017-jenkins-network --cpus=1 --memory=1g -v fa23-bai-017-agent-workspace:/home/jenkins/agent -e JENKINS_URL=http://fa23-bai-017-jenkins-controller:8080 -e JENKINS_AGENT_NAME=fa23-bai-017-linux -e JENKINS_AGENT_WORKDIR=/home/jenkins/agent -e JENKINS_WEB_SOCKET=true -e "JENKINS_SECRET=$agentSecret" fa23-bai-017-jenkins-agent-image
Remove-Variable agentSecret
```

Check that the node is online in Jenkins. Do not publish the agent secret or screenshots showing it.

## 4. Local report receiver (outside Docker)

Open a separate PowerShell terminal in the repository root. Use a strong private token, and save the same value as a Jenkins global **Secret text** credential with ID `fa23-bai-017-report-token`. Never commit the token or capture it in screenshots.

```powershell
$secureToken = Read-Host 'Enter the report receiver token' -AsSecureString
$env:REPORT_RECEIVER_TOKEN = [System.Net.NetworkCredential]::new('', $secureToken).Password
$env:RECEIVER_HOST = '0.0.0.0'
$env:RECEIVER_PORT = '5001'
python receiver/receiver.py
```

Keep the receiver running during builds. Check http://localhost:5001/health. The agent sends authenticated POST requests to `http://host.docker.internal:5001/report`. If Windows Firewall blocks access, allow the receiver only on the necessary trusted network. The receiver saves the latest JSON report locally as `testreport.json` by default; Jenkins preserves a separate artifact for every completed test build.

## 5. Configure the Jenkins Pipeline

Create a Pipeline job named `fa23-bai-017-assignment-pipeline`. Select Pipeline script from SCM, Git, repository URL `https://github.com/Adeel-Khan11/fa23-bai-017-devops-assignment-3.git`, branch `*/main` and script path `Jenkinsfile`. Save and run Build Now for the initial build. The Jenkinsfile configures SCM polling approximately every two minutes for subsequent repository changes. No public webhook tunnel is needed.

The seven stages are Checkout, Environment Check, Install Dependencies, Test, Generate Report, Archive Artifacts and Send Report. The agent runs pytest and preserves its exit status. A test failure marks the build FAILURE but allows report generation, archiving and delivery to continue. The report contains actual test results and counts, commit, build number and agent metadata. Failures that prevent checkout, report generation or communication may prevent delivery and require troubleshooting.

## 6. Demonstrate the complete CI workflow

1. Run the original working code and confirm a successful build, archived artifacts and receiver response.
2. Deliberately introduce a defect in the application's URL validation (not in the test assertions), commit and push. Observe the automatic failed build, actual failed test report and receiver delivery.
3. Restore correct validation, commit and push. Observe the automatic corrected successful build and updated report.
4. Demonstrate agent queueing using the commands below. Keep the controller and receiver running throughout. Trigger Build Now while the agent is stopped, verify the job waits for its label, then restart the agent and observe the queued execution.

```powershell
docker stop fa23-bai-017-jenkins-agent
docker ps
# Trigger Build Now in Jenkins and observe the queue.
docker start fa23-bai-017-jenkins-agent
docker stats --no-stream fa23-bai-017-jenkins-controller fa23-bai-017-jenkins-agent
docker exec fa23-bai-017-jenkins-agent ls -la /home/jenkins/agent/workspace
```

Inspect Jenkins build history, console output, artifacts (`testreport.json`, `test-results.json`, and `ci-evidence/`), and the local receiver output. Capture actual screenshots of the named resources, limits, node status, pipeline stages, passing/failing/corrected builds, archived results, receiver JSON, workspace and queue demonstration. Do not commit database files, private tokens, generated results or virtual environments.

## Jenkins CI Verification
Automatic SCM polling demonstration for Assignment 3.

Viva demonstration 12/17/2026 12:49:53
