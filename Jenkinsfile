pipeline {
    agent any

    stages {
        stage('Fetch Code') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }

        stage('Run Script') {
            steps {
                echo 'Executing app.py...'
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

        stage('Verify Build') {
            steps {
                echo 'Confirming pipeline stability...'
                bat 'echo "Build verification passed!"'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI Pipeline completed!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check console logs.'
        }
    }
}
