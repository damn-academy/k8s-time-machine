# Kubernetes Time Machine

The Kubernetes Time Machine runs every minor version of Kubernetes from v0.2 (September 2014) to v1.38 (December 2026) in a browser tab. Each of the 59 versions has a sandbox with that version's own etcd, API server, controller manager and scheduler, compiled to WebAssembly, and the command-line tool of its time: `kubecfg` in 2014, `kubectl` from v0.5 on. Three nodes are emulated in JavaScript: they talk to the control plane the way the kubelet of that version did, without running containers, so pods become Running and job pods Succeeded. Ten tasks, such as running three replicas or rolling out a new image, show how the same job was done in different years. A functionality map places 166 features on the timeline, a comparison page puts any versions side by side, and a landscape page connects cloud native projects to the features they rely on. The interface is in English and Russian.

The Time Machine is part of [damn.academy](https://damn.academy/en/time-machine), where it runs in public. This repository lets you run your own copy: on a laptop, on a server without internet access, or in a Kubernetes cluster.

![The timeline of Kubernetes versions](docs/hub.png)

![The v1.36 sandbox after kubectl created a pod](docs/sandbox-v1.36.png)

## Run it with Docker

```sh
docker run --rm -p 8080:8080 ghcr.io/damn-academy/k8s-time-machine:0.2.0
```

Then open <http://localhost:8080/>, pick a version and press its start button. The image runs nginx as a non-root user on port 8080. Everything the pages need is inside the image, so the browser makes no requests to other sites, and a copy keeps working on a network without internet access.

Open the pages at `localhost` or over HTTPS. A browser treats a plain `http://` address of another host as insecure and turns off the cryptography API that the sandbox uses to check each build, so the sandbox stops with an error. To reach the Time Machine from other machines, put it behind a reverse proxy or an Ingress with TLS, or forward the port to `localhost` with `ssh -L 8080:localhost:8080 <server>`.

## Run it with Docker Compose

[compose.yaml](compose.yaml) runs the same image with a read-only file system and a health check:

```sh
docker compose up -d
```

`TM_PORT` changes the port on the host (8080 by default), and `TM_VERSION` changes the image tag.

## Run it in Kubernetes

[kubernetes/k8s-time-machine.yaml](kubernetes/k8s-time-machine.yaml) creates the namespace `k8s-time-machine` with a Deployment and a Service:

```sh
kubectl apply -f kubernetes/k8s-time-machine.yaml
kubectl -n k8s-time-machine rollout status deployment/k8s-time-machine
kubectl -n k8s-time-machine port-forward svc/k8s-time-machine 8080:80
```

The Helm chart in [chart/k8s-time-machine](chart/k8s-time-machine) adds an optional Ingress. With an ingress controller and cert-manager in the cluster:

```sh
helm install time-machine chart/k8s-time-machine -n k8s-time-machine --create-namespace \
  --set ingress.enabled=true \
  --set ingress.host=time-machine.example.com \
  --set ingress.className=nginx \
  --set-string ingress.annotations."cert-manager\.io/cluster-issuer"=letsencrypt-prod
```

Without an Ingress, `helm install time-machine chart/k8s-time-machine` and the port-forward printed by the chart give the same result as the manifest. [values.yaml](chart/k8s-time-machine/values.yaml) lists the other settings: image digest, replicas, resources, node selector and tolerations.

## Resources

The server only sends static files. The image is 830 MB, of which 815 MB are the compressed builds of the 59 versions and 3 MB the pages. nginx used 8 MiB of memory in our runs; the chart requests 32 MiB and limits the container to 128 MiB.

The control plane runs in the visitor's browser, so the visitor's computer needs the memory. We measured it on 16 December 2026 in headless Chromium on Linux: each version was started in a fresh tab, the first command of its era listed the nodes, and a pod was created and became Running. The page alone took about 200 MB.

| Version | Download | Start of the control plane | Tab with the cluster running |
|---|---|---|---|
| v0.2 | 3.8 MB | 0.6 s | 285 MB |
| v0.13 | 4.9 MB | 0.8 s | 312 MB |
| v1.0 | 6.0 MB | 1.3 s | 341 MB |
| v1.5 | 12.3 MB | 2.1 s | 519 MB |
| v1.12 | 16.4 MB | 20.0 s | 930 MB |
| v1.22 | 19.8 MB | 10.7 s | 979 MB |
| v1.36 | 23.7 MB | 9.2 s | 967 MB |

Versions from 2014 and 2015 run on any computer or phone. From v1.6 on, Kubernetes keeps its data in etcd v3 and a tab needs about 1 GB, which a laptop with 8 GB of memory handles. A tab runs one control plane at a time: opening another version reloads the tab and frees the memory of the previous one. The browser keeps the builds it has downloaded in its cache and does not download them again.

## Image tags

Images are built for linux/amd64 and linux/arm64 and published to `ghcr.io/damn-academy/k8s-time-machine`:

| Tag | What it is |
|---|---|
| `0.2.0`, `0.2`, `latest` | The latest release, built from the tag `k8s-time-machine-v0.2.0` of the source repository; it adds Kubernetes v1.38 |
| `0.1.0`, `0.1` | The first release, with the versions up to v1.37 |
| `main` | The latest commit of the source repository that changed the Time Machine |
| `sha-<commit>` | A specific commit of the source repository |

## Build the image yourself

The source lives in [damn-academy/devops-trainer](https://github.com/damn-academy/devops-trainer), the repository of damn.academy, and the image is built from there:

```sh
git clone https://github.com/damn-academy/devops-trainer.git
cd devops-trainer
docker build -f tools/time-machine/standalone/Dockerfile -t k8s-time-machine .
docker run --rm -p 8080:8080 k8s-time-machine
```

The build compiles the pages and downloads the version builds published on damn.academy, about 815 MB. [fetch-builds.sh](https://github.com/damn-academy/devops-trainer/blob/main/tools/time-machine/standalone/fetch-builds.sh) decompresses every build and compares its SHA-256 with the name it is published under, so a damaged download fails the build. Two build arguments change what goes into the image: `TM_VERSIONS="v0.2 v1.36"` keeps only the listed versions, and `TM_SITE` names another site that serves the builds in the same layout. For both architectures at once:

```sh
docker buildx build --platform linux/amd64,linux/arm64 \
  -f tools/time-machine/standalone/Dockerfile -t registry.example.com/k8s-time-machine:0.2.0 --push .
```

The version builds themselves come from the Kubernetes sources of each release. [tools/time-machine/build.sh](https://github.com/damn-academy/devops-trainer/blob/main/tools/time-machine/build.sh) builds one version, and [publish.mjs](https://github.com/damn-academy/devops-trainer/blob/main/tools/time-machine/publish.mjs) compresses the builds into the layout the pages read.

## Where the source lives

This repository holds only what you need to run the Time Machine: the Compose file, the Kubernetes manifest, the Helm chart and these instructions. The code stays in one place, the damn.academy repository, because the pages and the sandboxes are the same modules that damn.academy serves. A copy of the code here would fall behind with every change there.

| Part | Path in damn-academy/devops-trainer |
|---|---|
| Pages: timeline, versions, tasks, maps | [web/src/blocks/time-machine](https://github.com/damn-academy/devops-trainer/tree/main/web/src/blocks/time-machine) |
| Sandbox: runtime, emulated nodes, terminal | [web/src/engine/time-machine](https://github.com/damn-academy/devops-trainer/tree/main/web/src/engine/time-machine) |
| Entry and top bar of this image | [web/src/time-machine](https://github.com/damn-academy/devops-trainer/tree/main/web/src/time-machine), [web/vite.time-machine.config.ts](https://github.com/damn-academy/devops-trainer/blob/main/web/vite.time-machine.config.ts) |
| Builds of each Kubernetes version | [tools/time-machine](https://github.com/damn-academy/devops-trainer/tree/main/tools/time-machine) |
| Dockerfile, nginx configuration | [tools/time-machine/standalone](https://github.com/damn-academy/devops-trainer/tree/main/tools/time-machine/standalone) |
| Image workflow | [.github/workflows/k8s-time-machine-image.yml](https://github.com/damn-academy/devops-trainer/blob/main/.github/workflows/k8s-time-machine-image.yml) |
| Design | [design/k8s-time-machine](https://github.com/damn-academy/devops-trainer/tree/main/design/k8s-time-machine) |

Report problems with the pages or the sandboxes in the [damn.academy repository](https://github.com/damn-academy/devops-trainer/issues), and problems with these deployment files here.

## License

Apache License 2.0, see [LICENSE](LICENSE). Kubernetes is licensed under the Apache License 2.0 by the Kubernetes Authors.
