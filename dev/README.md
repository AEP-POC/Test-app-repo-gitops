# To-Do app Helm chart

This chart deploys the `todo-app` container into Kubernetes/Minikube.

From this directory:

```powershell
helm lint .\dev
helm template todo-app .\dev
helm upgrade --install todo-app .\dev --namespace todo --create-namespace
kubectl get all -n todo
kubectl port-forward -n todo svc/todo-app 8080:8080
```

The image must already be loaded into Minikube:

```powershell
minikube image load todo-app:v1
```
