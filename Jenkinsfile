pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
    }
    
    environment {
        DOCKER_IMAGE = 'demo-java'
        DOCKER_TAG = "${BUILD_NUMBER}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo '📥 Récupération du code source...'
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo '🔨 Compilation du projet...'
                sh 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                echo '🧪 Exécution des tests...'
                sh 'mvn test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Package') {
            steps {
                echo '📦 Création du package JAR...'
                sh 'mvn package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                echo '🐳 Construction de l image Docker...'
                script {
                    dockerImage = docker.build("${DOCKER_IMAGE}:${DOCKER_TAG}")
                    dockerImage.tag('latest')
                }
            }
        }
        
        stage('Deploy') {
            steps {
                echo '🚀 Déploiement de l application...'
                sh '''
                    docker stop demo-java || true
                    docker rm demo-java || true
                    docker run -d -p 8081:8080 --name demo-java ${DOCKER_IMAGE}:latest
                '''
            }
        }
        
        stage('Health Check') {
            steps {
                echo '🏥 Vérification de santé de l application...'
                script {
                    sleep 15
                    retry(3) {
                        sh 'curl -f http://localhost:8081/actuator/health || exit 1'
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo '✅ Pipeline exécuté avec succès!'
            echo '🌐 Application disponible sur: http://localhost:8081'
        }
        failure {
            echo '❌ Le pipeline a échoué!'
        }
        always {
            echo '🧹 Nettoyage...'
            cleanWs()
        }
    }
}
