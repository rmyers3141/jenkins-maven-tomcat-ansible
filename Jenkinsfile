pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk 'JDK-21'
    }

    environment {
        TOMCAT_WEBAPPS = '/opt/tomcat/webapps'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                input "Do you want to deploy to Tomcat?"
                sh 'sudo -u ansible ansible-playbook -i inventory.yml update-tomcat.yml'
            }
        }
    }

    post {

        success {
            echo 'Deployment successful'
        }

        failure {
            echo 'Build or deployment failed'
        }

        always {
            archiveArtifacts artifacts: 'target/*.war', fingerprint: true
            junit 'target/surefire-reports/*.xml'
            cleanWs()
        }
    }
}

