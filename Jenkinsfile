// Jenkinsfile for nordic-cloud-root/amazon-bedrock-agents-healthcare-lifesciences
// Place at the REPO ROOT of the fork. Multibranch Pipeline, Script Path: Jenkinsfile
//
// Why this does not call ./deploy.sh or agent/deploy.py: both call agentcore commands
// (init, validate, deploy -y, --dry-run) that do not exist in @aws/agentcore 1.2.0 or the
// latest release. Verified from `agentcore --help` / `agentcore deploy --help` on the server.
// So the pipeline validates the agent (tests + ARM64 image build) on every run, and the
// deploy stage uses the AWS API directly (ECR + bedrock-agentcore-control). The deploy stage
// has NOT been run yet: treat the first DEPLOY=true run as a test.
//
// Credentials: the EC2 instance role (jenkins-agentcore-build-role). No keys in Jenkins.

pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 60, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '20'))
    skipDefaultCheckout(true)   // we check out explicitly in the 'Checkout (SCM)' stage
  }

  parameters {
    string(name: 'AGENT_NAME', defaultValue: '19-UniProt-protein-search-agent',
           description: 'Folder under agents_catalog/ (must contain agentcore/)')
    string(name: 'DOCKERFILE', defaultValue: '.bedrock_agentcore/uniprot_search/Dockerfile',
           description: 'Dockerfile path relative to agents_catalog/<agent>/agentcore/')
    booleanParam(name: 'DEPLOY', defaultValue: false,
           description: 'Push image to ECR and create/update the AgentCore Runtime')
    string(name: 'RUNTIME_ROLE_ARN', defaultValue: '',
           description: 'IAM role the Runtime assumes (required when DEPLOY=true)')
    string(name: 'AWS_REGION', defaultValue: 'us-east-1', description: 'AWS region')
  }

  environment {
    // Map every parameter explicitly. On the first run after the parameters are added,
    // Jenkins does not export them to the shell, but params.X still returns the default.
    AGENT_NAME         = "${params.AGENT_NAME}"
    DOCKERFILE         = "${params.DOCKERFILE}"
    RUNTIME_ROLE_ARN   = "${params.RUNTIME_ROLE_ARN}"
    AWS_REGION         = "${params.AWS_REGION}"
    AWS_DEFAULT_REGION = "${params.AWS_REGION}"
    AWS_PAGER          = ''
    AGENT_DIR          = "agents_catalog/${params.AGENT_NAME}/agentcore"
  }

  stages {
    stage('Checkout (SCM)') {
      steps {
        // 'scm' is the repo/branch/credentials the job itself is configured with
        // (Multibranch GitHub source, or "Pipeline script from SCM"), so the
        // Jenkinsfile and the code always come from the same commit.
        checkout scm
        sh 'git log -1 --oneline'
      }
    }

    stage('Who am I') {
      steps {
        sh 'aws sts get-caller-identity'
        sh 'test -d "$AGENT_DIR" || { echo "No such agent dir: $AGENT_DIR"; ls agents_catalog; exit 1; }'
      }
    }

    stage('Unit tests') {
      steps {
        dir(env.AGENT_DIR) {
          sh '''
            set -e
            python3.13 -m venv .venv
            python3.13 -c "import tomllib;print('\\n'.join(tomllib.load(open('pyproject.toml','rb'))['project']['dependencies']))" > /tmp/req-${BUILD_TAG}.txt
            .venv/bin/pip install -q -r /tmp/req-${BUILD_TAG}.txt pytest pytest-asyncio
            .venv/bin/python -m pytest tests -q
          '''
        }
      }
    }

    stage('Build ARM64 image') {
      steps {
        dir(env.AGENT_DIR) {
          sh '''
            set -e
            # Docker image names must be lowercase
            IMAGE="$(echo "agent-${AGENT_NAME}" | tr 'A-Z' 'a-z'):${BUILD_NUMBER}"
            docker buildx build --platform linux/arm64 --load -f "${DOCKERFILE}" -t "$IMAGE" .
            docker image inspect "$IMAGE" --format '{{.Architecture}} {{.Size}}'
          '''
        }
      }
    }

    stage('Approve deploy') {
      when { expression { params.DEPLOY } }
      steps {
        input message: "Push ${params.AGENT_NAME} to ECR and create/update the AgentCore Runtime in ${params.AWS_REGION}?", ok: 'Deploy'
      }
    }

    stage('Push to ECR') {
      when { expression { params.DEPLOY } }
      steps {
        sh '''
          set -e
          test -n "$RUNTIME_ROLE_ARN" || { echo "RUNTIME_ROLE_ARN is required"; exit 1; }
          ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
          REPO=$(echo "agentcore-${AGENT_NAME}" | tr 'A-Z' 'a-z')
          REGISTRY="${ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com"
          aws ecr describe-repositories --repository-names "$REPO" >/dev/null 2>&1 || \
            aws ecr create-repository --repository-name "$REPO" >/dev/null
          aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"
          LOCAL_IMAGE="$(echo "agent-${AGENT_NAME}" | tr 'A-Z' 'a-z'):${BUILD_NUMBER}"
          docker tag "$LOCAL_IMAGE" "$REGISTRY/$REPO:${BUILD_NUMBER}"
          docker push "$REGISTRY/$REPO:${BUILD_NUMBER}"
          echo "$REGISTRY/$REPO:${BUILD_NUMBER}" > image-uri.txt
        '''
      }
    }

    stage('Create or update Runtime') {
      when { expression { params.DEPLOY } }
      steps {
        sh '''
          set -e
          IMAGE_URI=$(cat image-uri.txt)
          # Runtime names allow letters, digits and underscores only
          RT_NAME=$(echo "${AGENT_NAME}" | sed 's/[^A-Za-z0-9]/_/g' | sed 's/^[0-9_]*//' | cut -c1-48)
          RT_NAME="a_${RT_NAME}"
          EXISTING=$(aws bedrock-agentcore-control list-agent-runtimes \
            --query "agentRuntimes[?agentRuntimeName=='${RT_NAME}'].agentRuntimeId | [0]" --output text)
          if [ "$EXISTING" = "None" ] || [ -z "$EXISTING" ]; then
            aws bedrock-agentcore-control create-agent-runtime \
              --agent-runtime-name "$RT_NAME" \
              --agent-runtime-artifact "containerConfiguration={containerUri=${IMAGE_URI}}" \
              --role-arn "$RUNTIME_ROLE_ARN" \
              --network-configuration networkMode=PUBLIC
          else
            aws bedrock-agentcore-control update-agent-runtime \
              --agent-runtime-id "$EXISTING" \
              --agent-runtime-artifact "containerConfiguration={containerUri=${IMAGE_URI}}" \
              --role-arn "$RUNTIME_ROLE_ARN" \
              --network-configuration networkMode=PUBLIC
          fi
        '''
      }
    }
  }

  post {
    cleanup {
      sh 'docker image prune -f || true'
    }
  }
}
