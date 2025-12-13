6️⃣ README.md
# Minikube + Envoy Local Lab

This repo sets up a **local Envoy lab** with Minikube for testing routing, A/B traffic, canary deployments, fault injection, retries, and circuit breaking.

---

## Prerequisites

- macOS / Linux
- [Docker](https://www.docker.com/get-started)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- kubectl
- Optional: `curl` for testing

---

## Steps

### 1️⃣ Start Minikube

```bash
minikube start --driver=docker
kubectl create namespace envoy-lab

2️⃣ Apply backend services
kubectl apply -f k8s/service-v1-html.yaml
kubectl apply -f k8s/service-v2-html.yaml
kubectl apply -f k8s/services.yaml


Check pods:

kubectl get pods -n envoy-lab

3️⃣ Deploy Envoy
kubectl apply -f k8s/envoy-config.yaml
kubectl apply -f k8s/envoy-deployment.yaml
kubectl get pods -n envoy-lab


Check Envoy logs:

kubectl logs deploy/envoy -n envoy-lab

4️⃣ Test Envoy routing
Port-forward to localhost
kubectl port-forward svc/envoy -n envoy-lab 8080:8080


Then run:

for i in {1..10}; do curl -s http://localhost:8080; echo; done


You should see a mix of:

Service V1
Service V2

5️⃣ Features implemented

A/B routing / canary deployment (weighted clusters)

Fault injection (10% requests delayed 100ms)

Retries (2 retries for 5xx errors)

Circuit breaking (max connections and pending requests per cluster)

HTTP routing & listener

Clusters for service-v1 and service-v2

6️⃣ Troubleshooting

If traffic only goes to V1:

Check kubectl get endpoints -n envoy-lab — both services must have healthy endpoints

Check Envoy admin /clusters via port-forward:

kubectl port-forward svc/envoy -n envoy-lab 9901:9901
curl http://localhost:9901/clusters


If pod crashes:

Check indentation in YAML (tabs → spaces)

Make sure envoy.filters.http.router typed_config is correct

7️⃣ Optional tests

Increase replicas for service-v2 to see load balancing

Adjust weighted clusters in envoy-config.yaml for different A/B splits

Test fault injection with retries enabled
