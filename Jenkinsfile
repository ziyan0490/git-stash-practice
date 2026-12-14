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
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website'
            }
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
    post {
        success {
            echo 'Pipeline successful!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
