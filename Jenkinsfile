pipeline {
  agent {
    kubernetes {
      yamlFile 'KubernetesPod.yaml'
    }
  }

  environment {
    FAMILY = 'linux'
    ARCHITECTURE = 'amd64'
  }


  stages {

    stage('prepare') {
      steps {
        container('tools') {
          dir('project') {
            echo "prepare the application (FAMILY=${env.FAMILY}, ARCH=${env.ARCHITECTURE})"
            checkout([
              $class: 'GitSCM',
              branches: [[name: '*/main']],
              userRemoteConfigs: [[url: 'https://github.com/rsmaxwell/diaries.git']],
              extensions: [
                [$class: 'SubmoduleOption',
                  disableSubmodules: false,
                  recursiveSubmodules: true,
                  parentCredentials: true,
                  reference: '',
                  trackingSubmodules: false
                ]
              ]
            ])
            sh('./scripts/prepare.sh')
          }
        }
      }
    }

    stage('test') {
      steps {
        container('node') {
          dir('project/diaries-editor') {
            echo 'run the Editor unit tests (Karma, headless Chromium)'
            sh('bash ./scripts/test.sh')
          }
        }
      }
      post {
        always {
          junit(testResults: 'project/diaries-editor/test-results/*.xml', allowEmptyResults: false)
        }
      }
    }

    stage('image') {
      environment {
        IMAGE_REGISTRY  = 'docker.io'
        IMAGE_NAMESPACE = 'rsmaxwell'
        IMAGE_NAME      = 'diaries-editor'
      }
      steps {
        container('buildkitd') {
          dir('project/diaries-editor') {
            withCredentials([
              usernamePassword(
                credentialsId: 'docker-registry-creds',
                usernameVariable: 'DOCKER_USERNAME',
                passwordVariable: 'DOCKER_PASSWORD'
              )
            ]) {
              echo 'build docker image and publish to docker repository'
              sh('./scripts/image.sh')
            }
          }
        }
      }
    }
  }
}
