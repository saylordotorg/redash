pipeline {
  agent any

  parameters {
    string(name: 'IMAGE_TAG', defaultValue: '', description: 'Optional explicit ECR image tag. Leave blank to use package version + branch + git SHA.')
    string(name: 'ECR_REPOSITORY', defaultValue: 'redash-custom', description: 'Target ECR repository name.')
    string(name: 'AWS_REGION', defaultValue: 'us-east-1', description: 'AWS region for the ECR repository.')
    string(name: 'AWS_ACCOUNT_ID', defaultValue: '806862010366', description: 'AWS account that owns the ECR repository.')
    string(name: 'INSTALL_GROUPS', defaultValue: 'main,all_ds,dev', description: 'Poetry dependency groups to install in the image build.')
  }

  environment {
    ECR_REGISTRY = "${params.AWS_ACCOUNT_ID}.dkr.ecr.${params.AWS_REGION}.amazonaws.com"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Resolve Image Metadata') {
      steps {
        script {
          env.PACKAGE_VERSION = sh(
            returnStdout: true,
            script: "python3 -c \"import json; print(json.load(open('package.json'))['version'])\""
          ).trim()
          env.GIT_SHA_SHORT = sh(
            returnStdout: true,
            script: "git rev-parse --short=12 HEAD"
          ).trim()
          env.BRANCH_SLUG = sh(
            returnStdout: true,
            script: '''
              branch_name="$(git rev-parse --abbrev-ref HEAD)"
              if [ "${branch_name}" = "HEAD" ]; then
                branch_name="detached"
              fi
              printf '%s' "${branch_name}" | tr '[:upper:]' '[:lower:]' | sed -E 's#[^a-z0-9._-]+#-#g; s#^-+##; s#-+$##'
            '''
          ).trim()

          env.RESOLVED_IMAGE_TAG = params.IMAGE_TAG?.trim() ? params.IMAGE_TAG.trim() : "${env.PACKAGE_VERSION}-${env.BRANCH_SLUG}-${env.GIT_SHA_SHORT}"
          env.IMAGE_REF = "${env.ECR_REGISTRY}/${params.ECR_REPOSITORY}:${env.RESOLVED_IMAGE_TAG}"

          writeFile file: '.image-ref', text: "${env.IMAGE_REF}\n"
          echo "Building ${env.IMAGE_REF}"
        }
      }
    }

    stage('Login To ECR') {
      steps {
        sh '''
          set -eu

          aws ecr describe-repositories --repository-names "${ECR_REPOSITORY}" --region "${AWS_REGION}" >/dev/null 2>&1 || \
            aws ecr create-repository --repository-name "${ECR_REPOSITORY}" --region "${AWS_REGION}" >/dev/null

          aws ecr get-login-password --region "${AWS_REGION}" | \
            docker login --username AWS --password-stdin "${ECR_REGISTRY}"
        '''
      }
    }

    stage('Build Image') {
      steps {
        sh '''
          set -eu

          docker build \
            --pull \
            --build-arg install_groups="${INSTALL_GROUPS}" \
            --tag "${IMAGE_REF}" \
            .

          docker image inspect "${IMAGE_REF}" >/dev/null
        '''
      }
    }

    stage('Push Image') {
      steps {
        sh '''
          set -eu
          docker push "${IMAGE_REF}"
        '''
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: '.image-ref', allowEmptyArchive: false
    }
  }
}
