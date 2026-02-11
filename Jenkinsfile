pipeline {
    agent any

    environment {
        // 定义环境变量
        DOCKER_IMAGE_NAME = 'gpt-researcher-backend'
        DOCKER_CONTAINER_NAME = 'gpt-researcher-backend'
        PORT = '8000'
    }

    stages {
        stage('Checkout') {
            steps {
                // 拉取代码
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // 构建 Docker 镜像
                    sh "docker build -t ${DOCKER_IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Stop & Remove Old Container') {
            steps {
                script {
                    // 尝试停止并删除旧容器（如果存在）
                    try {
                        sh "docker stop ${DOCKER_CONTAINER_NAME}"
                        sh "docker rm ${DOCKER_CONTAINER_NAME}"
                    } catch (Exception e) {
                        echo "No existing container to stop/remove or error occurred: ${e.message}"
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    // 启动新容器
                    // 注意：实际生产环境中，敏感信息如 API KEY 应在 Jenkins 凭据管理中配置，并在此处通过 withCredentials 注入
                    sh """
                        docker run -d \
                        -p ${PORT}:8000 \
                        -e OPENAI_API_KEY=\${OPENAI_API_KEY} \
                        -e TAVILY_API_KEY=\${TAVILY_API_KEY} \
                        -e CORS_ALLOW_ORIGINS=\${CORS_ALLOW_ORIGINS} \
                        --name ${DOCKER_CONTAINER_NAME} \
                        ${DOCKER_IMAGE_NAME}:latest
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }
        failure {
            echo 'Deployment failed!'
        }
    }
}
