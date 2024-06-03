1. Follow [Authenticating to the GitHub API](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners-with-actions-runner-controller/authenticating-to-the-github-api) to setup a GitHub App.

We already have an app - [Longhorn GitHub Runners](https://github.com/organizations/longhorn/settings/installations/50407658).

2. Deploy [gha-runner-scale-set-controller](https://github.com/actions/actions-runner-controller/tree/master/charts/gha-runner-scale-set-controller).

```
NAMESPACE="github-runner"
helm install arc \
    --namespace "${NAMESPACE}" \
    --create-namespace \
    --set replicaCount=3 \
    oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
```

3. Create a secret for authentication.

We can get app information from [Longhorn GitHub Runners](https://github.com/organizations/longhorn/settings/installations/50407658).

```
GITHUB_CONFIG_SECRET="github-runners-config"
GITHUB_APP_ID="<github app id>"
GITHUB_APP_INSTALLATION_ID="<github installation id>"
GITHUB_APP_PRIVATE_KEY=$(cat <pem file path>)
kubectl create secret generic ${GITHUB_CONFIG_SECRET} \
   --namespace=${NAMESPACE} \
   --from-literal=github_app_id=${GITHUB_APP_ID} \
   --from-literal=github_app_installation_id=${GITHUB_APP_INSTALLATION_ID} \
   --from-literal=github_app_private_key=${GITHUB_APP_PRIVATE_KEY}
```

4. Setup AMD64 runners.

```
AMD64_INSTALLATION_NAME="longhorn-infra-amd64-runners"
GITHUB_CONFIG_URL="https://github.com/longhorn"
helm install "${AMD64_INSTALLATION_NAME}" \
    --namespace "${NAMESPACE}" \
    --create-namespace \
    --set githubConfigUrl="${GITHUB_CONFIG_URL}" \
    --set githubConfigSecret="${GITHUB_CONFIG_SECRET}" \
    --set maxRunners=5 \
    --set minRunners=1 \
    --set runnerGroup="longhorn-infra" \
    --set template.spec.nodeSelector."kubernetes\\.io/arch"=amd64 \
    oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

5. Run `kubectl edit AutoscalingRunnerSet -n github-runner longhorn-infra-amd64-runners` to change AMD64 runners with following `.spec.template`.

```yaml
spec:
  # other fields ...
  template:
    spec:
      containers:
      - command:
        - /home/runner/run.sh
        env:
        - name: DOCKER_HOST
          value: unix:///var/run/docker.sock
        - name: RUNNER_WAIT_FOR_DOCKER_IN_SECONDS
          value: "120"
        image: ghcr.io/actions/actions-runner:latest
        name: runner
        securityContext:
          privileged: true
        volumeMounts:
        - mountPath: /home/runner/_work
          name: work
        - mountPath: /var/run/docker.sock
          name: socket
      nodeSelector:
        kubernetes.io/arch: amd64
      restartPolicy: Never
      serviceAccountName: longhorn-infra-amd64-runners-gha-rs-no-permission
      volumes:
      - emptyDir: {}
        name: work
      - hostPath:
          path: /var/run/docker.sock
          type: ""
        name: socket
```

6. Setup ARM64 runners.

```
ARM64_INSTALLATION_NAME="longhorn-infra-arm64-runners"
helm install "${ARM64_INSTALLATION_NAME}" \
    --namespace "${NAMESPACE}" \
    --create-namespace \
    --set githubConfigUrl="${GITHUB_CONFIG_URL}" \
    --set githubConfigSecret="${GITHUB_CONFIG_SECRET}" \
    --set maxRunners=5 \
    --set minRunners=1 \
    --set runnerGroup="longhorn-infra" \
    --set template.spec.nodeSelector."kubernetes\\.io/arch"=arm64 \
    oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

7. Run `kubectl edit AutoscalingRunnerSet -n github-runner longhorn-infra-arm64-runners` to change ARM64 runners with following `.spec.template`.

```yaml
spec:
  # other fields ...
  template:
    spec:
      containers:
      - command:
        - /home/runner/run.sh
        env:
        - name: DOCKER_HOST
          value: unix:///var/run/docker.sock
        - name: RUNNER_WAIT_FOR_DOCKER_IN_SECONDS
          value: "120"
        image: ghcr.io/actions/actions-runner:latest
        name: runner
        securityContext:
          privileged: true
        volumeMounts:
        - mountPath: /home/runner/_work
          name: work
        - mountPath: /var/run/docker.sock
          name: socket
      nodeSelector:
        kubernetes.io/arch: arm64
      restartPolicy: Never
      serviceAccountName: longhorn-infra-arm64-runners-gha-rs-no-permission
      volumes:
      - emptyDir: {}
        name: work
      - hostPath:
          path: /var/run/docker.sock
          type: ""
        name: socket
```