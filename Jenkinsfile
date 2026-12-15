pipeline {
    agent any
  
    tools {
        maven 'maven-3.9.6'
    }

    stages {
        stage("build") {
            steps {
                echo 'mv app compiling...'
                sh 'mv compile'
            }
        }

        stage("test") {
            steps {
                echo 'test mv application'
                sh 'mv clean test'
            }
        }

        stage("package") {
            steps {
                echo 'packaging maven app...'
                sh 'mv clean package -DskipTests'
            }
        }
    }
  
  post {
    always {
        echo 'this pipeline is complete'
    }
  }      
}
