def installPythonDeps() {
    dir("python-greetings-install") {
        deleteDir()
    }

    dir("python-greetings-install") {
        echo "Cloning python-greetings repository..."
        git branch: 'main', url: 'https://github.com/mtararujs/python-greetings'

        echo "Listing project files..."
        sh "ls -la"

        echo "Creating Python virtual environment..."
        sh "python3 -m venv venv"

        echo "Installing Python dependencies..."
        sh "./venv/bin/python -m pip install -r requirements.txt"
    }
}

def deployApp(envName, port) {
    dir("python-greetings-${envName}") {
        deleteDir()
    }

    dir("python-greetings-${envName}") {
        echo "Cloning python-greetings repository for ${envName}..."
        git branch: 'main', url: 'https://github.com/mtararujs/python-greetings'

        echo "Creating Python virtual environment for ${envName}..."
        sh "python3 -m venv venv"

        echo "Installing Python dependencies for ${envName}..."
        sh "./venv/bin/python -m pip install -r requirements.txt"

        echo "Stopping old PM2 process for ${envName} if it exists..."
        sh "pm2 delete greetings-app-${envName} || true"

        echo "Starting application in ${envName} on port ${port}..."
        sh """
            pm2 start app.py \
            --name greetings-app-${envName} \
            --interpreter ./venv/bin/python \
            -- --port ${port}
        """
    }
}

def runTests(envName) {
    dir("course-js-api-framework-${envName}") {
        deleteDir()
    }

    dir("course-js-api-framework-${envName}") {
        echo "Cloning API test repository for ${envName}..."
        git branch: 'main', url: 'https://github.com/mtararujs/course-js-api-framework'

        echo "Installing npm dependencies for ${envName} tests..."
        sh "npm install"

        echo "Running API tests for ${envName}..."
        sh "npm run greetings greetings_${envName}"
    }
}

pipeline {
    agent { label 'local' }

    stages {
        stage('install-pip-deps') {
            steps {
                echo "Installing all required Python dependencies..."
                installPythonDeps()
            }
        }

        stage('deploy-to-dev') {
            steps {
                echo "Deploying application to DEV..."
                deployApp("dev", "7001")
            }
        }

        stage('tests-on-dev') {
            steps {
                echo "Running tests on DEV..."
                runTests("dev")
            }
        }

        stage('deploy-to-stg') {
            steps {
                echo "Deploying application to STG..."
                deployApp("stg", "7002")
            }
        }

        stage('tests-on-stg') {
            steps {
                echo "Running tests on STG..."
                runTests("stg")
            }
        }

        stage('deploy-to-preprod') {
            steps {
                echo "Deploying application to PREPROD..."
                deployApp("preprod", "7003")
            }
        }

        stage('tests-on-preprod') {
            steps {
                echo "Running tests on PREPROD..."
                runTests("preprod")
            }
        }

        stage('deploy-to-prod') {
            steps {
                echo "Deploying application to PROD..."
                deployApp("prod", "7004")
            }
        }

        stage('tests-on-prod') {
            steps {
                echo "Running tests on PROD..."
                runTests("prod")
            }
        }
    }
}
