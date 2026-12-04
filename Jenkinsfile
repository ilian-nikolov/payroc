pipeline {
    agent any

    // Define parameters which can be used in the 'Build with Parameters'
    parameters {
        string(name: 'VERSION', defaultValue: '', description: 'Version to deploy on prod')
        choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'], description: '')
        booleanParam(name: 'executeTests', defaultValue: true, description: 'Select to execute tests')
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
            //when {
            //    expression {
            //        env.GIT_BRANCH in ['origin/master', 'origin/dev']
            //    }
            //}
            when {
                expression {
                    params.booleanParam == true
                }
            }
            steps {
                echo 'Running tests'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying version ${params.VERSION} "
            }
        }
    }
    post {
        always {
            echo 'This is always executed'
        }
        success {
            echo 'The build completed successfully'
        }
        failure {
            echo 'The build has failed'
        }
    }
}
