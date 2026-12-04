pipeline {
    agent any
    stages {
        stage('Git') {
            steps { checkout scm }
        }
        stage('Maven build') {
            steps {
                dir('apps/server') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }
        stage('Docker image') {
            steps {
                dir('apps/server') {
                    sh 'docker build -f Dockerfile.server -t narimen123/achat-devops:1.0.0 .'
                }
            }
        }
        stage('Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo $P | docker login -u $U --password-stdin'
                    sh 'docker push narimen123/achat-devops:1.0.0'
                }
            }
        }
        stage('Docker-compose') {
            steps {
                sh 'docker compose up -d'
            }
        }
        stage('Monitoring') {
            steps {
                sh '''
                    docker rm -f prometheus grafana cadvisor || true
                    docker compose up -d prometheus grafana cadvisor
                    sleep 20
                    echo "=== Conteneurs monitoring ==="
                    docker ps --filter "name=prometheus" --filter "name=grafana" --filter "name=cadvisor"
                    echo "=== Prometheus ready ==="
                    curl -sf http://192.168.33.10:9090/-/ready
                    echo "=== Grafana health ==="
                    curl -sf http://192.168.33.10:3000/api/health
                    echo "=== Targets ==="
                    curl -s http://192.168.33.10:9090/api/v1/targets | grep -o '"health":"[a-z]*"'
                '''
            }
        }
    }
}
