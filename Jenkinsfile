pipeline {
    agent any

    triggers {
        githubPush()          // fire on a GitHub webhook push event
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Install') {
            steps {
                sh 'node -v && npm -v'
                sh 'npm ci || npm install'
            }
        }
        stage('Test') {
            steps { sh 'npm test' }
        }
        stage('Build & Package') {
            steps { sh 'tar -czf app-${BUILD_NUMBER}.tgz app.js package.json' }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'app-*.tgz', fingerprint: true }
        }
    }

    post {
        success { echo "Build #${BUILD_NUMBER} passed" }
        failure { echo "Build #${BUILD_NUMBER} failed" }
        always  { echo 'Pipeline complete.' }
    }
}
