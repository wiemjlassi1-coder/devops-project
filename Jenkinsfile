pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/wiemjlassi1-coder/devops-project.git'
            }
        }

        stage('Clean') {
            steps { dir('backend') { sh 'mvn clean' } }
        }

        stage('Compile') {
            steps { dir('backend') { sh 'mvn compile' } }
        }

        stage('Unit Tests') {
            steps { dir('backend') { sh 'mvn test' } }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package JAR') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
            post {
                success {
                    archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
                }
            }
        }
    }
}
