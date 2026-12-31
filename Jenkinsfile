pipeline {
    agent any

    stages {
        stage('Python Version') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Create Virtual Environment') {
            steps {
                sh 'python3 -m venv .venv'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh './.venv/bin/python -m pip install --upgrade pip'
                sh './.venv/bin/python -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                sh './.venv/bin/python -m pytest -v'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=axis-bank-devops \
                            -Dsonar.projectName='Axis Bank DevOps' \
                            -Dsonar.sources=app \
                            -Dsonar.tests=tests
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t axis-bank-devops:latest .'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully! Docker image built locally.'
        }
        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}