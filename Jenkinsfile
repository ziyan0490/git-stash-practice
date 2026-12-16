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
