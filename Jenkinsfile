pipeline {
    agent any
    // agent {
    //     docker {
    //         image 'node:16-alpine'
    //         args  '-u root:root'
    //     }
    // }

    stages {
        // stage('Checkout') {
        //     steps {
        //         checkout scm
        //     }
        // }

        stage('Information') {

            steps {

                sh 'echo Build Number: $BUILD_NUMBER'

                sh 'echo Workspace: $WORKSPACE'

                sh 'echo Branch: $BRANCH_NAME'

                sh 'pwd'

            }

        }

        // stage('Install') {
        //     steps {
        //         sh 'npm install --no-audit --no-fund'
        //     }
        // }

        // stage('Build') {
        //     steps {
        //         sh 'npm run build'
        //     }
        // }

        // stage('Archive') {
        //     steps {
        //         archiveArtifacts artifacts: 'build/**', fingerprint: true
        //     }
        // }
    }

    post {
        always {
            echo "Pipeline finished"
        }
    }
}