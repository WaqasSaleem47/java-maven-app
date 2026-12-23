pipeline {
  agent any
  tools {
    maven 'maven-3'
  }
  stages {
    stage('Build') {
      steps {
        echo "Building the application..."
        sh 'mvn package'
      }
    }
    stage('Test') {
      steps {
        echo 'testing the application...'
      }
    }
    stage('Deploy') {
      steps { echo 'deploying the application...' }
    }
  }
  post {
    always { echo 'Pipeline finished' }
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}
