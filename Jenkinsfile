pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                echo "Repo checked out into Jenkins workspace: ${env.WORKSPACE}"
            }
        }

        stage('Copy to Desktop') {
            steps {
                bat '''
                    if not exist "%USERPROFILE%\\Desktop\\jenkins-pipeline-output" mkdir "%USERPROFILE%\\Desktop\\jenkins-pipeline-output"

                    xcopy /E /I /Y "%WORKSPACE%\\*" "%USERPROFILE%\\Desktop\\jenkins-pipeline-output\\"
                '''
            }
        }

        stage('Confirm') {
            steps {
                echo "Copied successfully to Desktop\\jenkins-pipeline-output"
            }
        }
    }
}
