pipeline {
    agent any

    environment {
        LIQUIBASE_HOME = 'C:\\Program Files\\liquibase\\liquibase.bat'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/HITANIKET/JENKINSTEST.git',
                    credentialsId: 'HITBL'
            }
        }

        stage('Liquibase Update') {
            steps {
                // Even though username and password are same VALUE,
                // we need different VARIABLE NAMES for Jenkins
                withCredentials([usernamePassword(credentialsId: 'HITBL',
                                                 usernameVariable: 'DB_USER',
                                                 passwordVariable: 'DB_PASS')]) {
                    bat """
                    "%LIQUIBASE_HOME%" ^
                        --driver=oracle.jdbc.OracleDriver ^
                        --url="jdbc:oracle:thin:@45.114.142.57:1525/YIPDV" ^
                        --changeLogFile=change.xml ^
                        --username=%DB_USER% ^
                        --password=%DB_PASS% ^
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
}