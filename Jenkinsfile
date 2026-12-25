pipeline {
    agent any

    stages {
        stage('Check') {
            steps {
                sh 'test -s index.html'
            }
        }
        stage('Deploy') {
            steps {
                sh 'cp index.html /var/www/html/index.html'
            }
        }
    }
}
