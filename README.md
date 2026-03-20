# streamlit-k8s-deploy

A Streamlit application containerised with Docker and deployed to a local Kubernetes cluster using Minikube. The app creates and transforms a pandas DataFrame and exposes it as an interactive web UI accessible from your browser.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Local development                                              │
│                                                                 │
│   app.py  ──►  Dockerfile  ──►  docker build  ──►  Docker Hub  │
│                                                   (registry)   │
└──────────────────────────────────────┬──────────────────────────┘
                                       │ image pull
                    ┌──────────────────▼──────────────────────┐
                    │          Minikube cluster                │
                    │                                         │
                    │   deployment.yaml                       │
                    │      ├── Pod 1 (streamlit :8501)        │
                    │      └── Pod 2 (streamlit :8501)        │
                    │                                         │
                    │   service.yaml (LoadBalancer :8501)     │
                    │            │                            │
                    └────────────┼────────────────────────────┘
                                 │
                          Browser (localhost)
```


<img width="1558" height="1050" alt="image" src="https://github.com/user-attachments/assets/0f889965-815b-4a6c-83b7-efb1a289b54d" />

---

## Project structure

```
streamlit-k8s-deploy/
├── app.py              # Streamlit application
├── Dockerfile          # Container image definition
├── deployment.yaml     # Kubernetes Deployment (2 replicas)
└── service.yaml        # Kubernetes Service (LoadBalancer)
```

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- A [Docker Hub](https://hub.docker.com/) account

---

## Step-by-step walkthrough

### 1 · Build the Docker image

```bash
docker build -t streamlit-image-new .
```

Reads the `Dockerfile` and builds a local image called `streamlit-image-new`. Docker installs all Python dependencies (Streamlit, pandas) inside the image so the app is fully self-contained.

---

### 2 · Tag and push the image to Docker Hub

```bash
docker tag streamlit-image-new <your-dockerhub-username>/my-images:latest
docker push <your-dockerhub-username>/my-images:latest
```

Tags the local image with your Docker Hub username and uploads it to the registry. Kubernetes will pull the image from here when scheduling pods — without this step the cluster cannot find the image.

---

### 3 · Start Minikube

```bash
minikube start
```

Spins up a single-node Kubernetes cluster inside a Docker container on your machine. Also configures `kubectl` to point at this cluster automatically.

---

### 4 · Deploy the application

```bash
kubectl apply -f deployment.yaml
```

Tells Kubernetes to create a `Deployment` resource. The deployment controller reads the spec and schedules **2 replica pods**, each running the `mtousif2303/my-images:latest` container on port `8501`. If a pod crashes, Kubernetes automatically restarts it.

---

### 5 · Expose the application

```bash
kubectl apply -f service.yaml
```

Creates a `Service` of type `LoadBalancer` that routes external traffic to any pod matching the `app: myapp` label on port `8501`. On a cloud provider this would provision a real load balancer; on Minikube, the tunnel command (step 7) handles the routing.

---

### 6 · Verify everything is running

```bash
# Check the deployment rolled out successfully
kubectl get deployments

# Inspect pod status (both should show Running)
kubectl get pods

# Confirm the service was created
kubectl get services
```

Expected output for pods:

```
NAME                                        READY   STATUS    RESTARTS   AGE
deployment-streamlit-app-5bf4494998-jnx5w   1/1     Running   0          2m
deployment-streamlit-app-5bf4494998-xcjdm   1/1     Running   0          2m
```

---

### 7 · Open the app in your browser

```bash
minikube service service-streamlit-app
```

Because Minikube runs inside Docker on macOS, the `LoadBalancer` external IP stays `<pending>`. This command starts a tunnel and opens the app at a `localhost` URL (e.g. `http://127.0.0.1:63485`). **Keep the terminal open** while using the app — closing it stops the tunnel.

---

## Useful commands reference

| Task | Command |
|---|---|
| Apply a manifest | `kubectl apply -f <file>.yaml` |
| List deployments | `kubectl get deployments` |
| List pods | `kubectl get pods` |
| List services | `kubectl get services` |
| View pod logs | `kubectl logs <pod-name>` |
| Describe a pod | `kubectl describe pod <pod-name>` |
| Delete a deployment | `kubectl delete deployment <name>` |
| Delete a service | `kubectl delete service <name>` |
| Stop Minikube | `minikube stop` |
| Delete the cluster | `minikube delete` |

---

## Errors encountered and fixes

### deployment.yaml: `matchLabels` type error
**Error:** `json: cannot unmarshal number into Go struct field LabelSelector.spec.selector.matchLabels of type string`  
**Cause:** Label value was an unquoted number (e.g. `app: 1`). Kubernetes expects string values in label selectors.  
**Fix:** Use a string label value — `app: myapp`.

### deployment.yaml: Invalid `metadata.name`
**Error:** `Invalid value: "deployment_streamlit_app": a lowercase RFC 1123 subdomain must consist of lower case alphanumeric characters, '-' or '.'`  
**Cause:** Underscores are not allowed in Kubernetes resource names.  
**Fix:** Renamed to `deployment-streamlit-app` (hyphens only).

### service.yaml: Port type mismatch
**Error:** `json: cannot unmarshal string into Go struct field ServicePort.spec.ports.port of type int32`  
**Cause:** Port value was quoted as a string (`"8501"`) instead of a plain integer.  
**Fix:** Use `port: 8501` without quotes.

### EXTERNAL-IP stays `<pending>`
**Reason:** Minikube on Docker for Mac does not support native `LoadBalancer` IPs.  
**Fix:** Use `minikube service service-streamlit-app` to create a local tunnel instead.

---

## Notes

- The Streamlit app runs on port `8501` by default — this is reflected in both the `Deployment` (`containerPort: 8501`) and the `Service` (`port: 8501`, `targetPort: 8501`).
- The deployment runs **2 replicas** for basic availability. Kubernetes will reschedule a pod on failure.
- Memory is capped at `128Mi` and CPU at `500m` per pod via the resource limits in `deployment.yaml`.
- Because Minikube uses the Docker driver on macOS/ARM, the terminal running the `minikube service` tunnel must stay open for the app to remain accessible.
