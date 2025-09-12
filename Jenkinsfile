pipeline {
    agent any
    environment {
        url = 'jdbc:oracle:thin:@//45.114.142.57:1525/YIPDV'
        username = 'YIPBL'
        password = 'YIPBL'
        driver = 'oracle.jdbc.OracleDriver'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Building project...'
                // Add build steps here if needed
            }
        }
        stage('Liquibase Update') {
            steps {
                echo 'Running Liquibase update...'
                // Example Liquibase command
                bat 'liquibase --changeLogFile=changelog.xml update'
            }
        }
    }
}