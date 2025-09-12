pipeline {
    agent any
<<<<<<< HEAD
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
=======

    environment {
        LIQUIBASE_HOME = 'C:\\Program Files\\liquibase\\liquibase.bat'
        // Fixed connection string with correct port
        DB_URL = 'jdbc:oracle:thin:@45.114.142.57:1522/OFSDV'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/HITANIKET/JENKINSTEST.git',
                    credentialsId: 'HITBL'
            }
        }

        stage('Test Connection') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'HITBL',
                                                 usernameVariable: 'DB_USER',
                                                 passwordVariable: 'DB_PASS')]) {
                    script {
                        echo "Testing connection to: ${env.DB_URL}"
                        echo "Using credentials ID: HITBL"
                    }
                }
            }
        }

        stage('Liquibase Update') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'HITBL',
                                                 usernameVariable: 'DB_USER',
                                                 passwordVariable: 'DB_PASS')]) {
                    bat """
                    echo "Connecting to: %DB_URL%"
                    "%LIQUIBASE_HOME%" ^
                        --driver=oracle.jdbc.OracleDriver ^
                        --url="%DB_URL%" ^
                        --changeLogFile=change.xml ^
                        --username=%DB_USER% ^
                        --password=%DB_PASS% ^
                        --log-level=INFO ^
                        update
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Liquibase update completed successfully ✅'
        }
        failure {
            echo 'Liquibase update failed ❌ - check console logs'
        }
    }
>>>>>>> 1023ca9733177a67474d3550f5899de22f7a1a97
}