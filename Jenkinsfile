pipeline {
    agent any

    environment {
        IMAGE = "flask-app:${BUILD_NUMBER}"
    }

    stages {

        stage('Debug'){
            steps{
                sh 'env | sort'
            }
        }

                stage('Checkout') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Build image') {
            steps {
                sh "docker build -t ${IMAGE} ."
            }
        }

        stage('Test') {
            steps {
                sh "docker run --rm ${IMAGE} python -m py_compile app.py"
                echo 'Syntax check passed'
            }
        }
        stage('Approve deployment') {
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            steps {
                input message: 'Deploy to production?', ok: 'Deploy'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f flask-app || true'
                sh "docker run -d --name flask-app -p 5001:5000 ${IMAGE}"
                sh 'sleep 3'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker logs flask-app 2>&1 | grep "Running on"'
                echo 'App is up'
            }
        }
    }

    post {
        success { echo "Deployed ${IMAGE} - open http://localhost:5001" }
        failure { echo 'Pipeline failed' }
    }
}