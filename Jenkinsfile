pipeline {
    agent any
    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'uat', 'prod'],
            description: 'Target deployment environment'
        )
    }
    environment {
        PIPELINE_ID = 'Liquibase-Update-Oracle-Pipeline' // <-- CHANGE this per deployment job!
        LIQUIBASE_HOME = 'C:\\Program Files\\liquibase'
        DEV_DB_URL  = 'jdbc:oracle:thin:@45.114.142.57:1525/YIPDV'
        UAT_DB_URL  = 'jdbc:oracle:thin:@45.114.142.57:1522/OFSDV'
        PROD_DB_URL = 'jdbc:oracle:thin:@45.114.142.59:1524/YIPPROD'
        APPROVAL_FILE = "C:\\Users\\kulbh\\Documents\\hindind\\liquibase\\Liquibase-Update-Oracle-Pipeline\\config\\approved-${PIPELINE_ID}.flag"
    }
    stages {
        stage('Approval Check for UAT/PROD') {
            when { expression { params.ENVIRONMENT == 'uat' || params.ENVIRONMENT == 'prod' } }
            steps {
                script {
                    echo "=== DEBUG: Checking for approval file: ${env.APPROVAL_FILE}"
                    if (!fileExists(env.APPROVAL_FILE)) {
                        error("Approval flag file missing for ${env.PIPELINE_ID}. Get approval from approver.")
                    }
                    def approvalInfo = readFile(env.APPROVAL_FILE)
                    echo "=== DEBUG: Approval File Content ==="
                    echo approvalInfo

                    def approved    = approvalInfo.contains('approved=true')
                    def envMatch    = approvalInfo.contains("environment=${params.ENVIRONMENT}")
                    def jobMatch    = approvalInfo.contains("pipeline_job=${env.PIPELINE_ID}")

                    echo "=== DEBUG: Approval Variables ==="
                    echo "approved=${approved}  envMatch=${envMatch}  jobMatch=${jobMatch}"

                    if (!approved || !envMatch || !jobMatch) {
                        error("""DEBUG:
approved: ${approved}
envMatch: ${envMatch}
jobMatch: ${jobMatch}
-------------------------------
Deployment to ${params.ENVIRONMENT} NOT approved for job ${env.PIPELINE_ID}.
Approval file content:
${approvalInfo}
""")
                    }
                    echo "Approval present for ${env.PIPELINE_ID} / ${params.ENVIRONMENT}."
                }
            }
        }
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Code checked out'
            }
        }
        stage('Validate Changelog') {
            steps {
                script {
                    def credsMap = [dev:'dev-db-credentials', uat:'uat-db-credentials', prod:'prod-db-credentials']
                    def urlMap = [dev:env.DEV_DB_URL, uat:env.UAT_DB_URL, prod:env.PROD_DB_URL]
                    withCredentials([usernamePassword(credentialsId: credsMap[params.ENVIRONMENT], usernameVariable:'DB_USER', passwordVariable:'DB_PASS')]) {
                        bat """
                          cd %WORKSPACE%
                          "${env.LIQUIBASE_HOME}\\liquibase.bat" ^
                          --url=${urlMap[params.ENVIRONMENT]} ^
                          --changeLogFile=changelogs/master-changelog.xml ^
                          --username=%DB_USER% ^
                          --password=%DB_PASS% ^
                          validate
                        """
                    }
                }
            }
        }
        stage('Generate Update SQL') {
            steps {
                script {
                    def credsMap = [dev:'dev-db-credentials', uat:'uat-db-credentials', prod:'prod-db-credentials']
                    def urlMap = [dev:env.DEV_DB_URL, uat:env.UAT_DB_URL, prod:env.PROD_DB_URL]
                    withCredentials([usernamePassword(credentialsId: credsMap[params.ENVIRONMENT], usernameVariable:'DB_USER', passwordVariable:'DB_PASS')]) {
                        bat """
                          cd %WORKSPACE%
                          "${env.LIQUIBASE_HOME}\\liquibase.bat" ^
                          --url=${urlMap[params.ENVIRONMENT]} ^
                          --changeLogFile=changelogs/master-changelog.xml ^
                          --username=%DB_USER% ^
                          --password=%DB_PASS% ^
                          --outputFile=logs/update-${params.ENVIRONMENT}.sql ^
                          updateSQL
                        """
                        archiveArtifacts artifacts: "logs/update-${params.ENVIRONMENT}.sql", fingerprint: true
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    deployToEnvironment(params.ENVIRONMENT, env)
                }
            }
        }
        stage('Post-Deployment Validation') {
            steps {
                script {
                    def credsMap = [dev:'dev-db-credentials', uat:'uat-db-credentials', prod:'prod-db-credentials']
                    def urlMap = [dev:env.DEV_DB_URL, uat:env.UAT_DB_URL, prod:env.PROD_DB_URL]
                    withCredentials([usernamePassword(credentialsId: credsMap[params.ENVIRONMENT], usernameVariable:'DB_USER', passwordVariable:'DB_PASS')]) {
                        bat """
                          cd %WORKSPACE%
                          "${env.LIQUIBASE_HOME}\\liquibase.bat" ^
                          --url=${urlMap[params.ENVIRONMENT]} ^
                          --changeLogFile=changelogs/master-changelog.xml ^
                          --username=%DB_USER% ^
                          --password=%DB_PASS% ^
                          status
                        """
                    }
                }
            }
        }
        stage('Reset Approval After PROD') {
            when { expression { params.ENVIRONMENT == 'prod' } }
            steps {
                script {
                    writeFile file: env.APPROVAL_FILE, text: 'approved=false'
                    echo "Approval flag reset for ${env.PIPELINE_ID} after PROD deployment."
                }
            }
        }
    }
    post {
        success {
            emailext(
                subject: "${params.ENVIRONMENT.toUpperCase()} Deployment SUCCESS for ${env.PIPELINE_ID}",
                body: """
Deployment to ${params.ENVIRONMENT} completed successfully for ${env.PIPELINE_ID}.
Build: ${env.BUILD_NUMBER}
URL: ${env.BUILD_URL}
""",
                to: "gandhikul@gmail.com,dba.support@HINDINDUSTEC.COM"
            )
        }
        failure {
            emailext(
                subject: "${params.ENVIRONMENT.toUpperCase()} Deployment FAILED for ${env.PIPELINE_ID}",
                body: """
Deployment to ${params.ENVIRONMENT} failed for ${env.PIPELINE_ID}.
Build: ${env.BUILD_NUMBER}
URL: ${env.BUILD_URL}
""",
                to: "gandhikul@gmail.com,dba.support@HINDINDUSTEC.COM"
            )
        }
        always {
            cleanWs()
        }
    }
}
def deployToEnvironment(envName, envVars) {
    def credsMap = [dev:'dev-db-credentials', uat:'uat-db-credentials', prod:'prod-db-credentials']
    def urlMap = [dev:envVars.DEV_DB_URL, uat:envVars.UAT_DB_URL, prod:envVars.PROD_DB_URL]
    withCredentials([usernamePassword(credentialsId: credsMap[envName], usernameVariable:'DB_USER', passwordVariable:'DB_PASS')]) {
        bat """
          cd %WORKSPACE%
          "${envVars.LIQUIBASE_HOME}\\liquibase.bat" ^
          --url=${urlMap[envName]} ^
          --changeLogFile=changelogs/master-changelog.xml ^
          --username=%DB_USER% ^
          --password=%DB_PASS% ^
          update
        """
    }
    echo "${envName.toUpperCase()} deployment completed!"
}
