pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Task: Compile the source code and package it into a deployable artefact.'
                echo 'Tool: Maven'
            }
        }
        stage('Unit and Integration Tests') {
            steps {
                echo 'Task: Run unit tests to check each function, and integration tests to check components work together.'
                echo 'Tools: JUnit (unit tests) and Selenium (integration tests)'
            }
        }
        stage('Code Analysis') {
            steps {
                echo 'Task: Analyse the code to make sure it meets industry quality standards.'
                echo 'Tool: SonarQube'
            }
        }
        stage('Security Scan') {
            steps {
                echo 'Task: Scan the code and dependencies to identify security vulnerabilities.'
                echo 'Tool: OWASP Dependency-Check'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Task: Deploy the application to a staging server.'
                echo 'Tool: AWS EC2 (deployed with AWS CodeDeploy)'
            }
        }
        stage('Integration Tests on Staging') {
            steps {
                echo 'Task: Run integration tests in the staging environment, which is production-like.'
                echo 'Tool: Selenium'
            }
        }
        stage('Deploy to Production') {
            steps {
                echo 'Task: Deploy the application to the production server.'
                echo 'Tool: AWS EC2 (deployed with AWS CodeDeploy)'
            }
        }
    }
}
