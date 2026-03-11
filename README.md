# Observability Stack Deployment Guide
### Docker Desktop Kubernetes — Robot Framework Testing Environment

---

## 📋 Overview

This guide covers deploying a lightweight observability stack on Docker Desktop Kubernetes for testing distributed tracing with Robot Framework.

### Architecture

```
Trace Generator → OTEL Collector → Elasticsearch → Jaeger UI
```

### Components

| Component | Type | Purpose |
|---|---|---|
| Elasticsearch | kubectl deployment | Trace storage backend |
| OpenTelemetry Collector | Helm | Receives and exports traces |
| Jaeger | Helm | Trace visualisation and querying |
| Trace Generator | kubectl manifest | Generates sample OTLP traces |

---

## ✅ Prerequisites

- Docker Desktop installed with Kubernetes enabled
- `kubectl` configured to `docker-desktop` context
- Helm installed (`choco install kubernetes-helm -y`)
- Python + Robot Framework installed for testing

### Verify Environment

```powershell
kubectl config current-context        # Should show: docker-desktop
kubectl get nodes                     # Should show node in Ready state
helm version                          # Should show v3.x.x
```

---

## 🗂️ Step 1: Create Namespace

```powershell
kubectl create namespace observability
kubectl get namespace observability
```

---

## 📦 Step 2: Add Helm Repositories

```powershell
helm repo add elastic https://helm.elastic.co
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm repo list
```

---

## 🔍 Step 3: Deploy Elasticsearch

> ⚠️ Use the following `kubectl` commands directly instead of Helm for Elasticsearch.
> The Bitnami Helm chart has SSL/security issues on Docker Desktop that cause connection failures.

```powershell
# Deploy Elasticsearch as a simple deployment
kubectl create deployment elasticsearch \
  --image=docker.elastic.co/elasticsearch/elasticsearch:8.12.0 \
  -n observability

# Set single-node discovery and limit JVM heap for lightweight usage
kubectl set env deployment/elasticsearch \
  discovery.type=single-node \
  ES_JAVA_OPTS="-Xms256m -Xmx256m" \
  -n observability

# Expose Elasticsearch on port 9200
kubectl expose deployment elasticsearch \
  --port=9200 \
  --target-port=9200 \
  --name=elasticsearch \
  -n observability
```

### Verify Elasticsearch

```powershell
# Watch pod come up (takes ~2 minutes)
kubectl get pods -n observability -w

# Once Running, test from inside the pod
kubectl exec -it <elasticsearch-pod-name> -n observability -- \
  curl -s http://localhost:9200

# Port-forward and test from Windows
kubectl port-forward svc/elasticsearch 9200:9200 -n observability
curl.exe http://localhost:9200
```

Expected response:
```json
{
  "cluster_name" : "docker-cluster",
  "tagline" : "You Know, for Search"
}
```

---

## 📡 Step 4: Deploy OpenTelemetry Collector

Create `otel-values.yaml`:

```yaml
mode: deployment
replicaCount: 1

image:
  repository: otel/opentelemetry-collector-contrib
  tag: "0.96.0"
  pullPolicy: IfNotPresent

command:
  name: otelcol-contrib

resources:
  requests:
    cpu: "50m"
    memory: "64Mi"
  limits:
    cpu: "200m"
    memory: "128Mi"

podSecurityContext:
  fsGroup: 1001

securityContext:
  runAsUser: 1001
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL

ports:
  otlp:
    enabled: true
    containerPort: 4317
    servicePort: 4317
    protocol: TCP
  otlp-http:
    enabled: true
    containerPort: 4318
    servicePort: 4318
    protocol: TCP
  metrics:
    enabled: false
  jaeger-compact:
    enabled: false
  jaeger-grpc:
    enabled: false
  jaeger-thrift:
    enabled: false
  zipkin:
    enabled: false

config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
        http:
          endpoint: "0.0.0.0:4318"

  processors:
    batch:
      timeout: 5s
      send_batch_size: 100
    memory_limiter:
      check_interval: 1s
      limit_mib: 100

  exporters:
    elasticsearch:
      endpoints:
        - http://elasticsearch.observability.svc.cluster.local:9200
      traces_index: otel-traces
      tls:
        insecure: true
    debug:
      verbosity: detailed

  service:
    telemetry:
      metrics:
        level: none       # Disables internal :8888 metrics port to avoid conflicts
        address: ""
    pipelines:
      traces:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [elasticsearch, debug]
```

### Install OTEL Collector

```powershell
helm install otel-collector open-telemetry/opentelemetry-collector `
  --namespace observability `
  --values otel-values.yaml

kubectl get pods -n observability -w
```

### Verify OTEL Collector

```powershell
kubectl logs -f deployment/otel-collector-opentelemetry-collector -n observability
```

Expected log output:
```
info  otlpreceiver  Starting GRPC server  {"endpoint": "0.0.0.0:4317"}
info  otlpreceiver  Starting HTTP server  {"endpoint": "0.0.0.0:4318"}
info  service       Everything is ready. Begin running and processing data.
```

---

## 🔭 Step 5: Deploy Jaeger

Create `jaeger-values.yaml`:

```yaml
provisionDataStore:
  cassandra: false
  elasticsearch: false

storage:
  type: elasticsearch
  elasticsearch:
    host: elasticsearch.observability.svc.cluster.local
    port: 9200
    scheme: http
    usePassword: false
    indexPrefix: otel-traces

collector:
  replicaCount: 1
  resources:
    requests:
      cpu: "50m"
      memory: "64Mi"
    limits:
      cpu: "200m"
      memory: "128Mi"

query:
  replicaCount: 1
  resources:
    requests:
      cpu: "50m"
      memory: "64Mi"
    limits:
      cpu: "200m"
      memory: "128Mi"
  service:
    type: NodePort
    nodePort: 30686

agent:
  enabled: false

ingester:
  enabled: false
```

### Install Jaeger

```powershell
helm install jaeger jaegertracing/jaeger `
  --namespace observability `
  --values jaeger-values.yaml

kubectl get pods -n observability -w
```

### Access Jaeger UI

```powershell
# Find the NodePort
kubectl get svc -n observability | Select-String "jaeger"

# Port-forward (recommended for stable access)
kubectl port-forward svc/jaeger-query 16686:16686 -n observability

# Open in browser
start http://localhost:16686
```

---

## 🚀 Step 6: Deploy Trace Generator

Create `trace-generator.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: trace-gen-script
  namespace: observability
data:
  generate.py: |
    import time
    import random
    import sys
    sys.path.insert(0, '/deps')

    from opentelemetry import trace
    from opentelemetry.sdk.trace import TracerProvider
    from opentelemetry.sdk.trace.export import BatchSpanProcessor
    from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

    print("Initializing tracer...", flush=True)

    exporter = OTLPSpanExporter(
        endpoint="http://otel-collector-opentelemetry-collector.observability.svc.cluster.local:4317",
        insecure=True
    )

    provider = TracerProvider()
    provider.add_span_processor(BatchSpanProcessor(exporter))
    trace.set_tracer_provider(provider)
    tracer = trace.get_tracer("trace-generator")

    services = ["payment-service", "order-service", "inventory-service", "user-service"]
    operations = ["GET /api/data", "POST /api/order", "PUT /api/update", "DELETE /api/remove"]

    print("Starting trace generation...", flush=True)
    while True:
        service = random.choice(services)
        operation = random.choice(operations)

        with tracer.start_as_current_span(operation) as span:
            span.set_attribute("service.name", service)
            span.set_attribute("http.method", operation.split()[0])
            span.set_attribute("http.url", operation.split()[1])
            span.set_attribute("environment", "docker-desktop-test")

            with tracer.start_as_current_span("db-query") as child:
                child.set_attribute("db.system", "postgresql")
                child.set_attribute("db.statement", "SELECT * FROM orders")
                time.sleep(random.uniform(0.01, 0.05))

            with tracer.start_as_current_span("cache-lookup") as child:
                child.set_attribute("cache.hit", random.choice([True, False]))
                time.sleep(random.uniform(0.005, 0.02))

        print(f"Trace sent: {service} -> {operation}", flush=True)
        time.sleep(5)
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: trace-generator
  namespace: observability
spec:
  replicas: 1
  selector:
    matchLabels:
      app: trace-generator
  template:
    metadata:
      labels:
        app: trace-generator
    spec:
      securityContext:
        runAsNonRoot: false
      initContainers:
        - name: install-deps
          image: python:3.11-slim
          command: ["pip"]
          args:
            - "install"
            - "--quiet"
            - "--target=/deps"
            - "opentelemetry-sdk"
            - "opentelemetry-exporter-otlp-proto-grpc"
            - "opentelemetry-api"
          volumeMounts:
            - name: deps
              mountPath: /deps
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "300m"
        - name: copy-script
          image: busybox
          command: ["cp", "/scripts/generate.py", "/app/generate.py"]
          volumeMounts:
            - name: script
              mountPath: /scripts
            - name: app
              mountPath: /app
      containers:
        - name: trace-generator
          image: python:3.11-slim
          command: ["python"]
          args: ["/app/generate.py"]
          env:
            - name: PYTHONPATH
              value: "/deps"
          volumeMounts:
            - name: deps
              mountPath: /deps
            - name: app
              mountPath: /app
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
      volumes:
        - name: script
          configMap:
            name: trace-gen-script
        - name: app
          emptyDir: {}
        - name: deps
          emptyDir: {}
```

### Deploy Trace Generator

```powershell
kubectl apply -f trace-generator.yaml

# Watch init containers complete
kubectl get pods -n observability -w

# Verify traces are being sent
kubectl logs -f deployment/trace-generator -n observability
```

Expected output:
```
Initializing tracer...
Starting trace generation...
Trace sent: payment-service -> POST /api/order
Trace sent: inventory-service -> GET /api/data
```

---

## ✅ Step 7: Verify Full Pipeline

```powershell
# 1. All pods running?
kubectl get pods -n observability

# 2. OTEL receiving traces?
kubectl logs deployment/otel-collector-opentelemetry-collector -n observability --tail=20

# 3. Elasticsearch has trace data?
kubectl exec -it <elasticsearch-pod> -n observability -- \
  curl -s http://localhost:9200/otel-traces/_count

# 4. Jaeger services discovered?
curl.exe http://localhost:16686/api/services
```

### Expected Healthy State

```
NAME                                          READY   STATUS    
elasticsearch-xxxx                            1/1     Running   
otel-collector-opentelemetry-collector-xxxx   1/1     Running   
jaeger-query-xxxx                             1/1     Running   
jaeger-collector-xxxx                         1/1     Running   
trace-generator-xxxx                          1/1     Running   
```

---

## 🤖 Step 8: Run Robot Framework Tests

### Prerequisites

```powershell
pip install robotframework
pip install robotframework-requests
pip install robotframework-kubелibrary
```

### Port-Forwards Required Before Running Tests

Open two PowerShell windows and keep these running:

```powershell
# Window 1 — Jaeger
kubectl port-forward svc/jaeger-query 16686:16686 -n observability

# Window 2 — Elasticsearch
kubectl port-forward svc/elasticsearch 9200:9200 -n observability
```

### Run W3C Trace Context Tests

```powershell
# Window 3 — Run tests
robot --outputdir results `
      --variable ES_URL:http://localhost:9200 `
      --variable JAEGER_URL:http://localhost:16686 `
      w3c_trace_context.robot
```

---

## 🧹 Cleanup

```powershell
# Remove all Helm releases
helm uninstall otel-collector -n observability
helm uninstall jaeger -n observability

# Remove kubectl deployments
kubectl delete deployment elasticsearch -n observability
kubectl delete deployment trace-generator -n observability
kubectl delete svc elasticsearch -n observability
kubectl delete configmap trace-gen-script -n observability

# Remove namespace entirely
kubectl delete namespace observability
```

---

## 🗺️ Component Reference

| Component | Internal URL | External Access |
|---|---|---|
| Elasticsearch | `http://elasticsearch.observability.svc.cluster.local:9200` | Port-forward 9200 |
| OTEL Collector gRPC | `http://otel-collector-opentelemetry-collector.observability.svc.cluster.local:4317` | Internal only |
| OTEL Collector HTTP | `http://otel-collector-opentelemetry-collector.observability.svc.cluster.local:4318` | Internal only |
| Jaeger UI | `http://jaeger-query.observability.svc.cluster.local:16686` | Port-forward 16686 |

## 💡 Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| ES connection refused | Pod still starting | Wait 2-3 mins, check `kubectl get pods` |
| OTEL crashloop on `:8888` | Internal metrics port conflict | Set `telemetry.metrics.level: none` in config |
| Jaeger no services | ES index not created yet | Wait for trace-generator to send first traces |
| `curl` fails on Windows | PowerShell alias issue | Use `curl.exe` instead of `curl` |
| NodePort changes after restart | Docker Desktop behaviour | Always use port-forward for stable access |
