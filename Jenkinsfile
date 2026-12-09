/*
 * Pipeline CI/CD — Projet DevOps (ESPRIT 4SSA1)
 * Auteur : Marwan Azaiez
 * Contenu : Backend (Spring Boot) + Frontend (Angular) + Docker Build + Docker Push
 */

pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        // ------------------------------------------------------------
        // 1. Récupération du code source
        // ------------------------------------------------------------
        stage('Checkout Git') {
            steps {
                checkout scm
                sh 'git log -1 --pretty=format:"Commit : %h - %s (%an)"'
            }
        }

        // ------------------------------------------------------------
        // 2. BACKEND : Nettoyage, Compilation, Tests, Package
        // ------------------------------------------------------------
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
                    echo '--- Génération du JAR ---'
                    sh './mvnw -B -ntp package -DskipTests'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        // ------------------------------------------------------------
        // 3. DOCKER : Construction des images (Backend & Frontend)
        // ------------------------------------------------------------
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

        // ------------------------------------------------------------
        // 4. DOCKER : Envoi des images sur Docker Hub (CD)
        // ------------------------------------------------------------
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    
                    echo '--- Push Backend ---'
                    sh 'docker push marwanazaiez/4ssa1-backend:latest'
                    
                    echo '--- Push Frontend ---'
                    sh 'docker push marwanazaiez/4ssa1-frontend:latest'
                }
            }
        }
    }

    // ------------------------------------------------------------
    // Actions de fin de pipeline
    // ------------------------------------------------------------
    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true, allowEmptyArchive: false
            echo '✅ Pipeline CI/CD complet réussi : JAR, images construites et poussées sur Docker Hub.'
        }
        failure {
            echo '❌ Pipeline en échec : consulter les logs de l’étape concernée.'
        }
        cleanup {
            cleanWs()
        }
    }
}
