pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5001"
        IMAGE    = "${REGISTRY}/flask-demo"
        TAG      = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Test') {
            steps {
                sh '''
                  cd app
                  python3 -m venv venv
                  . venv/bin/activate
                  pip install -r requirements.txt
                  pytest -v
                '''
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE:$TAG -t $IMAGE:latest ./app'
            }
        }

        stage('Push to Local Registry') {
            steps {
                sh '''
                  docker push $IMAGE:$TAG
                  docker push $IMAGE:latest
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                  docker rm -f flask-app || true
                  docker run -d --name flask-app -p 5000:5000 $IMAGE:$TAG
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                  sleep 5
                  curl -f http://host.docker.internal:5000/health
                '''
            }
        }
    }

    post {
        failure { echo 'Build failed. Check the stage that turned red.' }
        success { echo "Deployed build ${TAG} successfully." }
    }
}
