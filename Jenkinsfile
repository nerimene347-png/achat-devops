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
                sh '''
                    docker rm -f nx_ng_spring_boot-app-achat-1 nx_ng_spring_boot-postgresdb-1 || true
                    docker compose up -d postgresdb app-achat
                '''
            }
        }
        stage('Monitoring') {
            steps {
                withCredentials([string(credentialsId: 'jenkins-token', variable: 'T')]) {
                    sh '''
                        printf '%s' "$T" > jenkins_token
                        chmod 644 jenkins_token
                        docker rm -f prometheus grafana cadvisor || true
                        docker compose up -d prometheus grafana cadvisor

                        echo "=== Prometheus ready ==="
                        for i in $(seq 1 30); do
                            curl -sf http://192.168.33.10:9090/-/ready && break
                            echo "attente prometheus ($i)..."; sleep 5
                        done
                        curl -sf http://192.168.33.10:9090/-/ready

                        echo "=== Grafana health ==="
                        for i in $(seq 1 30); do
                            curl -sf http://192.168.33.10:3000/api/health && break
                            echo "attente grafana ($i)..."; sleep 5
                        done
                        curl -sf http://192.168.33.10:3000/api/health

                        echo "=== Targets ==="
                        sleep 15
                        curl -s http://192.168.33.10:9090/api/v1/targets | grep -o '"health":"[a-z]*"'
                    '''
                }
            }
        }
    }
    post {
        success {
            mail to: 'narimenguesmi029@gmail.com',
                 subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Job: ${env.JOB_NAME}\nBuild: #${env.BUILD_NUMBER}\nLogs: ${env.BUILD_URL}console"
        }
        failure {
            mail to: 'narimenguesmi029@gmail.com',
                 subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Job: ${env.JOB_NAME}\nBuild: #${env.BUILD_NUMBER}\nLogs: ${env.BUILD_URL}console"
        }
    }
}
