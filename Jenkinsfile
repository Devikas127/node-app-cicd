pipeline {
    agent any

    environment {
        EC2_HOST = 'ubuntu@3.80.224.62'
        APP_DIR  = '/home/ubuntu/node-app'
        SSH_CRED = 'ec2-ssh-key'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install & Test') {
            steps {
                sh 'npm install'
                sh 'npm test'
            }
        }

        stage('Package') {
            steps {
                sh 'tar -czf node-app.tar.gz app.js package.json'
            }
        }

        stage('Deploy to EC2 via SSH') {
            steps {
                sshagent(credentials: ["${SSH_CRED}"]) {
                    sh """
                        scp -o StrictHostKeyChecking=no node-app.tar.gz ${EC2_HOST}:/tmp/
                        ssh -o StrictHostKeyChecking=no ${EC2_HOST} '
                            mkdir -p ${APP_DIR} &&
                            tar -xzf /tmp/node-app.tar.gz -C ${APP_DIR} &&
                            rm -f /tmp/node-app.tar.gz &&
                            sudo systemctl restart node-app
                        '
                    """
                }
            }
        }
    }
}
