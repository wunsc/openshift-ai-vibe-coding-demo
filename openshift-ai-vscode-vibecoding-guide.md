# Run a private LLM on OpenShift AI and use it from VS Code (Continue “vibe coding”)

If you like AI-assisted coding but don’t want to paste proprietary code into a public SaaS, the best alternative is simple: run the model where your code already lives (your OpenShift cluster), then point your editor to it.

This tutorial is a beginner-friendly, step-by-step walkthrough to:
- Deploy a validated LLM in **Red Hat OpenShift AI** (example: **Mistral-Small-3.1-24B-Instruct-2503-quantized.w4a16**).
- Expose it safely through a cluster-managed HTTPS gateway using **Gateway API** + **HTTPRoute**.
- Configure **VS Code + Continue** to talk to your endpoint using the **OpenAI-compatible API**.

> Security note: this guide uses a short-lived service account token for simplicity. Use placeholders in docs, never commit tokens, and rotate credentials.

---

## Who this is for
You can follow this guide even if you:
- have never used OpenShift AI before,
- don’t know what “quantized” means,
- don’t know what an “InferenceService” is,
- have never touched Gateway API.

You do need access to an OpenShift cluster where OpenShift AI is already installed (or you have a platform team that can install it).

---

## What you’ll build
By the end, you’ll have:
- a model deployment running on GPU (managed by KServe),
- a stable HTTPS endpoint reachable from your laptop,
- VS Code/Continue using that endpoint for code assistance.

---

## Architecture at a glance

```text
VS Code + Continue
  |
  | HTTPS (OpenAI API: /v1/*)
  | Authorization: Bearer <YOUR_TOKEN>
  | X-Model: <predictor-service-name>
  v
Gateway (cluster-managed TLS)
  v
HTTPRoute (your namespace)
  v
KServe predictor Service :8443
  v
vLLM model server (GPU pod)
```

The only “weird” part is the `X-Model` header. It’s how the gateway route decides which backend to send your request to (useful when you host multiple models behind one gateway).

---

## Glossary
- **LLM**: a large language model (the thing that generates text).
- **Inference**: running the model to produce an answer (as opposed to training).
- **Quantization**: compressing model weights (e.g., INT4). You’ll often see names like `w4a16` (4-bit weights, 16-bit activations). It usually makes models cheaper/faster to serve, sometimes with a small quality trade‑off.
- **vLLM**: a high-throughput model server that exposes an OpenAI-compatible API.
- **KServe / InferenceService**: Kubernetes CRDs that manage model-serving pods/services (scaling, revisions, routing).
- **Gateway API (Gateway/HTTPRoute)**: Kubernetes way to expose services via a shared, managed gateway with routing rules.
- **Continue**: a VS Code extension that can talk to OpenAI-compatible APIs (local or remote).
- **“Vibe coding”**: using AI in your editor as a teammate. You still review, test, and own the code; the model accelerates the boring parts.

---

## Prerequisites (what must exist before you start)

### Cluster prerequisites
- OpenShift AI installed and working (AI Hub/Catalog visible).
- At least 1 GPU node with NVIDIA drivers installed.
- You can create a project and deploy models (or you have someone who can).
- A cluster-managed Gateway exists for OpenShift AI inference.

### Local prerequisites
- `oc` CLI logged in: `oc whoami`
- VS Code installed.
- Internet egress from the cluster to pull model images/artifacts (unless your platform mirrors them).

---

## Step 1 — Create a project (namespace) for the model

Keeping models isolated makes cleanup and RBAC much easier.

```bash
oc new-project my-first-model
```

What success looks like:
- You can see the namespace: `oc get ns my-first-model`

---

## Step 2 — Pick a model in OpenShift AI (Catalog)

In OpenShift AI:
1. Go to **AI hub → Catalog**
2. Search for `mistral` (or any model you want).

![Search models in the Catalog](assets/image-1.png)

3. Open the model card you want to deploy (example: *Mistral-Small-3.1-24B-Instruct-2503-quantized.w4a16*).

![Model overview page](assets/image-2.png)
Optional (recommended): click **Performance insights** to get a feel for latency/throughput on different GPU sizes.

![Performance insights (benchmarks)](assets/image-3.png)

---

## Step 3 — Deploy the model (vLLM + GPU)

Click **Deploy model** and choose your target project.

If you see a warning about **single-model serving** vs **multi-model serving**, that’s normal. It just means this model artifact format can only be deployed in the single-model serving mode.

![Project selection warning (single-model serving)](assets/image-4.png)

Now fill out the deployment form:
- **Project**: `my-first-model`
- **Serving runtime**: vLLM (NVIDIA GPU ServingRuntime for KServe)
- **Hardware profile**: select one matching your GPU capacity
- **Token authentication**: keep enabled (recommended)
- **Additional serving runtime arguments**: start simple and tune later

![Deploy model configuration (runtime, hardware, args)](assets/image-5.png)
![Deploy model configuration (hardware, token)](assets/image-6.png)
![Deploy model configuration (args)](assets/image-7.png)

### vLLM arguments (what they mean)
Start with conservative settings:
- `--tensor-parallel-size=1`: set to the number of GPUs you want a *single pod* to use. If you only have 1 GPU, keep it `1`.
- `--max-model-len=4096`: max context length. Larger context uses more VRAM (KV cache) and may OOM.
- `--max-num-seqs=1`: number of concurrent sequences per batch. Start at `1` for stability.
- `--gpu-memory-utilization=0.80`: leaves headroom to reduce out-of-memory crashes.

If your GPU has plenty of headroom, you can raise throughput later by increasing `--max-num-seqs` and batch tokens.

What success looks like:
- The deployment appears under **AI hub → Deployments**
![Model deployments list](assets/image-8.png)
---

## Step 4 — Verify it’s actually running (pods, services, status)

### 4.1 Check OpenShift AI deployment status
In **AI hub → Deployments**, you should see your model deployment. It may sit in “Starting” for a while (image pulls + model initialization can take minutes).

![Model deployments list](assets/image-9.png)

### 4.2 Check pods

```bash
oc get pods -n my-first-model
```

![Predictor pod status](assets/image-10.png)

### 4.3 Find the predictor service name (you need this later)
Your model will expose a service that typically ends with `-predictor`.

```bash
oc get svc -n my-first-model
```

![Services created for the model](assets/image-11.png)

Click into the `*-predictor` service in the OpenShift console and confirm the port is `8443` (common for KServe predictor services).

![Predictor service details (port 8443)](assets/image-12.png)

---

## Step 5 — Expose the model through the Gateway API (HTTPRoute)

### Important: you usually do NOT “create the Gateway” yourself
Many OpenShift AI installations come with a pre-created `Gateway` in `openshift-ingress` (cluster-managed TLS, fixed hostname, etc).

This repo includes a sample gateway definition at `manifest/gateway.yaml`. Treat it as **reference** unless you’re a cluster admin and you know your environment expects this style of inference gateway.

### 5.1 Confirm the gateway exists (read-only check)

```bash
oc get gateway -n openshift-ingress
```

You’re looking for something like:
- `openshift-ai-inference` (name)
- an HTTPS listener on port `443`
- a hostname like `inference-gateway.<cluster-domain>` (where `<cluster-domain>` is usually your OpenShift ingress/apps domain, e.g. `apps.cluster.example.com`)

If you don’t see it, ask your platform team how inference ingress is set up in your environment.

If you *are* a cluster admin and you want to bootstrap a demo gateway, update `manifest/gateway.yaml` (at minimum: replace `<cluster-domain>` and confirm the TLS secret name), then apply it:

```bash
oc apply -f manifest/gateway.yaml
```

Also note: gateways often restrict which namespaces can attach routes. If your `HTTPRoute` never becomes “Accepted”, your namespace may not be allowed by the gateway’s `allowedRoutes` policy. In that case, either use the namespace your gateway allows, or ask your platform team to add yours.

From here on, we’ll refer to the gateway hostname as `<inference-gateway-host>` (commonly `inference-gateway.<cluster-domain>`).

### 5.2 Create an HTTPRoute in your namespace

The key idea: **route traffic for your model using the `X-Model` header**, and forward it to the predictor service on port `8443`.

Use `manifest/httproute.yaml` as a template and update these fields:
- `metadata.namespace`: your model namespace (example: `my-first-model`)
- `spec.hostnames[0]`: the gateway hostname
- `spec.parentRefs[0].name`: the gateway name (example: `openshift-ai-inference`)
- `spec.rules[0].matches[0].headers[0].value`: your predictor service name (same as `X-Model`)
- `spec.rules[0].backendRefs[0].name`: your predictor service name

For reference, the important bits look like this:

```yaml
kind: HTTPRoute
metadata:
  namespace: my-first-model
spec:
  hostnames:
    - <inference-gateway-host>
  parentRefs:
    - name: <gateway-name>
      namespace: openshift-ingress
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
          headers:
            - name: X-Model
              type: Exact
              value: <predictor-service-name>
      backendRefs:
        - name: <predictor-service-name>
          port: 8443
```

Apply it:

```bash
oc apply -f manifest/httproute.yaml
oc get httproute -n my-first-model
```

What success looks like:
- The route exists and is accepted (check `oc describe httproute ...` if you’re unsure).

---

## Step 6 — Get a token and call the model with curl

If you enabled token authentication during deployment, your requests must include:
- `Authorization: Bearer <YOUR_TOKEN>`
- `X-Model: <predictor-service-name>` (must match the HTTPRoute header match)

### 6.1 Create a short-lived token

```bash
oc create token default -n my-first-model
```

If your deployment used a specific service account name (shown in the deploy form), use that instead of `default`.

Alternative (UI-only, demo-friendly): copy the service account token from the OpenShift console:
1. Go to **Workloads → Secrets** in the `my-first-model` project.
2. Find the secret with type `kubernetes.io/service-account-token` for your model service account.
3. Open it, click **Reveal values**, and copy the `token` field.

![Secrets list (service-account-token)](assets/image-13.png)
![Secret detail with token field](assets/image-14.png)

### 6.2 Discover the served model ID (recommended)

vLLM exposes the OpenAI-compatible `GET /v1/models` endpoint. Use it to confirm the model ID that the server expects in requests:

```bash
curl --location 'https://<inference-gateway-host>/v1/models' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer <YOUR_TOKEN>' \
  --header 'X-Model: <predictor-service-name>'
```

Copy the `id` value from the response (you’ll use it in Continue and in the next curl call).

![GET /v1/models (Postman)](assets/image-15.png)

### 6.3 Call the OpenAI-compatible API (text completions)

```bash
curl --location 'https://<inference-gateway-host>/v1/completions' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer <YOUR_TOKEN>' \
  --header 'X-Model: <predictor-service-name>' \
  --data '{
    "model": "<model-id-from-/v1/models>",
    "prompt": "Write a short greeting message:",
    "temperature": 0.7,
    "max_tokens": 100
  }'
```

![POST /v1/completions (Postman)](assets/image-16.png)

### 6.4 (Optional) Chat Completions — what Continue typically uses
Many OpenAI-compatible clients (including Continue) use `POST /v1/chat/completions`. vLLM supports it, and it’s the recommended format going forward.

```bash
curl --location 'https://<inference-gateway-host>/v1/chat/completions' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer <YOUR_TOKEN>' \
  --header 'X-Model: <predictor-service-name>' \
  --data '{
    "model": "<model-id-from-/v1/models>",
    "messages": [
      { "role": "user", "content": "Write a short greeting message:" }
    ],
    "temperature": 0.7,
    "max_tokens": 100
  }'
```

If you get `401/403`, your token is wrong/expired or from the wrong namespace.
If you get `503`, your route/service/pod likely isn’t ready yet.

---

## Step 7 — Connect VS Code + Continue

### 7.1 Install Continue
In VS Code, open Extensions and install **Continue**.

![Continue extension in VS Code Marketplace](assets/image-17.png)

### 7.2 Open the Continue config
Open Continue settings and click **Configs**.

![Continue settings → Configs](assets/image-18.png)

Then open your **Local Config**.

![Continue configs list](assets/image-19.png)

### 7.3 Add your OpenShift AI model endpoint
This is the minimum config you need (use placeholders):

```yaml
name: Local Config
version: 1.0.0
schema: v1

models:
  - name: ocp-llm
    provider: openai
    model: <model-id-from-/v1/models>
    apiBase: https://<inference-gateway-host>/v1
    apiKey: "<YOUR_TOKEN>"
    useLegacyCompletionsEndpoint: false
    requestOptions:
      headers:
        X-Model: <predictor-service-name>
        Accept: application/json
```

Why the `X-Model` header matters:
- Your `HTTPRoute` matches on that header value.
- If it’s missing or wrong, the gateway won’t route your request to the predictor service.

Note on `useLegacyCompletionsEndpoint`:
- `false` uses `POST /v1/chat/completions` (recommended).
- If your server only supports `POST /v1/completions`, set it to `true`.

### 7.4 Try a real “vibe coding” workflow
Open a code file, highlight a function, and ask Continue to review or refactor it. Start with prompts like:
- “Explain this code like I’m new to the project.”
- “Find performance problems and propose fixes.”
- “Write tests for this function.”

![Continue using a self-hosted model for code review](assets/image-20.png)

---

## Troubleshooting (first-time gotchas)

### “My model deployment is stuck in Starting”
- Model download + container initialization can take time.
- Check pods: `oc get pods -n my-first-model`
- If pods are failing, inspect: `oc describe pod <pod> -n my-first-model` and `oc logs <pod> -n my-first-model`

### “I get 503 from the gateway”
Most common causes:
- Pod not ready (wait, check logs).
- HTTPRoute hostname doesn’t match the gateway hostname.
- `X-Model` header doesn’t match the value in `httproute.yaml`.
- Backend service name/port wrong (should be `*-predictor` and typically port `8443`).

### “I get 401/403”
- Token expired or copied from a different namespace.
- Use `oc create token <serviceaccount> -n my-first-model` again.

### “It OOMs (crashes) on startup”
- Reduce `--max-model-len`.
- Reduce concurrency: `--max-num-seqs=1`.
- Lower `--gpu-memory-utilization` (e.g., `0.70`).
- Pick a smaller model or a more aggressive quantized variant.

---

## Cleanup (don’t burn GPUs when you’re done)

```bash
oc delete project my-first-model
```

---

## Where to go next (making this production-grade)
- Use a dedicated service account and short-lived tokens (or integrate with OAuth/OIDC).
- Put the HTTPRoute under GitOps (Argo CD) so the endpoint is auditable and repeatable.
- Add rate limiting / auth at the gateway layer (platform-dependent).
- Run multiple models behind the same gateway by creating multiple HTTPRoutes and using different `X-Model` values.
