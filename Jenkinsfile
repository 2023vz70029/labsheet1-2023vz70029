pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Pulls the latest code from your GitHub repository
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh '''
                    # Create a virtual environment named 'venv'
                    python3 -m venv venv
                    
                    # Activate the environment
                    . venv/bin/activate
                    
                    # Install dependencies and run tests
                    pip install --upgrade pip
                    pip install pytest
                    pytest test_calculator.py
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                    # Re-activate the environment to access installed tools
                    . venv/bin/activate
                    
                    # Install wheel and package the project
                    pip install wheel
                    python3 setup.py bdist_wheel
                '''
            }
        }
    }
}
