Envoy Feature Validation on Minikube

This document contains step-by-step test cases to validate the features implemented in the minikube-envoy setup.

Prerequisites

Envoy deployed (kubectl apply -f k8s/envoy-deployment.yaml)

Services deployed (service-v1 and service-v2)

Port-forward to Envoy pod/service:

kubectl port-forward svc/envoy -n envoy-lab 8080:8080


curl installed on local machine

1️⃣ Weighted Cluster Routing (A/B, Canary)

Objective: Ensure traffic is split according to weights.

Steps:

Set weights in envoy-config.yaml:

- name: service-v1
  weight: 80
- name: service-v2
  weight: 20


Apply config and restart Envoy pod if needed.

Run test loop:

for i in {1..50}; do curl -s http://localhost:8080; echo; done


Count occurrences of Service V1 vs Service V2:

for i in {1..50}; do curl -s http://localhost:8080; done | sort | uniq -c


Expected Result:
~80% requests should hit Service V1, ~20% should hit Service V2.

2️⃣ Fault Injection

Objective: Introduce delays/errors and test resilience.

Configured in envoy-config.yaml:

http_filters:
- name: envoy.filters.http.fault
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.filters.http.fault.v3.HTTPFault
    delay:
      fixed_delay: 0.1s
      percentage:
        numerator: 10


Steps:

Hit Envoy with a loop:

for i in {1..50}; do curl -w " %{time_total}\n" -s http://localhost:8080; done


Check that ~10% of requests have ~100ms added delay.

3️⃣ Retries

Objective: Validate retry mechanism for failed upstream requests.

Configured in envoy-config.yaml:

retry_policy:
  retry_on: "5xx"
  num_retries: 2
  per_try_timeout: 2s


Steps:

Temporarily stop Service V2 pod:

kubectl scale deploy/service-v2 --replicas=0 -n envoy-lab


Send requests that would route to Service V2.

Observe Envoy retries:

curl -v http://localhost:8080/


Expected Result:
Envoy retries failed requests automatically.

4️⃣ Circuit Breaking

Objective: Validate max connections/pending request limits.

Configured in envoy-config.yaml:

circuit_breakers:
  thresholds:
    - max_connections: 100
      max_pending_requests: 50


Steps:

Use a load generator, e.g., hey or ab:

hey -z 10s -c 200 http://localhost:8080/


Monitor Envoy admin dashboard:

kubectl port-forward svc/envoy -n envoy-lab 9901:9901
curl http://localhost:9901/clusters


Expected Result:

Max connections/pending requests enforced.

Requests beyond limit may be rejected or delayed.

5️⃣ HTTP Routing / Listener Validation

Objective: Validate routing rules and listener configuration.

Steps:

Access different paths (if configured in virtual hosts):

curl -v http://localhost:8080/somepath


Check which cluster is selected via:

kubectl port-forward svc/envoy -n envoy-lab 9901:9901
curl http://localhost:9901/routes


Expected Result: Requests routed according to listener and virtual host rules.

6️⃣ TLS / HTTPS (Optional)

Objective: Test TLS termination at Envoy.

Steps (if TLS configured in envoy-config.yaml):

Forward Envoy TLS port (e.g., 8443):

kubectl port-forward svc/envoy -n envoy-lab 8443:8443


Test TLS connection:

curl -vk https://localhost:8443/


Expected Result: Successful HTTPS connection; Envoy serves traffic over TLS.

7️⃣ Fault Tolerance / Retry / Delays Combination

Objective: Observe system behavior under combined conditions.

Steps:

Simulate high traffic with partial pod failure:

kubectl scale deploy/service-v2 --replicas=0 -n envoy-lab
hey -z 10s -c 50 http://localhost:8080/


Monitor Envoy admin:

curl http://localhost:9901/clusters
curl http://localhost:9901/stats


Expected Result:

Traffic routed to healthy cluster (V1).

Retries applied to failing cluster.

Circuit breakers enforce limits.

Fault injection delays visible.

8️⃣ Canary Deployment Verification

Objective: Ensure gradual traffic rollout.

Steps:

Adjust weights in envoy-config.yaml:

service-v1: 90
service-v2: 10


Apply config:

kubectl rollout restart deploy/envoy -n envoy-lab


Test distribution:

for i in {1..50}; do curl -s http://localhost:8080; done | sort | uniq -c


Expected Result:
Traffic roughly matches the new weight split.

9️⃣ Observability / Admin Endpoints

Envoy admin URL: http://localhost:9901/

Check:

/clusters → health of each cluster

/listeners → active listeners

/routes → routing tables

/stats → request counts, retries, and failures
