pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/phanivighnasri/CI_CD_project.git'
            }
        }

        stage('Build & Test') {
            steps {
                sh '''
                echo "Running tests only"
                python3 -m pytest
                '''
            }
        }

        stage('Run Server (Temporary)') {
            steps {
                sh '''
                pkill -f app.py || true
                nohup python3 app.py > output.log 2>&1 &
                sleep 5
                curl http://127.0.0.1:5000
                pkill -f app.py || true
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh 'cp app.py /var/lib/jenkins/deployment/'
            }
        }
    }
}
