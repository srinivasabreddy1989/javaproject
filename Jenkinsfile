pipeline{
    agent any
    stages{
        stage('checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/srinivasabreddy1989/javaproject.git'
            }
        }
        stage('build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('test') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to prod'
            }
        }

    }
    post {
        success {
            echo 'Pipeline executed succesfully'
        }
        failure {
            echo 'pipeline failed'
        }
    }
}