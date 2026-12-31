# SmartPark
 
A containerised parking-availability platform that turns carpark images into ranked recommendations. YOLO inference is served through an async FastAPI service on Kubernetes (GKE), with shared state in Redis, externally mounted models, health probes, autoscaling and repeatable load tests.
 
`Python 3.12` `FastAPI` `Ultralytics YOLO` `Redis` `Docker` `Kubernetes (GKE)` `Locust` `pytest`
 
## Overview
 
SmartPark captures images from a simulated camera service, detects available spaces with YOLO and returns the carparks with the most room. Operators get a dashboard and API endpoints covering carpark status, active users and the loaded model.
 
Detection is only part of the system. Most of the engineering is in serving it reliably: keeping CPU-heavy inference under control inside an async API, giving every replica the same view of the data, and changing models without rebuilding the application.
 
```text
              ┌──────────────────┐
              │  Client / Locust │
              └────────┬─────────┘
                       │
              ┌────────▼─────────┐        ┌──────────────────┐
              │  SmartPark API   │◄──────►│      Redis       │
              │ (FastAPI + YOLO) │        │ (cache + state)  │
              └────────┬─────────┘        └──────────────────┘
                       │
              ┌────────▼─────────┐
              │ Camera Simulator │
              │    (FastAPI)     │
              └──────────────────┘
```
 
## What this demonstrates
 
- **Model serving:** YOLO inference behind an async API, with a configurable limit on concurrent predictions
- **Horizontal scaling:** operational state held in Redis, so replicas can be added or removed freely
- **Service separation:** camera delivery, inference and shared state run as independent services
- **Model delivery:** versioned `.pt` or `.onnx` weights kept outside Git and the Docker image
- **Kubernetes operations:** deployments, services, health probes, persistent storage, rollouts and autoscaling
- **Observability:** structured request logs, an operator dashboard and live model status
- **Testing:** automated tests with fake dependencies, plus Locust load tests from one to eight replicas
 
## Engineering decisions
 
### Inference
 
- Camera requests run asynchronously because they mostly wait on the network. YOLO predictions are CPU-bound, so each API process runs one at a time by default.
- Under load, requests queue instead of competing for the same CPU. Throughput grows by adding replicas.
- Each replica loads its own model. This uses more memory, but avoids running and calling a separate model server.
 
### State and caching
 
- Redis holds cached searches, recent activity and carpark status, so any replica can answer any request.
- Search results are cached for 30 seconds, trading a little freshness for far less repeated inference.
- Annotated images are always newly captured, so they show the current view of the carpark.
 
### Model releases
 
- Weights are mounted at runtime: from a local folder in development and from Cloud Storage on GKE.
- A new model can be deployed without rebuilding the API image.
- The model version is part of the cache key, which keeps results from different versions separate.
 
### Reliability and deployment
 
- Liveness checks the API process, while readiness checks its required dependencies. A pod can stop receiving traffic without being treated as crashed.
- Public access and autoscaling have separate manifests, so neither is enabled by the base deployment.
- Docker Compose runs the same three services locally, with the model directory mounted read-only.
 
## Load testing

I load tested SmartPark on a three-node GKE cluster with 1, 2, 4 and 8 API replicas, raising the number of concurrent users in Locust each time. These results are from an earlier version.

Capacity is the most users the API could serve with an average response of 30 seconds or less and no more than 1% failed requests.

| API replicas | Concurrent users | Average response | Failed requests | Limited by |
| ---: | ---: | ---: | ---: | --- |
| 1 | ~17 | 30.0 s | 0% | Response time |
| 2 | ~40 | 30.0 s | 0.3% | Response time |
| 4 | ~46 | 28.0 s | 1% | Failed requests |
| 8 | ~62 | 29.4 s | 1% | Failed requests |

![Average response time against concurrent users for one, two, four and eight API replicas](docs/load-test.png)

- **Scaling out worked:** at 20 users, the average response fell from 42 seconds with one replica to 11 with eight.
- **CPU was the bottleneck:** YOLO ran without a GPU, one prediction at a time per replica, so requests queued. Eight replicas filled the CPU on the nodes, so going from four to eight added only about 35% more capacity.
- **Redis and the camera service were not the limit:** they used 13 and 33 millicores, against 599 to 999 for the API containers.
- **Next steps:** use a GPU or a smaller model to speed up each prediction, and add nodes under load so new replicas get their own CPU.

Every request uses a new user ID, so cached responses don't hide the cost of inference.

## Current scope
 
SmartPark uses a fixed image dataset in place of live cameras. User IDs are supplied by the caller for activity tracking and are not a form of authentication. The API and inference scale as one unit, which suits a single model. Larger or multiple models would be a reason to separate them.
 
## API
 
| Route | Purpose |
| --- | --- |
| `GET /api/find-carparks?uuid=user-001&n=2` | Sample carparks and return those with the most free spaces |
| `GET /api/annotate-carpark?uuid=user-001&carpark_id=CBD_001` | Capture an image and return it annotated, as Base64 |
| `GET /api/operator/carparks` | Latest known status of each carpark |
| `GET /api/operator/active-users` | Recently active user IDs |
| `GET /api/operator/model` | Loaded model format, version and status |
| `GET /health/live` | Liveness check |
| `GET /health/ready` | Readiness check |
| `GET /dashboard` | Operator dashboard |
 
Carpark IDs run from `CBD_001` to `CBD_010` by default.
 
## Run locally
 
You need Docker Desktop and a compatible YOLO `.pt` or `.onnx` model. Put the model at `model/model.pt` ([setup notes](model/README.md)), then run:
 
```powershell
docker compose up --build
```
 
Check that it is ready and try a search:
 
```powershell
Invoke-RestMethod "http://localhost:8000/health/ready"
Invoke-RestMethod "http://localhost:8000/api/find-carparks?uuid=manual-001&n=2"
```
 
- API docs: `http://localhost:8000/docs`
- Dashboard: `http://localhost:8000/dashboard`
- Camera API docs: `http://localhost:8001/docs`
 
`docker compose down` stops everything and keeps the Redis data. Add `--volumes` to delete the data too.
 
<details>
<summary>Run with Python instead</summary>
 
Set up the environment:
 
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```
 
Start Redis:
 
```powershell
docker run --detach `
  --name smartpark-redis `
  --publish 6379:6379 `
  redis:7-alpine redis-server --appendonly yes
```
 
Start the camera simulator:
 
```powershell
python -m uvicorn camera_simulator.main:app --port 8001 --reload
```
 
Start the API in a second terminal with the virtual environment activated:
 
```powershell
python -m uvicorn app.main:app --port 8000 --reload
```
 
</details>
 
## Deploy to GKE
 
You need `gcloud`, `kubectl`, a GKE cluster and a Cloud Storage bucket for the model.
 
```powershell
docker build -t smartpark-api:latest .
docker build -f camera.Dockerfile -t smartpark-camera:latest .
```
 
1. Tag and push both images to your registry.
2. Update the image references in the Kubernetes manifests.
3. Set up the model bucket using [model/README.md](model/README.md).
4. Set the bucket name and model path in `kubernetes/smartpark-deployment.yaml`.
 
```powershell
kubectl apply -k kubernetes
 
kubectl rollout status deployment/redis --timeout=180s
kubectl rollout status deployment/camera-simulator --timeout=180s
kubectl rollout status deployment/smartpark-api --timeout=300s
 
kubectl get deployments,pods,services,pvc
```
 
To expose the API publicly:
 
```powershell
kubectl apply -f kubernetes/smartpark-loadbalancer.yaml
kubectl get service smartpark-public --watch
```
 
To turn on autoscaling:
 
```powershell
kubectl apply -f kubernetes/smartpark-hpa.yaml
kubectl get hpa smartpark-api --watch
```
 
To turn it off and return to one replica:
 
```powershell
kubectl delete hpa smartpark-api --ignore-not-found
kubectl scale deployment/smartpark-api --replicas=1
```
 
## Run the tests

The automated tests use fake camera, Redis and inference components, so they need no running services.
 
```powershell
python -m pytest
```
 
For load tests, set the scenario to `find`, `annotate` or `mixed` (about four searches to one annotation), and replace `SMARTPARK_HOST` with the API address:
 
```powershell
$env:SMARTPARK_SCENARIO = "mixed"
 
python -m locust `
  -f locust/locustfile.py `
  --host http://SMARTPARK_HOST
```
 
Then open `http://localhost:8089` to start the run.
 
## Configuration
 
| Variable | Default | Description |
| --- | --- | --- |
| `MODEL_PATH` | `model/model.pt` | Path to the `.pt` or `.onnx` model |
| `MODEL_VERSION` | `model-v1` | Version used in metadata and cache keys |
| `CAMERA_BASE_URL` | `http://127.0.0.1:8001` | Camera simulator address |
| `REDIS_URL` | `redis://127.0.0.1:6379/0` | Redis connection |
| `CARPARK_COUNT` | `10` | Number of simulated carparks |
| `INFERENCE_CONCURRENCY` | `1` | Predictions allowed at once per API process |
| `SEARCH_CACHE_TTL_SECONDS` | `30` | Search cache lifetime |
| `RECENT_USER_WINDOW_SECONDS` | `30` | How long a user counts as active |
 
## Repo layout
 
```text
app/                  SmartPark API
camera_simulator/     Camera service
images/               Camera simulator dataset
kubernetes/           Deployments, services and autoscaling
locust/locustfile.py  Load-testing scenarios
docs/                 Load test graph
model/README.md       Model setup
tests/                API and service tests
Dockerfile            API image
camera.Dockerfile     Camera simulator image
compose.yaml          Local environment
requirements*.txt     Runtime and development dependencies
```
 
