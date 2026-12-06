// CI for this repo. Jenkins polls the default branch (JCasC in k8s-gitops).
// 1. Build the image on the shared buildkitd (mutual TLS) and push it to
//    Docker Hub with the tag SHORT, the 7-character commit SHA.
// 2. Set that tag in k8s-gitops with ci/bump-image.sh. ArgoCD deploys it.
//
// The three app repos use the same file. Only APP and IMAGE differ.
// No properties([...]) here: it would replace the poll trigger from JCasC.
pipeline {
  agent { label 'buildkit' }
  options {
    disableConcurrentBuilds()
    timeout(time: 30, unit: 'MINUTES')
  }
  environment {
    APP = 'gasmanager'
    IMAGE = 'docker.io/johnbin89/gasmanager'
    // GitHub SSH host keys, from https://api.github.com/meta (ssh_keys),
    // fetched 2026-12-06. They match the fingerprints that GitHub publishes:
    //   ED25519 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
    //   ECDSA   SHA256:p2QAMXNIC1TJYWeIOttrVc98/R1BUFWu3/LiyKgUfQM
    //   RSA     SHA256:uNiVztksCsDhcc0u9e8BujQXVUpKZIDTMczCvj3tD2s
    GITHUB_KNOWN_HOSTS = '''github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
github.com ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBEmKSENjQEezOmxkZMy7opKgwFB9nkt5YRrYMjNuG5N87uRgg6CLrbo5wAdT/y6v0mKV0U2w0WZ2YB/++Tpockg=
github.com ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCj7ndNxQowgcQnjshcLrqPEiiphnt+VTTvDP6mHBL9j1aNUkY4Ue1gvwnGLVlOhGeYrnZaMgRK6+PKCUXaDbC7qtbW8gIkhL7aGCsOr/C56SJMy/BCZfxd1nWzAOxSDPgVsmerOBYfNqltV9/hWCqBywINIR+5dIg6JTJ72pcEpEjcYgXkE2YEFXV1JHnsKgbLWNlhScqb2UmyRkQyytRLtL+38TGxkxCflmO+5Z8CSSNY7GidjMIZ7Q4zMjA2n1nGrlTDkzwDCsw+wqFPGQA179cnfGWOWRVruj16z6XyvxvjJwbz0wQZ75XK5tKSb7FNyeIEs4TT4jk+S4dhPeAUC5y+bDYirYgM4GC7uEnztnZyaVWQ7B381AK4Qdrwt51ZqExKbQpTUNn+EjqoTwvqNj4kqx5QUCI0ThS/YkOxJCXmPUWZbhjpCg56i+2aB6CmK2JGhn57K5mj0MNdBXA4/WnwH6XoPWJzK5Nyu2zB3nAZp+S5hpQs+p1vN1/wsjk='''
  }
  stages {
    stage('Build and push') {
      steps {
        script {
          env.SHORT = sh(returnStdout: true, script: 'git rev-parse --short=7 HEAD').trim()
        }
        container('buildctl') {
          withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
            // Single quotes: the shell expands the variables, not Groovy.
            // set +x: Jenkins runs sh with -x, and the trace would show the
            // base64 auth string, which Jenkins does not mask.
            // DOCKER_CONFIG is in WORKSPACE_TMP (<workspace>@tmp), so it is
            // not part of the build context that goes to buildkitd.
            sh '''
              set +x
              set -eu
              export DOCKER_CONFIG="$WORKSPACE_TMP/docker"
              trap 'rm -rf "$DOCKER_CONFIG"' EXIT
              umask 077
              mkdir -p "$DOCKER_CONFIG"
              chmod 700 "$DOCKER_CONFIG"
              printf '{"auths":{"https://index.docker.io/v1/":{"auth":"%s"}}}' \
                "$(printf '%s:%s' "$DH_USER" "$DH_TOKEN" | base64 -w0)" > "$DOCKER_CONFIG/config.json"
              echo "building $IMAGE:$SHORT"
              buildctl --addr tcp://buildkitd.buildkit.svc:1234 \
                --tlsservername buildkitd.buildkit.svc \
                --tlscacert /certs/ca.crt --tlscert /certs/tls.crt --tlskey /certs/tls.key \
                build --frontend dockerfile.v0 \
                --local context=. --local dockerfile=. \
                --output "type=image,name=$IMAGE:$SHORT,push=true"
            '''
          }
        }
      }
    }
    stage('Bump tag in k8s-gitops') {
      steps {
        container('tools') {
          sshagent(credentials: ['k8s-gitops-write']) {
            sh '''
              set -eu
              kh="$WORKSPACE_TMP/github_known_hosts"
              printf '%s\\n' "$GITHUB_KNOWN_HOSTS" > "$kh"
              export GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=$kh -o StrictHostKeyChecking=yes"
              repo="$WORKSPACE_TMP/k8s-gitops"
              rm -rf "$repo"
              git clone -q --depth 1 --branch main git@github.com:Johnbin89/k8s-gitops.git "$repo"
              cd "$repo"
              ci/bump-image.sh "$APP" "$IMAGE" "$SHORT"
            '''
          }
        }
      }
    }
  }
  post {
    always {
      // The trap above removes it too. This also covers an aborted build.
      container('buildctl') {
        sh 'rm -rf "$WORKSPACE_TMP/docker"'
      }
    }
  }
}
