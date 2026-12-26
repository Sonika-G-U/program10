pipeline {
agent any

environment {
    REGISTRY = "localhost:5000"
    IMAGE_NAME = "student-demo-app"
}
stages {
    stage('1. Checkout Code') {
        steps {
            checkout scm
        }
    }
    stage('2. Application Build & Test') {
        steps {
            echo "Verifying Python syntax..."
            bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe'
        }
    }
    stage('3. Build & Tag Docker Image') {
        steps {
            echo "Building Docker Image..."
            bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
        }
    }
    stage('4. Push Image to Registry') {
        steps {
            echo "Pushing Docker Image..."
            bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
        }
    }
}
post {
    success {
        echo "Pipeline succeeded!"
    }
}

}
