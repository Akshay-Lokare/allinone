pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['DEV', 'TEST', 'PROD'],
            description: 'Select deployment environment'
        )
        booleanParam(
            name: 'RUNTEST',
            defaultValue: false,
            description: 'Run additional tests'
        )
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing'
            }
        }

        stage('Deploy to Dev') {
            when {
                expression {
                    params.ENVIRONMENT == 'DEV'
                }
            }
            steps {
                echo 'Deploying to Dev'
            }
        }

        stage('Testing') {
            when {
                expression {
                    params.RUNTEST == true
                }
            }
            steps {
                echo 'Testing'
            }
        }

        stage('Deploy to Prod') {
            when {
                expression {
                    params.ENVIRONMENT == 'PROD'
                }
            }
            steps {
                input message: 'Approve or Delete', ok: 'Approve'
                echo 'Prod release'
            }
        }
    }

    post {
        success {
            echo 'Pipeline created successfully'
        }
        failure {
            echo 'Failed'
        }
    }
}
