pipeline {
    agent any

    environment {
        PATH = "C:\\Users\\HFF\\AppData\\Local\\Programs\\nodejs;D:\\Git\\cmd;${env.PATH}"
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Install') {
            steps { bat 'npm.cmd ci' }
        }

        stage('Build') {
            steps { bat 'npm.cmd run build' }
        }
        stage('API tests') {
            steps { bat 'npm.cmd test' }
            post {
                always {
                    junit 'reports/newman.xml'
                    archiveArtifacts artifacts: 'reports/newman.xml', allowEmptyArchive: true
                }
            }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
        }
        stage('Deploy to staging') {
            steps { bat 'npm.cmd run deploy' }
        }
    }
}
