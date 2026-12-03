pipeline {
  agent any
  environment {
    DH        = credentials('dockerhub-creds')
    IMAGE     = 'YOUR_DOCKERHUB_USER/crm-app'
    CONTAINER = 'crm'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build image') {
      steps {
        sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .'
      }
    }
    stage('Test') {
      steps {
        sh 'docker run --rm $IMAGE:latest nginx -t'
      }
    }
    stage('Push to Docker Hub') {
      steps {
        sh '''
          echo "$DH_PSW" | docker login -u "$DH_USR" --password-stdin
          docker push $IMAGE:$BUILD_NUMBER
          docker push $IMAGE:latest
        '''
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker pull $IMAGE:$BUILD_NUMBER
          docker rm -f $CONTAINER || true
          docker run -d --name $CONTAINER --restart unless-stopped \
            -p 127.0.0.1:8081:80 $IMAGE:$BUILD_NUMBER
        '''
      }
    }
  }
  post {
    always {
      sh 'docker logout || true'
      sh 'docker image prune -f'
    }
  }
}
