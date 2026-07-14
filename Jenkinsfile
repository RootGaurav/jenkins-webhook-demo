pipeline {
    agent { label 'linux-build' }

    environment {
        REPO     = "${env.GIT_URL}"
        BRANCH   = "${env.GIT_BRANCH}"
        COMMIT   = "${env.GIT_COMMIT?.take(7)}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Triggered by push to : ${BRANCH}"
                echo "Commit: ${COMMIT}"
                echo "Running on agent: ${env.NODE_NAME}"
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh '''
                    echo "=============================="
                    echo " BUILD STAGE"
                    echo "=============================="
                    echo "Workspace: ${WORKSPACE}"
                    echo "Branch   : ${GIT_BRANCH}"
                    echo "Commit   : ${GIT_COMMIT}"

                    # Simulate build
                    mkdir -p dist
                    echo "built-at=$(date)" > dist/build-info.txt
                    cat dist/build-info.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    echo "=============================="
                    echo " TEST STAGE"
                    echo "=============================="
                    # Simulate tests
                    echo "Running unit tests..."
                    sleep 1
                    echo "PASS: test_001"
                    echo "PASS: test_002"
                    echo "PASS: test_003"
                    echo "All tests passed."
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                    echo "=============================="
                    echo " PACKAGE STAGE"
                    echo "=============================="
                    tar -czf dist/app-${BUILD_NUMBER}.tar.gz dist/build-info.txt
                    echo "Package created: app-${BUILD_NUMBER}.tar.gz"
                    ls -lh dist/
                '''
                archiveArtifacts artifacts: 'dist/*.tar.gz', fingerprint: true
            }
        }

        stage('Deploy (demo)') {
            steps {
                echo "=============================="
                echo " DEPLOY STAGE (demo — no real deploy)"
                echo "=============================="
                echo "Would deploy build #${BUILD_NUMBER} here."
                echo "Artifact: dist/app-${BUILD_NUMBER}.tar.gz"
            }
        }
    }

    post {
        success {
            echo "Pipeline SUCCESS — build #${BUILD_NUMBER} on ${BRANCH}"
        }
        failure {
            echo "Pipeline FAILED — check logs for build #${BUILD_NUMBER}"
        }
        always {
            echo "Finished at: ${new Date()}"
            cleanWs()   // wipe workspace after every run
        }
    }
}
