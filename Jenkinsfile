pipeline {
    agent any
    stages {
        choice (
            name: "Environment"
            choices: [ 'DEV', 'TEST', 'PROD' ]
            description: "Select deployment environment"
        )
        stage("Build") {
            steps {
                echo "Building"
            }
        }
        stage("Test") {
            steps{
                echo "Testing"
            }
        }
        stage("Deploy to Dev") {
            where {
                expression {
                    params.environment == 'DEV'
                }
            }
            steps {
                echo "Deploying the Dev"
            }
        }
        stage("Testing"){
            where{
                expression{
                    params.RUNTEST == true
                }
            }
            steps {
                echo "Testing"
            }
        }
        stage("Deploy to Prod") {
            where {
                expression {
                    params.environment == 'PROD'
                }
            }
            steps {
                input message: "Approve or Delete"
                ok: 'Approve'
                echo "Prod release"
            }
        }
    }
    post {
        success {
            echo "Pipeline created successfully"
        }
        failure {
            echo "Failed"
        }
    }
}
