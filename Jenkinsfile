pipeline {
    agent any
    parameters {
        string(name: 'VERSION', defaultValue: '', description: 'Version to deploy on prod')
        choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0], description: '')
        booleanParam(name: 'executeTest', defaultValue: true, description: '')
    }
    environment {
        NEW_VERSION = '1.2.0'
        SERVER_CREDENTIALS = credentials('bb9bd09d-d2ef-41ab-89fc-e0409adaeeb7')
    }
    tools {
        maven 'Maven'
    }
    
    stages {
        stage('Build') {
            steps {
                echo 'Building the application'
                echo  "Building version ${NEW_VERSION}" 
                sh "mvn install"
            }
        }
        stage('Test') {
            when {
                expression {
                    params.executeTest == true
                }
            }
            when {
                expression {
                    BRANCH_NAME == 'master' || BRANCH_NAME == 'dev'
                }
            }
            steps {
                echo 'Running tests'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying version ${params.VERSION} "
                echo "Deploying with ${bb9bd09d-d2ef-41ab-89fc-e0409adaeeb7}"
            }
        }
    }
    post {
        always {
            // always execute this, i.e. send an email with the result
        }
        success {
            //
        }
        failure {
            // 
        }
    }
}
