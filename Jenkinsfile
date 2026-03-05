pipeline {
    agent any

    environment {
        DEPLOY_FOLDER = "C:\\deploy-folder"
    }

    stages {

        stage('Checkout SCM') {
            steps {
                echo 'Checking out Git repository...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Website...'
                // Add your actual build commands here if any
            }
        }

        stage('Test') {
            steps {
                script {
                    if (fileExists('index.html')) {
                        echo 'Test Passed: index.html exists'
                    } else {
                        error 'Test Failed: index.html does not exist'
                    }
                }
            }
        }

        stage('Clean Deploy Folder') {
            steps {
                echo 'Stopping old server (if running) and cleaning deploy folder...'
                bat """
                    if exist ${DEPLOY_FOLDER} (
                        rmdir /S /Q ${DEPLOY_FOLDER}
                    )
                    mkdir ${DEPLOY_FOLDER}
                """
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website...'
                // Copy files to deploy folder
                bat """
                    xcopy /E /I /Y * ${DEPLOY_FOLDER}
                """
            }
        }

        stage('Start Server') {
            steps {
                echo 'Starting server...'
                // Replace this with your actual server start command
                bat "start cmd /c python -m http.server 8080 --directory ${DEPLOY_FOLDER}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check logs for details.'
        }
    }
}
