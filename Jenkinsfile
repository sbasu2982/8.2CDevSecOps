pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sbasu2982/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    def testStatus = bat(
                        script: 'npm test > test-results.log 2>&1',
                        returnStatus: true
                    )

                    def status = testStatus == 0 ? 'SUCCESS' : 'FAILURE'

                    emailext(
                        to: 'savita.developer03@gmail.com',
                        subject: "Jenkins Unit Tests: ${status} - Build #${env.BUILD_NUMBER}",
                        body: """Jenkins Test Stage Notification

Job: ${env.JOB_NAME}
Build: ${env.BUILD_NUMBER}
Stage: Run Tests
Status: ${status}

Please find the attached test execution log.
""",
                        attachmentsPattern: 'test-results.log'
                    )
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                bat 'npm run coverage || exit /b 0'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                script {
                    def auditStatus = bat(
                        script: 'npm audit > npm-audit.log 2>&1',
                        returnStatus: true
                    )

                    def status = auditStatus == 0 ? 'SUCCESS' : 'FAILURE'

                    emailext(
                        to: 'savita.developer03@gmail.com',
                        subject: "Jenkins Security Scan: ${status} - Build #${env.BUILD_NUMBER}",
                        body: """Jenkins Security Scan Notification

Job: ${env.JOB_NAME}
Build: ${env.BUILD_NUMBER}
Stage: NPM Audit (Security Scan)
Status: ${status}

Please find the attached npm security audit report.
""",
                        attachmentsPattern: 'npm-audit.log'
                    )
                }
            }
        }
    }
}