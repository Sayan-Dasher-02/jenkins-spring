pipeline {
    agent any

    stages {
        stage('Github Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Sayan-Dasher-02/spring-petclinic-k8.git'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
    
    post {
        success {
            mail(
                to: 'sayanmon2021dal@gmail.com',
                cc: '2470051@kiit.ac.in',
                bcc: '22054454@kiit.ac.in',
                subject: "SUCCESS: ${env.JOB_NAME} | Build #${env.BUILD_NUMBER}",
                body: """
Good news! 🎉 The build completed successfully.

Job Name    : ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build ID    : ${env.BUILD_ID}
Status      : SUCCESS
Build URL   : ${env.BUILD_URL}

Regards,
Jenkins
"""
            )
        }

        failure {
            mail(
                to: '2470051@kiit.ac.in',
                subject: "FAILURE: ${env.JOB_NAME} | Build #${env.BUILD_NUMBER}",
                body: """
Oops! ❌ The build has failed.

Job Name    : ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build ID    : ${env.BUILD_ID}
Status      : FAILURE
Build URL   : ${env.BUILD_URL}

Please check the console logs for details.

Regards,
Jenkins
"""
            )
        }
    }
}
