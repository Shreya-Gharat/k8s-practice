# k8s-practice

Hands-on Kubernetes practice. This repo holds the manifests I write while learning Kubernetes, tested on a local [minikube](https://minikube.sigs.k8s.io/) cluster running under WSL on Windows.

## Prerequisites

- Docker
- [minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Getting started

Start a local cluster and check that it is ready:

```bash
minikube start --driver=docker
kubectl get nodes
```

## Using the manifests

Validate a manifest without creating anything, then apply it:

```bash
kubectl apply -f <path-to-manifest>.yaml --dry-run=client
kubectl apply -f <path-to-manifest>.yaml
```

Inspect what was created:

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

To reach a Service from your machine, use a port-forward and test it from a second terminal:

```bash
kubectl port-forward svc/<service-name> 8080:80
curl localhost:8080
```

Some manifests may expect resources such as a namespace or a Secret to exist first. Create those before applying them.

## Troubleshooting

- `kubectl describe <resource> <name>` and its **Events** section usually explain why something is stuck.
- `ImagePullBackOff`: check the image name and tag for typos.
- "unknown field" errors from `kubectl apply`: check indentation and capitalization, since YAML and Kubernetes field names are case-sensitive.
- `connection refused` on `localhost:8080`: the cluster is not running, so run `minikube start`.

## Cleanup

```bash
kubectl delete -f <path-to-manifest>.yaml
minikube stop
```

## Notes

Secrets are created with `kubectl` and are never committed to this repo.
