pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Test') {
            steps {
                // Use pip3 and run pytest through python3 for better compatibility
                sh 'python3 -m pip install --user pytest'
                sh 'python3 -m pytest test_calculator.py'
            }
        }
        stage('Package') {
            steps {
                // Use python3 and ensure build is installed
                sh 'python3 -m pip install --upgrade build'
                sh 'python3 -m build'
            }
        }
    }
}
