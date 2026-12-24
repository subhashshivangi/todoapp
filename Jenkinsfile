
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/subhashshivangi/todoapp.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('MySQL Database') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'mysql-db-credentials',
                    usernameVariable: 'DB_USER',
                    passwordVariable: 'DB_PASSWORD'
                )]) {
                    sh '''
                        MYSQL_PWD="$DB_PASSWORD" mysql \
                        -h 172.31.38.130 \
                        -P 3306 \
                        -u "$DB_USER" \
                        webapp_todo < src/main/resources/db/db.sql
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t todoapp:latest .
                '''
            }
        }

        stage('Deploy Docker Container') {
            steps {
                sh '''
                    docker rm -f todoapp-container || true

                    docker run -d \
                    --name todoapp-container \
                    --restart unless-stopped \
                    -p 9090:8080 \
                    todoapp:latest
                '''
            }
        }
    }
}
