
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPOSITORY = '624307863870.dkr.ecr.ap-south-1.amazonaws.com/axis-bank-app'
    }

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

        stage('Login to AWS ECR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-ecr-credentials',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh '''
                        export AWS_DEFAULT_REGION=$AWS_REGION
                        aws ecr get-login-password --region $AWS_REGION |
                        docker login --username AWS --password-stdin $ECR_REPOSITORY
                    '''
                }
            }
        }

        stage('Tag Docker Image') {
            steps {
                sh '''
                    docker tag axis-bank-devops:latest \
                    $ECR_REPOSITORY:latest
                '''
            }
        }

        stage('Push Image to AWS ECR') {
            steps {
                sh 'docker push $ECR_REPOSITORY:latest'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully! Image pushed to AWS ECR.'
        }
        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
