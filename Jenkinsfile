pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
                // כאן בדרך כלל מריצים פקודות כמו npm install
            }
        }
       stage('Test') {
    steps {
        echo 'Testing if files exist...'
        // פקודה שבודקת אם קובץ קיים (בווינדוס)
        bat 'dir' 
    }
}
        stage('Deploy') {
            steps {
                echo 'Deploying to server...'
            }
        }
    }
}
