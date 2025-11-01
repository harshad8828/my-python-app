pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Pull code from your GitHub repository
                git branch: 'main', url: 'git@github.com:harshad8828/my-python-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                // Install dependencies from requirements.txt
                sh 'pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                // Run Python unit tests
                sh 'pytest --maxfail=1 --disable-warnings -q'
            }
        }

        stage('Package') {
            steps {
                // Example packaging step
                sh 'python setup.py sdist bdist_wheel'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application...'
                // Add your deployment commands here (e.g., SCP to EC2, Docker push, etc.)
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully 🎉'
        }
        failure {
            echo 'Pipeline failed ❌'
        }
    }
}
