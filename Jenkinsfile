pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'Planning'
      }
    }

    stage('Code') {
      steps {
        echo 'Code building'
      }
    }

    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'Code building'
          }
        }

        stage('Deploy') {
          steps {
            echo 'deploy the code'
          }
        }

        stage('Release ') {
          steps {
            echo 'Code Release '
          }
        }

        stage('Test') {
          steps {
            echo 'Testing'
          }
        }

        stage('Operate ') {
          steps {
            echo 'Operate the code'
          }
        }

      }
    }

  }
}