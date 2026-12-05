# Verify the Minikube greeting

The upstream Node service reads `NAME` from its environment and listens on port 4000. These four manifests connect a hostless ingress to the service and provide the name through a ConfigMap. A successful request to the Minikube node IP returns exactly `Hello Tiancheng!`.

## Run the automated check

Keep the starter application's files at the repository root. Place `configmap.yaml`, `deployment.yaml`, `service.yaml` and `ingress.yaml` alongside them. Put `verify-minikube.yml` in `.github/workflows/`. Open **Actions → Verify Minikube greeting** after pushing, or select **Run workflow** on the default branch.

The check starts a disposable Docker-backed Minikube cluster on a Linux runner. It builds the starter application, runs the starter's tests as part of the image build and loads the image directly into Minikube. The build uses a temporary copy of the starter Dockerfile with its legacy Node 6 base updated to Node 22 Alpine. The original source and tests are used as supplied.

The final step requests `http://$(minikube ip)/` and compares the response to the expected bytes, including the absence of a trailing newline. Inspect **Check the HTTP response through the node IP** for the result. The runner and the cluster are discarded at the end of the job.

## Reproduce locally on Linux

Run from the fork root on a Linux host with Docker, Minikube, kubectl and curl. These commands use a separate Minikube profile. The final curl uses the node IP directly.

```sh
set -eu
profile=learnkube-greeting
workdir=$(mktemp -d)
minikube start -p "$profile" --driver=docker --kubernetes-version=v1.34.0 --cpus=2 --memory=3072
minikube -p "$profile" addons enable ingress
kubectl --context="$profile" -n ingress-nginx rollout status deployment/ingress-nginx-controller --timeout=180s
kubectl --context="$profile" -n ingress-nginx wait --for=condition=complete job/ingress-nginx-admission-patch --timeout=120s
sed 's/^FROM node:6-alpine$/FROM node:22-alpine/' Dockerfile > "$workdir/Dockerfile"
docker build -f "$workdir/Dockerfile" -t learnkube-greeting:local .
minikube -p "$profile" image load learnkube-greeting:local
kubectl --context="$profile" apply -f configmap.yaml -f deployment.yaml -f service.yaml -f ingress.yaml
kubectl --context="$profile" rollout status deployment/greeting --timeout=120s
printf '%s' 'Hello Tiancheng!' > "$workdir/expected"
url="http://$(minikube -p "$profile" ip)/"
for attempt in $(seq 1 30); do
  if curl --noproxy '*' -fsS --max-time 3 "$url" -o "$workdir/body" && cmp -s "$workdir/expected" "$workdir/body"; then
    break
  fi
  sleep 2
done
cmp "$workdir/expected" "$workdir/body"
cat "$workdir/body"
printf '\n'
```

Clean up the exercise profile with `minikube delete -p learnkube-greeting`. Linux is used here because Docker Desktop on macOS and Windows uses a different routing arrangement for the Minikube node IP.
