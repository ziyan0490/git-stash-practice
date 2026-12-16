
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
                        echo 'HTML test successful!'
                    }
                }

                stage('CSS Test') {
                    steps {
                        sh 'test -f style.css'
                        echo 'CSS test successful!'
                    }
                }

                stage('Workspace Test') {
                    steps {
                        sh 'pwd'
                        echo 'Workspace test successful!'
                    }
                }
            }
        }

        stage('Stash Files') {
            steps {
                sh 'zip -r cloudtech-website.zip index.html style.css'

                stash name: 'website-files',
                      includes: 'cloudtech-website.zip'

                echo 'Website files stashed successfully!'
            }
        }

        stage('Unstash Files') {
            steps {
                unstash 'website-files'

                sh 'ls -lh cloudtech-website.zip'

                echo 'Website files retrieved successfully!'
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

        stage('Production Approval') {
            steps {
                input message: 'Approve production deployment?',
                      ok: 'Proceed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Production deployment approved!'
                echo 'Deployment stage completed!'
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
