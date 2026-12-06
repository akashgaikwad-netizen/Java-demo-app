
@Library('my-shared-library') _

pipeline {
    agent any

    parameters {
        choice(
            name: 'action',
            choices: 'create\ndelete',
            description: 'Choose create or delete'
        )

        string(
            name: 'ImageName',
            defaultValue: 'Java-demo-app',
            description: 'Name of Docker image'
        )

        string(
            name: 'ImageTag',
            defaultValue: 'v1',
            description: 'Tag of Docker image'
        )

        string(
            name: 'DockerHubUser',
            defaultValue: 'YOUR_DOCKERHUB_USERNAME',
            description: 'Docker Hub username'
        )
    }

    stages {

        // 1. Git Checkout
        stage('Git Checkout') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                gitCheckout(
                    branch: 'main',
                    url: 'https://github.com/akashgaikwad-netizen/Java-demo-app.git'
                )
            }
        }

        // 2. Maven Unit Testing
        stage('Unit Test Maven') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    mvnTest()
                }
            }
        }

        // 3. Maven Integration Testing
        stage('Integration Test Maven') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    mvnIntegrationTest()
                }
            }
        }

        // 4. SonarQube Static Code Analysis
        stage('Static Code Analysis: SonarQube') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    statiCodeAnalysis()
                }
            }
        }

        // 5. SonarQube Quality Gate
        stage('Quality Gate Status Check: SonarQube') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    QualityGateStatus()
                }
            }
        }

        // 6. Maven Build
        stage('Maven Build') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    mvnBuild()
                }
            }
        }

        // 7. Docker Image Build
        stage('Docker Image Build') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    dockerBuild(
                        params.ImageName,
                        params.ImageTag,
                        params.DockerHubUser
                    )
                }
            }
        }

        // 8. Trivy Docker Image Scan
        stage('Docker Image Scan: Trivy') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    dockerImageScan(
                        params.ImageName,
                        params.ImageTag,
                        params.DockerHubUser
                    )
                }
            }
        }

        // 9. Push Docker Image to DockerHub
        stage('Docker Image Push: DockerHub') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    dockerImagePush(
                        params.ImageName,
                        params.ImageTag,
                        params.DockerHubUser
                    )
                }
            }
        }

        // 10. Docker Image Cleanup
        stage('Docker Image Cleanup') {
            when {
                expression { params.action == 'create' }
            }
            steps {
                script {
                    dockerImageCleanup(
                        params.ImageName,
                        params.ImageTag,
                        params.DockerHubUser
                    )
                }
            }
        }

        // 11. Delete Docker Image
        stage('Delete Docker Image') {
            when {
                expression { params.action == 'delete' }
            }
            steps {
                script {
                    dockerImageCleanup(
                        params.ImageName,
                        params.ImageTag,
                        params.DockerHubUser
                    )
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check the Jenkins console output.'
        }

        always {
            echo "Pipeline execution completed. Action: ${params.action}"
        }
    }
}

