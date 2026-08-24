# Local Confluent Platform on Kubernetes (Docker Desktop)

This guide provides step-by-step instructions for deploying a local, resource-optimized Confluent Platform (version 8.3.1) cluster using the **Confluent for Kubernetes (CFK) Operator** on Docker Desktop (macOS).

---

## Architecture Overview

The local deployment is configured to run efficiently on a local machine with Docker Desktop. It uses the following design patterns:
1. **KRaft Mode:** Runs Kafka without ZooKeeper to reduce resource usage.
2. **Single Broker:** All components (KRaft controller, Kafka, Schema Registry, Connect, and Control Center) are configured with `replicas: 1` instead of the production default of `3`.
3. **Control Center Sidecars**: Control Center runs with Prometheus and Alertmanager sidecar containers embedded in the `controlcenter-0` pod to collect and alert on platform health metrics.
4. **OTLP Telemetry Metric Ingestion**: Kafka brokers are instrumented with the `TelemetryReporter` plugin configured to push platform and client-side metrics directly to Control Center's Prometheus sidecar OTel HTTP receiver (`http://localhost:9090/api/v1/otlp`).
5. **Internal Topic Overrides:** System and internal storage topics (e.g. `_confluent-telemetry-metrics`) are configured with a replication factor of `1` to match our single-broker topology.
6. **Matching Image Versions:** Uses matching `3.3.0` versions for both the operator and the `confluent-init-container` components to ensure absolute compatibility and latest feature support.
7. **Minimal Footprint:** Volume claims are limited to 1-2Gi and CPU/memory requests are capped to keep the entire platform under **8 GB of RAM**.
8. **On-Demand Plugins:** Kafka Connect automatically downloads the `kafka-connect-datagen` plugin from Confluent Hub during container startup.

---

## Prerequisites

Before starting, ensure your local machine meets the following:
* **Docker Desktop:** Installed and running with the **Kubernetes cluster enabled** (*Settings -> Kubernetes -> Enable Kubernetes*).
* **System Resources:** Allocate at least **8-10 GB of RAM** and **4 CPUs** to Docker Desktop (*Settings -> Resources -> Advanced*).
* **Command Line Tools:** `kubectl` should be configured to target the `docker-desktop` context:
  ```bash
  kubectl config use-context docker-desktop
  ```

---

## Step-by-Step Setup

### Step 1: Install Local Helm
If you do not have `helm` installed globally, download and extract it locally inside this project directory:
```bash
# Download and unpack Helm locally in a 'bin' directory
mkdir -p bin
curl -L https://get.helm.sh/helm-v3.14.2-darwin-arm64.tar.gz | tar -zxvf - --strip-components=1 -C bin
```
You can now run Helm commands using `./bin/helm`.

### Step 2: Install the Confluent Operator
1. Add the official Confluent Helm repository:
   ```bash
   ./bin/helm repo add confluentinc https://packages.confluent.io/helm
   ./bin/helm repo update
   ```

2. Create the `confluent` namespace:
   ```bash
   kubectl create namespace confluent
   ```

3. Install/upgrade the Confluent Operator:
   ```bash
   ./bin/helm upgrade --install confluent-operator confluentinc/confluent-for-kubernetes --namespace confluent
   ```

4. Verify that the operator pod is running:
   ```bash
   kubectl get pods -n confluent -l app.kubernetes.io/name=confluent-operator
   ```

### Step 3: Deploy the Confluent Platform
Apply the resource-optimized configuration file `confluent-platform-local.yaml`:
```bash
kubectl apply -f confluent-platform-local.yaml -n confluent
```

---

## Verification

### 1. Monitor Pod Startup
All platform components will initialize. Monitor their progress:
```bash
kubectl get pods -n confluent -w
```
Eventually, all pods should show their respective containers as `READY` and `Running` status:
```text
NAME                                  READY   STATUS    RESTARTS   AGE
confluent-operator-68f489984c-6c5sz   1/1     Running   2          16h
connect-0                             1/1     Running   1          16h
controlcenter-0                       3/3     Running   1          6h2m
kafka-0                               1/1     Running   0          10m
kraftcontroller-0                     1/1     Running   1          16h
schemaregistry-0                      1/1     Running   3          16h
```
*(Note: `controlcenter-0` shows `3/3 READY` because it is running the Control Center application, Prometheus sidecar, and Alertmanager sidecar).*

### 2. Verify Datagen Connector
The `datagen-pageviews` connector automatically initializes once the Kafka Connect pod is ready. Check its status:
```bash
kubectl get connector -n confluent
```
*Expected Output:*
```text
NAME                STATUS    CONNECTORSTATUS   TASKS-READY   AGE
datagen-pageviews   CREATED   UNASSIGNED        1/1           15m
```

---

## Accessing Confluent Control Center

To access the graphical management interface:

1. **Start Port Forwarding:**
   ```bash
   kubectl port-forward controlcenter-0 9021:9021 -n confluent
   ```
2. **Open your Browser:**
   Navigate to **[http://localhost:9021](http://localhost:9021)**.
3. **Usage:**
   You can inspect the `pageviews` topic, manage schemas, view cluster topology, and monitor real-time client-side and broker performance metrics ingested via OTLP.

---

## Cleaning Up

To delete the deployment and free up resources:

1. **Delete all resources declared in the YAML:**
   ```bash
   kubectl delete -f confluent-platform-local.yaml -n confluent
   ```

2. **Uninstall the Confluent Operator:**
   ```bash
   ./bin/helm uninstall confluent-operator --namespace confluent
   ```

3. **Delete the namespace:**
   ```bash
   kubectl delete namespace confluent
   ```
