pipeline {
  agent { label 'jenkins' }

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  environment {
    IMAGE = 'famidha/crm-app'
    CONTAINER = 'artem-clava-site'
    HOST_PORT = '8081'
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Validate site') {
      steps {
        sh '''
          set -eu
          test -s index.html
          grep -q '<title>Artem Clava' index.html
          grep -q 'id="main-content"' index.html
        '''
      }
    }

    stage('Build image') {
      steps {
        sh '''
          set -eu
          docker build --pull -t "$IMAGE:$BUILD_NUMBER" -t "$IMAGE:latest" .
          docker run --rm "$IMAGE:$BUILD_NUMBER" nginx -t
        '''
      }
    }

    stage('Push image') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
          sh '''
            set -eu
            printf '%s' "$DH_TOKEN" | docker login --username "$DH_USER" --password-stdin
            docker push "$IMAGE:$BUILD_NUMBER"
            docker push "$IMAGE:latest"
          '''
        }
      }
    }

    stage('Deploy') {
      steps {
        sh '''
          set -eu
          docker pull "$IMAGE:$BUILD_NUMBER"
          docker rm --force "$CONTAINER" >/dev/null 2>&1 || true
          docker run --detach --name "$CONTAINER" --restart unless-stopped --publish "0.0.0.0:$HOST_PORT:80" "$IMAGE:$BUILD_NUMBER"

          for attempt in $(seq 1 20); do
            if docker exec "$CONTAINER" wget -q -O /dev/null http://127.0.0.1/; then
              echo "Site deployed on Jenkins agent with label jenkins at port $HOST_PORT"
              exit 0
            fi
            sleep 2
          done
          docker logs "$CONTAINER" || true
          docker rm --force "$CONTAINER" || true
          exit 1
        '''
      }
    }
  }

  post {
    always { sh 'docker logout >/dev/null 2>&1 || true' }
  }
}
