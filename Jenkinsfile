pipeline {

    agent any

    environment {
        COURSE_NAME = 'Jenkins CI/CD Training'
        PROJECT_NAME = 'jenkins-fastapi-demo'
    }

    options {
        buildDiscarder(
            logRotator(numToKeepStr: '10')
        )

        disableConcurrentBuilds()
    }

    stages {

        stage('Prepare') {
            steps {
                echo '================================'
                echo "Course: ${env.COURSE_NAME}"
                echo "Project: ${env.PROJECT_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo '================================'
            }
        }

        stage('Environment Check') {
            steps {
                sh '''|#!/bin/bash
                      |set -euo pipefail
                      |
                      |echo "Current User:"
                      |whoami
                      |
                      |echo "Hostname:"
                      |hostname
                      |
                      |echo "Workspace:"
                      |pwd
                      |
                      |echo "Python Version:"
                      |python3 --version
                      |
                      |echo "Git Version:"
                      |git --version
                      |'''.stripMargin()
            }
        }

        stage('Run Python') {
            steps {
                sh """
                    python3 -c 'print("Hello from Jenkins Pipeline!")'
                """
            }
        }
    }

    post {

        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'All stages succeeded.'
        }

        failure {
            echo 'Pipeline failed.'
        }
    }
}
