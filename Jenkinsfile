/* Requires the Docker Pipeline plugin */
pipeline {
    agent { docker { image 'maven:3.9.12-eclipse-temurin-21-alpine' } }
    stages {
        stage('print-hello-world') {
            steps {
                sh 'javac hello.java'
                sh 'java HelloWorld'
            }
        }
    }
}
