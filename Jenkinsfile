pipeline {
  agent any
  environment { IMAGE = 'crm-app' }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build') {
      steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' }
    }
    stage('Test') {
      steps { sh 'docker run --rm $IMAGE:latest nginx -t' }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker rm -f crm || true
          docker run -d --name crm --restart unless-stopped -p 127.0.0.1:8081:80 $IMAGE:latest
        '''
      }
    }
  }
  post { always { sh 'docker image prune -f' } }
}
