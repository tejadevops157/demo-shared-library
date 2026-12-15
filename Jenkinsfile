@Library('my-shared-lib') _
pipeline {
    agent any
    tools {
        maven 'maven-3.10.2'
        jdk 'java-21'
    }
    stages {
        stage ('checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/charan-cy/simple-java-app.git'
            }
        }
        stage ('build') {
            steps {
                mavenBuild()
            }
        }      
        stage ('post-build') {
            steps {
                echo "build successfully"
            }
        }
    }
}
