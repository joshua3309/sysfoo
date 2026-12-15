pipeline {
  agent any
  stages {
    stage('build') {
      steps {
        echo 'mv app compiling...'
        sh 'mvn compile'
      }
    }

    stage('test') {
      steps {
        echo 'test mv application'
        sh 'mvn clean test'
      }
    }

    stage('package') {
      steps {
        echo 'packaging maven app...'
        sh '''# Truncate the GIT_COMMIT to the first 7 characters
GIT_SHORT_COMMIT=$(echo $GIT_COMMIT | cut -c 1-7)
# Set the version using Maven
mvn versions:set -DnewVersion="$GIT_SHORT_COMMIT"
mvn versions:commit'''
        sh 'mvn clean package -DskipTests'
        archiveArtifacts '**/target/*jar'
      }
    }

  }
  tools {
    maven 'maven-3.9.6'
  }
  post {
    always {
      echo 'this pipeline is complete'
    }

  }
}