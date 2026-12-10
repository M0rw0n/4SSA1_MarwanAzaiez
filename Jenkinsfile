pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        stage('Checkout Git') {
            steps {
                checkout scm
                sh 'git log -1 --pretty=format:"Commit : %h - %s (%an)"'
            }
        }

        stage('Backend - Build & Test') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    echo '--- Nettoyage ---'
                    sh './mvnw -B -ntp clean'
                    echo '--- Compilation ---'
                    sh './mvnw -B -ntp compile'
                    echo '--- Tests Unitaires ---'
                    sh './mvnw -B -ntp test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh './mvnw -B -ntp clean verify sonar:sonar -Dsonar.projectKey=4ssa1-backend -Dsonar.projectName=4ssa1-backend -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                waitForQualityGate abortPipeline: true
            }
        }

        stage('Package JAR') {
            steps {
                dir('backend') {
                    sh './mvnw -B -ntp package -DskipTests'
                }
            }
            post {
                success {
                    sh 'ls -lh backend/target/*.jar'
                }
            }
        }

        stage('Docker Build') {
            parallel {
                stage('Build Backend Image') {
                    steps {
                        dir('backend') {
                            sh 'docker build -t marwanazaiez/4ssa1-backend:latest .'
                        }
                    }
                }
                stage('Build Frontend Image') {
                    steps {
                        dir('frontend') {
                            sh 'docker build -t marwanazaiez/4ssa1-frontend:latest .'
                        }
                    }
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push marwanazaiez/4ssa1-backend:latest'
                    sh 'docker push marwanazaiez/4ssa1-frontend:latest'
                }
            }
        }

        // --- NOUVELLE ÉTAPE DE DÉPLOIEMENT ---
        stage('Deploy') {
            steps {
                echo '--- Arrêt des anciens conteneurs ---'
                // Le "|| true" permet de ne pas faire échouer le build si aucun conteneur n'est en cours
                sh 'docker compose down || true'
                
                echo '--- Démarrage de la nouvelle stack ---'
                sh 'docker compose up -d'
                
                echo '--- Vérification ---'
                sh 'docker ps'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true, allowEmptyArchive: false
            echo '✅ Pipeline CI/CD complet réussi : Déployé avec succès.'
        }
        failure {
            echo '❌ Pipeline en échec.'
        }
        cleanup {
            cleanWs()
        }
    }
}
