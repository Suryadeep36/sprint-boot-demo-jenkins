pipeline {
    agent none

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            agent {
                label 'linux'
            }
            steps {
                git branch: 'main',
                    url: 'https://github.com/Suryadeep36/sprint-boot-demo-jenkins'
                stash name: 'source-code', excludes: '.git/**'
                echo "Checkout source code"
            }
        }

        stage('Testing') {
            agent {
                label 'java'
            }
            steps {
                echo 'run tests'
                unstash 'source-code'
                sh 'chmod +x ./mvnw'
                sh './mvnw clean test'
            }
            post {
                always {
                    junit allowEmptyResults: true,
                        testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build') {
            agent {
                label 'linux'
            }
            steps {
                unstash 'source-code'
                echo 'Build a Docker image'
                sh 'chmod +x mvnw'
                sh './mvnw package -DskipTests'
                sh 'docker build -t my-spring-app .'
            }
        }

        stage('Security') {
            agent {
                label 'java'
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-scout-readonly-login',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                  retry(3){
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USER" --password-stdin

                        docker scout cves my-spring-app:latest \
                            --format markdown \
                            --output scout-report.md

                        docker logout
                    '''
                  }
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'scout-report.*',
                        allowEmptyArchive: true
                }
            }
        }
    }
}
