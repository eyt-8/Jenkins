pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Étape Build en cours...'
            }
        }
        stage('Test') {
            steps {
                echo 'Étape Test : échec volontaire...'
                sh 'exit 1'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Étape Deploy...'
            }
        }
    }
}
