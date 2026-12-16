# Kubernetes AI Inference Lab

A hands-on lab where I ran a scalable, self-healing web app and a private AI model (Ollama + TinyLlama) on a local Kubernetes cluster. I tested load balancing, self-healing, rolling updates and rollback, and called the model from another pod using the cluster's internal DNS.

**Why I built it:** I wanted to understand the basics behind enterprise Kubernetes and private AI platforms (like Nutanix NKP and Nutanix Enterprise AI) by building a small version myself.

---

## Architecture
```
                    Namespace: ai-lab
 ┌────────────────────────────────────────────────────────┐
 │                                                        │
 │  Browser ──► Service "web" (LoadBalancer :8080)        │
 │                  │                                     │
 │       ┌──────────┼──────────┐                          │
 │     web pod    web pod    web pod   (Deployment, 3x)   │
 │                                                        │
 │  ai-client pod ──► Service "ollama" (ClusterIP :11434) │
 │                        │                               │
 │                   ollama pod + TinyLlama model         │
 └────────────────────────────────────────────────────────┘
```
---

## Step 1: Enable Kubernetes
I turned on Kubernetes in Docker Desktop. It created a single-node cluster named `docker-desktop` (kind, v1.34.3).

<img width="935" height="705" alt="Screenshot 2026-12-16 at 15 06 22" src="https://github.com/user-attachments/assets/e180b671-4cf9-4a40-8ef9-99bb2f4e28a2" />

## Step 2: Create a namespace and deploy the web app
I checked that the node was `Ready`, created an `ai-lab` namespace to keep the lab's resources together, and applied `web.yaml`. Both pods came up as `Running`.

```bash
kubectl get nodes
kubectl create namespace ai-lab
kubectl apply -f web.yaml
kubectl get pods -n ai-lab
```
<img width="723" height="186" alt="Screenshot 2026-12-16 at 15 13 59" src="https://github.com/user-attachments/assets/3c646e3e-45eb-4d46-ad81-c8dd81365d79" />

`web.yaml` defines:
- a **Deployment** with 2 replicas of `traefik/whoami:v1.10.1`
- a **readiness probe**, so traffic only goes to pods that are ready
- **CPU and memory requests and limits**, so one pod can't use up the node
- a **LoadBalancer Service** that exposes the app on port 8080

<img width="893" height="723" alt="Screenshot 2026-12-16 at 15 06 50" src="https://github.com/user-attachments/assets/078b0281-3e52-4927-a80e-893999e1a8f3" />

Opening `http://localhost:8080` showed the hostname of the pod that answered (`web-79b98b95d8-f4fcl`).

<img width="1102" height="542" alt="Screenshot 2026-12-16 at 15 12 14" src="https://github.com/user-attachments/assets/fad55fbe-eeae-4562-8c77-027d03310cbf" />

## Step 3: Scale up and test load balancing
I scaled from 2 to 3 replicas and sent 6 requests in a loop. The answers came from all three pods (`5ksgl`, `nzjvx`, `f4fcl`), which shows the Service spreading traffic across them.

```bash
kubectl scale deployment web -n ai-lab --replicas=3
for i in 1 2 3 4 5 6; do curl -s localhost:8080 | grep Hostname; done
```
<img width="901" height="275" alt="Screenshot 2026-12-16 at 15 15 18" src="https://github.com/user-attachments/assets/531493fc-1eb3-4ab4-81ae-402ba7292a5b" />

Refreshing the browser sent me to the new pod, `web-79b98b95d8-5ksgl`.

<img width="1091" height="460" alt="Screenshot 2026-12-16 at 15 15 48" src="https://github.com/user-attachments/assets/598baf5e-5335-4627-98da-5ef8eda21ac8" />

## Step 4: Self-healing
I deleted pod `web-79b98b95d8-nzjvx` on purpose. Kubernetes created a replacement (`web-79b98b95d8-lb5hv`) right away to keep the count at 3, with no manual work.

```bash
kubectl delete pod web-79b98b95d8-nzjvx -n ai-lab
kubectl get pods -n ai-lab
```
<img width="799" height="118" alt="Screenshot 2026-12-16 at 15 29 34" src="https://github.com/user-attachments/assets/d314bf28-f2c1-4b3e-8fad-9b59148d9b14" />

## Step 5: Rolling update and rollback
I updated the image from `v1.10.1` to `v1.10.2`. Kubernetes replaced the pods one at a time, so the app stayed available the whole time.

```bash
kubectl set image deployment/web whoami=traefik/whoami:v1.10.2 -n ai-lab
kubectl rollout status deployment/web -n ai-lab
```
<img width="963" height="90" alt="Screenshot 2026-12-16 at 15 38 48" src="https://github.com/user-attachments/assets/6d31d29e-1e4b-4051-b770-54c0fab53a66" />

Then I acted as if the new version were broken and rolled back to the last working version with one command:

```bash
kubectl rollout undo deployment/web -n ai-lab
kubectl rollout status deployment/web -n ai-lab
```
<img width="741" height="55" alt="Screenshot 2026-12-16 at 15 39 37" src="https://github.com/user-attachments/assets/d2118649-b98e-4cfa-9016-ef050074866c" />

## Step 6: Deploy a private AI model
`ollama.yaml` runs Ollama as a Deployment with:
- larger resource requests and limits (1–3 CPU, 2–4 Gi memory), because AI models need more than a web app
- a volume mounted at `/root/.ollama` to store the model files
- a **ClusterIP Service**, so the model can only be reached from inside the cluster and isn't exposed to the internet

<img width="858" height="659" alt="Screenshot 2026-12-16 at 15 40 15" src="https://github.com/user-attachments/assets/75d322ae-d4df-4e25-b05e-52c341c72922" />

```bash
kubectl apply -f ollama.yaml
```
<img width="599" height="35" alt="Screenshot 2026-12-16 at 15 55 04" src="https://github.com/user-attachments/assets/6e91f98e-a0d4-4f8e-adbf-8a240fe5c9f1" />

The pod went from `ContainerCreating` to `Running`. Pulling the large image took a few minutes. Then I downloaded the TinyLlama model (637 MB) inside the pod:

```bash
kubectl get pods -n ai-lab -w
kubectl exec -n ai-lab deploy/ollama -- ollama pull tinyllama
```
<img width="868" height="253" alt="Screenshot 2026-12-16 at 15 55 39" src="https://github.com/user-attachments/assets/bc153d73-e24e-4802-9af0-dda1062d70c5" />

## Step 7: Call the AI model from inside the cluster
I started a temporary `curl` pod that called the model by its **service name** (`http://ollama:11434`), the same way real microservices find each other through Kubernetes DNS. The pod deletes itself when it finishes (`--rm`).

```bash
kubectl run ai-client --rm -it --restart=Never -n ai-lab --image=curlimages/curl -- \
  curl -s http://ollama:11434/api/generate \
  -d '{"model":"tinyllama","prompt":"Explain Kubernetes in one sentence.","stream":false}'
```
<img width="1170" height="186" alt="Screenshot 2026-12-16 at 15 56 48" src="https://github.com/user-attachments/assets/57a47315-dbe7-414c-8bba-044041187c2d" />

The request went from pod to Service to model and back. The response also included timing data (`load_duration`, `eval_count` and others).

## Step 8: Final state
Everything running together in the namespace:
- 1 Ollama pod and 3 web pods, all `Running`
- `service/ollama`: internal only (ClusterIP)
- `service/web`: external (LoadBalancer, 8080)
- ReplicaSet `web-8597cd948f` at **0** pods. That was the v1.10.2 version, and it's empty because of the rollback.

```bash
kubectl get all -n ai-lab
```
<img width="678" height="287" alt="Screenshot 2026-12-16 at 16 06 07" src="https://github.com/user-attachments/assets/762d8c6d-4a37-48d3-a264-9c224514c49b" />

## Cleanup
```bash
kubectl delete namespace ai-lab
```

---

## What I Learned
- **Deployments keep the desired state.** If a pod dies, Kubernetes replaces it automatically.
- **Services give a stable address** and load balance across pods, even as pods come and go.
- **Rolling updates and rollback** let you ship changes with no downtime and undo a bad release in seconds. Old ReplicaSets are kept for that reason.
- **Requests and limits matter**, especially for AI workloads, which use far more memory than a regular app.
- **ClusterIP and LoadBalancer:** keep the model internal and only expose what users need.
- **Small models hallucinate.** TinyLlama confidently said Kubernetes is "a Persian word meaning satisfaction." The infrastructure worked, but the answer was wrong. Production AI needs larger, vetted models, enough GPU and CPU resources, and guardrails, which is the problem enterprise platforms like Nutanix Enterprise AI are built to solve.

## Next Steps
- Add a PersistentVolumeClaim so the model survives pod restarts (it's `emptyDir` today)
- Add a HorizontalPodAutoscaler to the web app
- Try a larger model and compare response time and quality
- Package both apps as a Helm chart
