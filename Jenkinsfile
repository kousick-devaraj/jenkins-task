pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Jenkins automatically checks out code from the repository connected to the job, 
                // but we can explicitly log it.
                echo 'Checking out code from GitHub...'
            }
        }
        stage('Execute Script') {
            steps {
                echo 'Running the script to validate disk space...'
                sh 'chmod +x disk.sh'
                sh './disk.sh'
            }
        }
    }

    post {
        always {
            // Sends an email with the build log attached when the build completes
            emailext (
                subject: "Jenkins Build #${env.BUILD_NUMBER} - ${currentBuild.currentResult}: ${env.JOB_NAME}",
                body: """
                <h3>Build Status: ${currentBuild.currentResult}</h3>
                <p>Project: ${env.JOB_NAME}</p>
                <p>Build Number: #${env.BUILD_NUMBER}</p>
                <p>Check the console log attached to this email for full details.</p>
                <p>Access the build here: <a href="${env.BUILD_URL}">${env.BUILD_URL}</a></p>
                """,
                to: 'kousickd@gmail.com', // Replace with your email address
                attachLog: true
            )
        }
    }
}
