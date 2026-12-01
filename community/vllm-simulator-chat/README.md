# Simple Chatbot with RAG on a vLLM simulator

Blueprint `simple-chatbot-with-rag-vllm-sim` for SUSE AI Factory: a RAG chatbot
whose model server is a **vLLM simulator**, so it runs on clusters without GPUs.

> [!WARNING]
> Community blueprint, **not supported by SUSE**. Maintainer:
> [@e-minguez](https://github.com/e-minguez). The simulator answers with random
> sentences: it does not run a model and gives no real answers.

## What it is

The same stack as SUSE's *Simple Chatbot with RAG (vLLM and Milvus)* 1.0.1,
with one change: the serving engine is
[llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) instead of
vLLM.

| Component | Chart (Application Collection) | Role |
|---|---|---|
| `vllm` | `vllm` 0.1.10 | Only the vLLM router; the real engine is disabled. The simulator is added through the chart's `extraObjects`. |
| `open-webui` | `open-webui` 8.19.1 | Chat UI, exposed through an Ingress. |
| `milvus` | `milvus` 5.0.22 | Vector database for RAG. |
| `open-webui-mcpo` | `open-webui-mcpo` 1.0.2 | MCP-to-OpenAPI proxy for Open WebUI tools. |

The simulator (`ghcr.io/llm-d/llm-d-inference-sim:v1.2.0`):

- speaks vLLM's OpenAI-compatible API (`/v1/models`, `/v1/chat/completions`, `/v1/completions`) and streams tokens;
- adds vLLM-like latency: 200 ms to the first token, then 30 ms per token;
- reports "loading" for 20 seconds after start, like a model server loading weights;
- exposes a subset of the vLLM Prometheus metrics (`vllm:generation_tokens_total`, `vllm:num_requests_running`, and more);
- serves the model name `microsoft/Phi-3-mini-4k-instruct`, but downloads no model;
- requests 100m CPU and 128Mi memory, and no GPU.

Use it to try the whole AI Factory flow (deployment, UI, RAG, router, ingress,
monitoring) without GPUs: in a lab, in CI or in a demo. It cannot test model
quality, real performance or GPU drivers.

## How it works

```mermaid
flowchart LR
    user(["Browser"]) -- "HTTPS (Ingress)" --> webui["open-webui"]
    webui -- "OpenAI API" --> router["vllm-router-service<br/>(vllm chart, router only)"]
    router -- "pods with label<br/>app.kubernetes.io/name=vllm-sim" --> sim["vllm-sim<br/>(llm-d-inference-sim)"]
    webui --> milvus["milvus"]
    webui --> mcpo["open-webui-mcpo"]
```

The router finds the simulator with Kubernetes service discovery in the release
namespace: the chart sets `--k8s-namespace`, and the blueprint adds
`--k8s-label-selector app.kubernetes.io/name=vllm-sim` through
`routerSpec.extraArgs`. The blueprint therefore works in any namespace.

Why not static discovery with `http://vllm-sim:8000`: the router only accepts
fully qualified URLs (a dotted domain name), rejects the short name and stops.
A fully qualified name would contain the namespace and tie the blueprint to it.

## Requirements

- SUSE AI Factory with this repository added as a blueprint catalog (see the
  [top-level README](../../README.md#how-suse-ai-factory-consumes-this-repo)).
- Application Collection credentials in AI Factory: all charts and every image
  except the simulator come from there.
- Outbound access from the cluster nodes to `ghcr.io` for the simulator image.
- A default StorageClass for the Open WebUI and Milvus volumes.
- cert-manager.
- An ingress controller to reach Open WebUI from outside the cluster.

No GPU and no NVIDIA software are needed.

## Deploy

1. In AI Factory, open the blueprint catalog, find **Simple Chatbot with RAG
   (vLLM simulator, no GPU)** in the *testing* category and start a deployment.
2. Choose the target cluster and a namespace. Any namespace works; see
   [Metrics](#metrics) if you want the vLLM metrics in SUSE Observability.
3. Set the Open WebUI hostname in the `open-webui` values (the default is
   `suse-open-webui`):

   ```yaml
   ingress:
     host: chatbot.example.com
     # class: traefik     # only if the cluster has no default ingress class
   ```

4. Deploy. The stack is ready in a few minutes. Milvus can restart once or
   twice at first while its etcd and MinIO start; that is normal.
5. Open `https://<host>`, create the first account (it becomes the
   administrator), select the model `microsoft/Phi-3-mini-4k-instruct` and start
   a chat.

Without your own DNS you can use a wildcard DNS service: with an ingress
address of `10.0.0.43`, the host `openwebui.10.0.0.43.sslip.io` resolves to it.
The browser will warn about the certificate unless you configure a trusted one.

### Check that it works

```bash
kubectl -n <namespace> get pods
kubectl -n <namespace> port-forward svc/vllm-router-service 8000:80 &
curl -s localhost:8000/v1/models
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"microsoft/Phi-3-mini-4k-instruct","messages":[{"role":"user","content":"Hello"}],"max_tokens":20}'
```

The router log should show `Scraping metrics from 1 serving engine(s)`.

## Requesting a GPU

By default the simulator requests no GPU, so it runs on any node. Add a GPU
request when you want it to behave like a real model server in scheduling,
for example to test GPU quotas, node placement or GPU dashboards with a
[fake GPU operator](https://github.com/run-ai/fake-gpu-operator).

The simulator is defined in the `vllm` component's `extraObjects`. Helm
replaces lists as a whole, so override the complete list in the `vllm`
component values when you deploy:

```yaml
extraObjects:
  - apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: vllm-sim
      labels:
        app.kubernetes.io/name: vllm-sim
        app.kubernetes.io/component: serving-engine
    spec:
      replicas: 1
      selector:
        matchLabels:
          app.kubernetes.io/name: vllm-sim
      template:
        metadata:
          labels:
            app.kubernetes.io/name: vllm-sim
            app.kubernetes.io/component: serving-engine
          annotations:
            # fake-gpu-operator only: simulated utilization of the allocated GPU
            run.ai/simulated-gpu-utilization: "40-70"
        spec:
          runtimeClassName: nvidia          # must exist on the cluster
          containers:
            - name: vllm-sim
              image: ghcr.io/llm-d/llm-d-inference-sim:v1.2.0
              args:
                - --model=microsoft/Phi-3-mini-4k-instruct
                - --port=8000
                - --mode=random
                - --time-to-first-token=200ms
                - --inter-token-latency=30ms
                - --startup-duration=20s
              ports:
                - name: http
                  containerPort: 8000
              readinessProbe:
                httpGet: { path: /health/ready, port: http }
                periodSeconds: 5
              livenessProbe:
                httpGet: { path: /health, port: http }
                initialDelaySeconds: 10
                periodSeconds: 10
              resources:
                requests: { cpu: 100m, memory: 128Mi, nvidia.com/gpu: "1" }
                limits:   { memory: 512Mi, nvidia.com/gpu: "1" }
  - apiVersion: v1
    kind: Service
    metadata:
      name: vllm-sim
      labels:
        app.kubernetes.io/name: vllm-sim
    spec:
      selector:
        app.kubernetes.io/name: vllm-sim
      ports:
        - name: http
          port: 8000
          targetPort: http
```

Notes:

- With a GPU request the pod stays `Pending` on clusters without
  `nvidia.com/gpu` resources: install the NVIDIA GPU Operator (real GPUs) or a
  fake GPU operator first.
- The simulator never uses the GPU. On real GPU nodes it only occupies one.
- `runtimeClassName: nvidia` needs a RuntimeClass named `nvidia` whose handler
  exists in containerd. RKE2 creates `nvidia` with handler `nvidia`, which
  exists only after the NVIDIA container toolkit is installed. With a fake GPU
  operator and no toolkit, either drop `runtimeClassName` or point the `nvidia`
  RuntimeClass at `runc`; otherwise the pod hangs in `ContainerCreating`
  ("unable to get OCI runtime").

## Changing the simulator

Change the `args` of the `vllm-sim` container (override the full
`extraObjects` list as shown above). Useful flags:

| Flag | Effect |
|---|---|
| `--model=<name>` | Model name the API reports. The router reads it from the simulator, so nothing else needs changing. |
| `--mode=echo` | Answers with the user's message instead of random sentences: easier to follow in demos and tests. |
| `--time-to-first-token=`, `--inter-token-latency=` | Latency per request and per token. |
| `--startup-duration=` | How long `/health/ready` reports "not ready" after start. |

The full list is in the simulator's
[configuration guide](https://github.com/llm-d/llm-d-inference-sim/blob/main/docs/configuration.md).

## Metrics

The simulator and the router expose vLLM-style Prometheus metrics on their
`/metrics` endpoints, so vLLM dashboards and alerts can be tested.

With SUSE Observability set up for SUSE AI, the OpenTelemetry collector
scrapes Services whose name contains `vllm`, but only in the SUSE AI
namespace (usually `suse-private-ai`). Deploy into that namespace to see the
metrics. In SUSE Observability they are named `vllm_*` (for example
`vllm_generation_tokens_total`), because the collector replaces the `:` of
the vLLM names with `_`.

With a fake GPU operator and the GPU request above, the GPU dashboards also
show the simulated utilization of the allocated GPU.

## Security

The `milvus` component keeps the MinIO credentials of SUSE's blueprint:
`minioadmin` / `minioadmin` with the `consoleAdmin` policy. MinIO is reachable
only inside the cluster (ClusterIP Service, no Ingress), but any pod in the
cluster can use these well-known credentials to read or change the documents
stored for RAG. Override `minio.users` in the `milvus` component values when
you deploy, or deploy only on clusters you trust.

Open WebUI allows sign-up (`ENABLE_SIGNUP=true`), and the first account becomes
the administrator. Create that account right after the deployment, or disable
sign-up in the `open-webui` values.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Router logs `Skipping invalid URL` and stops | Static discovery with a short backend URL. Keep the blueprint's Kubernetes discovery (`serviceDiscovery: k8s` with the label selector in `extraArgs`). |
| Router starts but `/v1/models` is empty | The router finds no simulator pod. Check that `vllm-sim` is ready and carries the label `app.kubernetes.io/name=vllm-sim`, and that it runs in the same namespace. |
| `vllm-sim` stays `Pending` | You added a GPU request and the cluster has no free `nvidia.com/gpu`. Remove the request or add (fake) GPU capacity. |
| `vllm-sim` hangs in `ContainerCreating` with "unable to get OCI runtime" | `runtimeClassName: nvidia` points at a containerd handler that does not exist. See [Requesting a GPU](#requesting-a-gpu). |
| `vllm-sim` cannot pull its image | The nodes cannot reach `ghcr.io`. Mirror the image and change `image` in `extraObjects`. |
| Open WebUI answers with random sentences | Expected: the simulator does not run a model. |
| No `vllm_*` metrics in SUSE Observability | The workload is not in the SUSE AI namespace (usually `suse-private-ai`). |

## Uninstall

Delete the workload in AI Factory. The PersistentVolumeClaims of Open WebUI
and Milvus may remain, depending on the charts' retention settings; delete
them in the namespace if you no longer need the data.
