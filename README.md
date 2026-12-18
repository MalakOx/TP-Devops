# tp-devops — API Catalogue (FastAPI)

![CI](https://github.com/<votre-compte>/tp-devops/actions/workflows/ci.yml/badge.svg)

## Local (PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
pytest tests/ -v
uvicorn app.main:app --reload
```

## TP 2 — Docker
```powershell
docker build -t tp-api:1.0 .
docker compose up --build -d
docker compose ps
```

## TP 3 — Kubernetes (Minikube)
```powershell
minikube start --driver=docker
minikube image load tp-api:1.0
kubectl apply -f k8s/deployment.yaml
kubectl get pods
minikube service tp-api-service --url
```
