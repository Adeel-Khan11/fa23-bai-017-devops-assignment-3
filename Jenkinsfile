pipeline {
    agent { label 'fa23-bai-017-linux' }
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }
    triggers { pollSCM('H/2 * * * *') }
    environment {
        REPORT_URL = 'http://host.docker.internal:5001/report'
    }
    stages {
        stage('Checkout') {
            steps {
                script {
                    env.TEST_STEP_OUTCOME = 'not-run'
                    env.TEST_EXIT = 'not-run'
                    env.DEPS_OK = 'false'
                }
                deleteDir()
                checkout scm
            }
        }
        stage('Environment Check') {
            steps {
                sh '''mkdir -p ci-evidence
printf 'Job: %s\\nBuild: %s\\nAgent: %s\\nWorkspace: %s\\n' "$JOB_NAME" "$BUILD_NUMBER" "$NODE_NAME" "$WORKSPACE" > ci-evidence/environment.txt
python3 --version >> ci-evidence/environment.txt
git rev-parse HEAD >> ci-evidence/environment.txt
cat ci-evidence/environment.txt'''
            }
        }
        stage('Install Dependencies') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE', catchInterruptions: false) {
                    sh '''python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt'''
                    script { env.DEPS_OK = 'true' }
                }
            }
        }
        stage('Test') {
            when { expression { env.DEPS_OK == 'true' } }
            steps {
                script {
                    int rc = sh(returnStatus: true, script: '''set +e
.venv/bin/python -m pytest -v --junitxml=ci-evidence/junit.xml > ci-evidence/test.log 2>&1
rc=$?
cat ci-evidence/test.log
exit "$rc"''')
                    env.TEST_EXIT = rc.toString()
                    env.TEST_STEP_OUTCOME = rc == 0 ? 'success' : 'failure'
                    if (rc != 0) {
                        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE', catchInterruptions: false) {
                            error("pytest returned ${rc}; report generation and delivery will continue")
                        }
                    }
                }
            }
        }
        stage('Generate Report') {
            steps {
                sh '''export GITHUB_REPOSITORY='Adeel-Khan11/fa23-bai-017-devops-assignment-3'
export GITHUB_REF_NAME=main
export GITHUB_SHA="$(git rev-parse HEAD)"
export GITHUB_RUN_ID="$BUILD_NUMBER"
python3 scripts/build_report.py
python3 - <<'PY'
import json, os
from pathlib import Path
p = Path('testreport.json')
report = json.loads(p.read_text(encoding='utf-8'))
report.update(pipeline_run_url=os.environ.get('BUILD_URL'),
              job_name=os.environ['JOB_NAME'],
              agent_name=os.environ['NODE_NAME'],
              test_exit_code=os.environ['TEST_EXIT'])
p.write_text(json.dumps(report, indent=2), encoding='utf-8')
print(json.dumps(report, indent=2))
PY'''
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'testreport.json,test-results.json,ci-evidence/**', fingerprint: true
            }
        }
        stage('Send Report') {
            steps {
                withCredentials([string(credentialsId: 'fa23-bai-017-report-token', variable: 'REPORT_RECEIVER_TOKEN')]) {
                    sh '''set +x
python3 - <<'PY'
import os
from pathlib import Path
from urllib.request import Request, urlopen
request = Request(os.environ['REPORT_URL'],
                  data=Path('testreport.json').read_bytes(),
                  headers={'Content-Type': 'application/json',
                           'Authorization': 'Bearer ' + os.environ['REPORT_RECEIVER_TOKEN']},
                  method='POST')
with urlopen(request, timeout=30) as response:
    print('Receiver HTTP status:', response.status)
    print(response.read().decode())
PY'''
                }
            }
        }
    }
    post {
        always {
            echo "Build ${env.BUILD_NUMBER} completed with status ${currentBuild.currentResult}."
        }
    }
}
