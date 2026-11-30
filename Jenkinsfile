
pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['docker-desktop', 'local-minikube', 'docker-standalone', 'staging-cluster'],
            description: 'Select deployment environment'
        )
        booleanParam(
            name: 'SKIP_TESTS',
            defaultValue: false,
            description: 'Skip test execution'
        )
        string(
            name: 'IMAGE_TAG_OVERRIDE',
            defaultValue: '',
            description: 'Optional Docker image tag override'
        )
    }

    environment {
        APP_NAME = 'smartserve'
        IMAGE_NAME = 'smartserve'
        APP_VERSION = '1.0.0'
        DOCKER_TAG = "${params.IMAGE_TAG_OVERRIDE ?: '1.0.0'}"
        FULL_IMAGE_NAME = "${IMAGE_NAME}:${DOCKER_TAG}"
        LATEST_IMAGE_NAME = "${IMAGE_NAME}:latest"
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    stages {
        stage('1. Checkout Source Code') {
            steps {
                echo 'Checking out SmartServe source code...'
                checkout scm
            }
        }

        stage('2. Maven Build & Test') {
            steps {
                script {
                    if (isUnix()) {
                        if (params.SKIP_TESTS) {
                            sh './mvnw clean compile -DskipTests'
                        } else {
                            sh './mvnw clean test'
                        }
                    } else {
                        if (params.SKIP_TESTS) {
                            bat 'mvn clean compile -DskipTests'
                        } else {
                            bat 'mvn clean test'
                        }
                    }
                }
            }
        }

        stage('3. Package Executable JAR') {
            steps {
                script {
                    if (isUnix()) {
                        sh './mvnw package -DskipTests'
                    } else {
                        bat 'mvn package -DskipTests'
                    }
                }
            }
        }

        stage('4. Build Docker Image') {
            steps {
                script {
                    if (isUnix()) {
                        sh "docker build -t ${FULL_IMAGE_NAME} ."
                        sh "docker tag ${FULL_IMAGE_NAME} ${LATEST_IMAGE_NAME}"
                    } else {
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t %FULL_IMAGE_NAME% .'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" tag %FULL_IMAGE_NAME% %LATEST_IMAGE_NAME%'
                    }
                }
            }
        }

        stage('5. Verify Kubernetes Environment') {
            when {
                expression {
                    params.ENVIRONMENT == 'docker-desktop' ||
                    params.ENVIRONMENT == 'local-minikube' ||
                    params.ENVIRONMENT == 'staging-cluster'
                }
            }
            steps {
                script {
                    if (isUnix()) {
                        sh 'kubectl config current-context'
                        sh 'kubectl get nodes'
                    } else {
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" config current-context'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" get nodes'
                    }
                }
            }
        }

        stage('6. Deploy to Kubernetes') {
            when {
                expression {
                    params.ENVIRONMENT == 'docker-desktop' ||
                    params.ENVIRONMENT == 'local-minikube' ||
                    params.ENVIRONMENT == 'staging-cluster'
                }
            }
            steps {
                script {
                    if (isUnix()) {
                        sh 'kubectl apply -f k8s/'
                        sh "kubectl set image deployment/smartserve-deployment smartserve-app=${FULL_IMAGE_NAME}"
                    } else {
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" apply -f k8s/mongodb-pvc.yaml'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" apply -f k8s/mongodb-service.yaml'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" apply -f k8s/mongodb-deployment.yaml'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" apply -f k8s/configmap.yaml'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" apply -f k8s/secret.yaml'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" apply -f k8s/service.yaml'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" apply -f k8s/deployment.yaml'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" set image deployment/smartserve-deployment smartserve-app=%FULL_IMAGE_NAME%'
                    }
                }
            }
        }

        stage('7. Verify Deployment') {
            when {
                expression {
                    params.ENVIRONMENT == 'docker-desktop' ||
                    params.ENVIRONMENT == 'local-minikube' ||
                    params.ENVIRONMENT == 'staging-cluster'
                }
            }
            steps {
                script {
                    if (isUnix()) {
                        sh 'kubectl rollout status deployment/smartserve-deployment'
                        sh 'kubectl get pods'
                        sh 'kubectl get services'
                    } else {
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" rollout status deployment/smartserve-deployment'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" get pods'
                        bat '"C:\\Users\\madug\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe" --kubeconfig="C:\\Users\\madug\\.kube\\config" get services'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'SmartServe pipeline completed successfully!'
        }
        failure {
            echo 'SmartServe pipeline failed. Check the console output.'
        }
        always {
            echo 'Pipeline execution finished.'
            cleanWs deleteDirs: false, notFailBuild: true
        }
    }
}
