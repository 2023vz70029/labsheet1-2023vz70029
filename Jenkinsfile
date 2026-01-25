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
                // Install pytest if not present, then run tests
                sh 'pip install pytest'
                sh 'pytest test_calculator.py'
            }
        }
        stage('Package') {
            steps {
                sh 'python -m pip install --upgrade build'
                sh 'python -m build'
            }
        }
    }
}
