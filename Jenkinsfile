pipeline {
  agent any
  stages {
    stage('build') {
      steps {
        echo 'compiling sysfoo App...'
        sh 'mvn compile'
      }
    }

    stage('test') {
      steps {
        echo 'testing sysfoo App....'
        sh 'mvn clean test'
      }
    }

    stage('package') {
      steps {
        echo 'packaging sysfoo app'
        sh '''# Truncate the GIT_COMMIT to the first 7 characters
GIT_SHORT_COMMIT=$(echo $GIT_COMMIT | cut -c 1-7)
# Set the version using Maven
mvn versions:set -DnewVersion="$GIT_SHORT_COMMIT"
mvn versions:commit'''
        sh 'mvn package -DskipTests'
        archiveArtifacts '**/target/*jar'
      }
    }

  }
  tools {
    maven 'maven-3.9.6'
  }
  post {
    always {
      echo 'pipeline completed successfully...'
    }

  }
}