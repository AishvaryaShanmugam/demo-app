pipeline {
  agent any
  tools { maven 'Maven3' }
  parameters {
    choice(name: 'ENV', choices: ['dev','qa','prod'])
    booleanParam(name: 'RUN_TESTS', defaultValue: true)
  }
  stages {
    stage('Build') {
      steps { sh 'mvn -B clean package -DskipTests' }
    }
    stage('Checks') {
      parallel {
        stage('Unit') {
          steps { sh 'mvn -B test' }
        }
        stage('Slow') {
          steps { sleep 10 }
        }
      }
    }
    stage('Deploy') {
      steps { echo "Deploying to ${params.ENV}" }
    }
  }
  post {
    always {
      junit allowEmptyResults: true,
        testResults: 'target/surefire-reports/*.xml'
    }
    success { archiveArtifacts 'target/*.jar' }
  }
}

