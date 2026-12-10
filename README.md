# Test App GitOps

This repository contains the Helm chart and environment-specific values for
deploying the Test App To-Do console application to Kubernetes.

The application is a short-lived console process, not a web service. The chart
therefore creates a Kubernetes `Job` only; it does not create a `Deployment`,
`Service`, or `Ingress`.

## Repository layout

```text
dev/
  values.yaml
  helm/todo-app/
    Chart.yaml
    .helmignore
    values.yaml
    templates/
      deployment.yaml
test/values.yaml
stage/values.yaml
prod/values.yaml
```

## Validate and render

Run these commands from the repository root:

```shell
helm lint ./dev/helm/todo-app
helm template todo-app ./dev/helm/todo-app \
  --namespace todo-app \
  -f prod/values.yaml \
  --set image.repository=registry.example.com/team/test-app \
  --set image.digest=sha256:<published-image-digest>
```

Replace the example image repository and digest with the values produced by
your trusted image build and promotion pipeline. Production releases should
use an immutable image digest; do not promote a mutable `latest` tag.

## Deploy

```shell
helm upgrade --install todo-app ./dev/helm/todo-app \
  --namespace todo-app \
  --create-namespace \
  -f prod/values.yaml \
  --set image.repository=registry.example.com/team/test-app \
  --set image.digest=sha256:<published-image-digest>
```

For private registries, create the pull secret in the target namespace and add
its name to `image.pullSecrets` in the environment values file. The chart does
not create or store credentials.

Use the corresponding values file for `dev`, `test`, or `stage`. Set the
release namespace through the deployment command or GitOps controller; do not
hard-code namespaces into the chart.

## Job lifecycle

Each Helm release creates one Job. The process reads from standard input; in a
non-interactive Job it prints its menu and exits when input reaches EOF. It
does not provide an interactive or persistent to-do service. To run it again,
delete the completed Job before reconciling, or use a new Helm release name
for each run. Completed Jobs are garbage-collected according to
`job.ttlSecondsAfterFinished`.

The default pod settings disable service-account token mounting, run as
non-root, use a read-only root filesystem, drop Linux capabilities, and set
CPU/memory requests and limits. `/tmp` is the only writable container path.
