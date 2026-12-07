pipeline {
    agent any
    tools {
        maven 'maven-3.9.6'
    }
    stages {
        stage ('build') {
            steps {
                echo 'compiling sysfoo App...'
                sh 'mvn compile'
            }
        }
        stage ('test') {
            steps {
                echo 'testing sysfoo App....'
                sh 'mvn clean test'
            }
        }
        stage ('package') {
            steps {
                echo 'packaging sysfoo app'
                sh 'mvn package -DskipTests'
            }
        }
    }
    post {
        always {
            echo 'pipeline completed successfully...'
        }
    }
}
