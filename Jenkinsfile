
pipeline {
    agent {
        label 'linux'
    }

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

        stage('Parallel Tests') {
            parallel {
                stage('HTML Test') {
                    steps {
                        sh 'test -f index.html'
                        echo 'HTML test passed!'
                    }
                }

                stage('CSS Test') {
                    steps {
                        sh 'test -f style.css'
                        echo 'CSS test passed!'
                    }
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

        stage('Use Credentials') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'demo-token',
                        variable: 'DEMO_TOKEN'
                    )
                ]) {
                    sh 'echo "Credential loaded successfully"'
                }
            }
        }

        stage('Workspace Inspection') {
            steps {
                echo 'Checking Jenkins workspace'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Approval') {
            steps {
                input message: 'Approve production deployment?'
            }
        }

        stage('Production Deploy') {
            when {
                branch 'main'
            }

            options {
                timeout(time: 2, unit: 'MINUTES')
            }

            steps {
                retry(3) {
                    echo 'Attempting deployment...'
                    sh 'echo "Deployment successful!"'
                }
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

        always {
            cleanWs()
            echo 'Workspace cleaned successfully!'
        }
    }
}
