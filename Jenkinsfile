pipeline {
  agent any
  parameters {
    string(name: 'ENVIRONMENT', defaultValue: '1.1.0', description: 'Version to display on prod (e.g., 1.1.0, 1.2.0, 1.3.0)')
    choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'], description: 'Select the deployment Version')
    booleanParam(name: 'EXEC_TESTS', defaultValue: true, description: 'Do you want to run tests?')
  }
  tools {
    maven 'Maven'
  }
  stages {
    stage('Build') {
      steps {
        echo "Building the application..."
        sh 'mvn package'
      }
    }
    stage('Test') {
      when {
        expression {
          params.EXEC_TESTS
        }
      }
      steps {
        echo 'testing the application...'
      }
    }
    stage('Deploy') {
      steps {
        echo "Deploying version ${params.VERSION}"
        echo "Target: ${params.ENVIRONMENT}"
      }
    }
  }
  post {
    always { echo 'Pipeline finished' }
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}
