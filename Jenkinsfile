#1
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checkout'
            }
        }

        stage('Build') {
            steps {
                echo 'Building CloudTech website'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'
                sh 'test -f style.css'
                echo 'Website testing successful!'
            }
        }

        stage('Package') {
            steps {
                sh 'zip -r cloudtech-website.zip index.html style.css'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'cloudtech-website.zip',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline successful!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
