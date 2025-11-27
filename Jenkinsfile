pipeline {
  agent any

  environment {
    IMAGE = "flask_sanket_app"                // image name (change if you want repo/image prefix)
    CONTAINER = "python_hello_student_container" // container name
  }

  stages {
    stage('Checkout') {
      steps {
        echo "Checking out source..."
        checkout scm
      }
    }

    stage('Build Image') {
      steps {
        echo "Building Docker image..."
        sh "sudo docker build -t ${IMAGE}:latest ."
      }
    }

    stage('Run Container') {
      steps {
        echo "Stopping old container if exists..."
        sh """
          if sudo docker ps -a --format '{{.Names}}' | grep -w ${CONTAINER}; then
            sudo docker rm -f ${CONTAINER} || true
          fi
        """

        echo "Running container..."
        sh "sudo docker run -d --name ${CONTAINER} -p 5000:5000 ${IMAGE}:latest"
      }
    }

    stage('Test App') {
      steps {
        echo "Testing app via curl..."
        // Try local request from Jenkins node (assumes Docker host network accessible)
        sh 'sleep 2'
        sh "curl -f http://localhost:5000/ -sS -o /tmp/app_output.txt || (sudo docker logs ${CONTAINER} && false)"
        sh "cat /tmp/app_output.txt"
      }
    }
  }

  post {
    success {
      echo "Pipeline finished: SUCCESS"
    }
    failure {
      echo "Pipeline finished: FAILURE"
      sh "sudo docker ps -a || true"
      sh "sudo docker images || true"
    }
  }
}
