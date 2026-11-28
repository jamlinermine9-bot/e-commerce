pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'maven3.6.3'
    }

    environment {
        TOMCAT_URL = 'http://localhost:8082'
        TOMCAT_CREDENTIALS = 'tomcat'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/jamlinermine9-bot/e-commerce.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=e-commerce \
                            -Dsonar.projectName=e-commerce \
                            -Dsonar.sources=src/main \
                            -Dsonar.java.binaries=target/classes
                        """
                    }
                }
            }
        }

        stage('Test Tomcat Credentials') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'tomcat',
                        usernameVariable: 'TOMCAT_USER',
                        passwordVariable: 'TOMCAT_PASS'
                    )
                ]) {
                    sh '''
                        echo "Testing Tomcat authentication..."
                        curl -sS -o /dev/null \
                        -w "HTTP Status: %{http_code}\\n" \
                        -u "$TOMCAT_USER:$TOMCAT_PASS" \
                        http://localhost:8082/manager/text/list
                    '''
                }
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                deploy adapters: [
                    tomcat9(
                        credentialsId: "${TOMCAT_CREDENTIALS}",
                        path: '',
                        url: "${TOMCAT_URL}"
                    )
                ],
                contextPath: 'e-commerce',
                war: 'target/*.war'
            }
        }
    }

    post {
        success {
            echo 'Déploiement réussi sur Tomcat'
        }
        failure {
            echo 'Échec de la pipeline'
        }
    }
}         
