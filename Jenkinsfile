pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run NovaMart Script') {
            steps {
                sh 'chmod +x novamart.sh'
                sh './novamart.sh'
            }
        }
    }
}
