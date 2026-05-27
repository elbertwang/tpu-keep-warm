# GKE TPU Keep-Warm (Pause-Pod Preemption System)

A lightweight, declarative Kubernetes system to **prevent GKE TPU nodes (especially v5p in DWS Flex-start mode) from scaling down** when training workloads finish. 

By utilizing **Kubernetes native scheduler preemption (PriorityClasses)**, this system guarantees a **0s cold-start time** for subsequent training jobs, eliminating the long wait times and capacity acquisition risks of DWS Flex-start, while keeping system footprint and overhead to a absolute minimum.

---

## 🔁 How It Works & Lifecycle Integration

Traditional GKE Dynamic Workload Scheduler (DWS) Flex-start nodes are ephemeral and scale down immediately when idle. Re-acquiring TPU capacity for the next job can take 10-30 minutes or fail completely due to high region demand.

This project implements a **declarative pause-pod "keep-warm" loop** using native Kubernetes resource scheduling:

```
                  ┌──────────────────────────────────────────────┐
                  │  1. Node scale-up (DWS Flex-start approved)  │
                  └──────────────────────┬───────────────────────┘
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │ 2. Keep-Warm DaemonSet Pod starts on node,   │
                  │    claims TPU resources, blocks Autoscaler   │
                  └──────────────────────┬───────────────────────┘
                                         ▼
 ┌───────────────────────────────────────────────────────────────────────────────┐
 │ 3. Training Job starts (priority 0 or higher)                                 │
 │    - Kubernetes Scheduler PREEMPTS (evicts) the Keep-Warm Pod (priority -1000) │
 │    - Training Job schedules instantly (0s startup time!)                      │
 └──────────────────────────────────────┬────────────────────────────────────────┘
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │ 4. Training Job completes & terminates,      │
                  │    freeing TPU resources                     │
                  └──────────────────────┬───────────────────────┘
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │ 5. Pending Keep-Warm Pod is re-scheduled,    │
                  │    claims TPU, prevents scale-down           │
                  └──────────────────────────────────────────────┘
```

1. **Active TPU Protection**: Once a TPU node is provisioned, a keep-warm pod is scheduled and requests the exact number of TPU chips (e.g., `4` or `8`). GKE's Cluster Autoscaler recognizes the node is fully utilized and will **not** scale it down.
2. **Instant Preemption**: When a real training job is submitted (with default priority `0` or higher), the scheduler immediately **preempts (evicts)** the low-priority keep-warm pod (`priority: -1000`) to schedule the training workload. **Your training job starts instantly.**
3. **Automated Return**: Once the training job finishes and its pods are deleted, the scheduler automatically **reschedules** the pending keep-warm pod back onto the node, keeping it warm again.
4. **Zero Scripting Overhead**: No Python/Go controllers, watch scripts, or external APIs are required. Everything is managed natively by the Kubernetes Scheduler.

---

## 🛠️ Helm Installation

This project is packaged as a standard Helm Chart.

### 1. Dry-Run / Template Validation
Verify that the templates render correctly for your environment:
```bash
helm template tpu-keep-warm charts/tpu-keep-warm
```

### 2. Standard Installation (4 TPU chips per node - e.g., ct5p-hightpu-4t / TPU v5p)
```bash
helm upgrade --install tpu-keep-warm charts/tpu-keep-warm --namespace default
```

### 3. Customize TPU Count for Other Node Pools (e.g., 8 TPU chips)
If your TPU nodes have 8 chips (such as v5e equivalent), you can override the chip count during installation:
```bash
helm upgrade --install tpu-keep-warm charts/tpu-keep-warm --set tpuCount=8
```

---

## 📌 Manual Node Release & Cleanup

DWS Flex-start has a hard limit of 7 days (`maxRunDurationSeconds`), after which GCE will forcibly delete the nodes. However, if you want to manually release a node early to save costs, simply remove or set the `tpu-keep-warm` label to `false` on that node:

```bash
kubectl label node <node-name> tpu-keep-warm=false --overwrite
```

This immediately deletes the keep-warm pod on that node. With the node empty, GKE's Cluster Autoscaler will safely scale it down and reclaim it within ~10 minutes.

---

## ⚙️ Configuration Reference (`values.yaml`)

The following parameters are fully customizable:

| Parameter | Description | Default |
| :--- | :--- | :--- |
| `tpuCount` | Number of TPU chips per node to reserve/request | `4` |
| `priorityClass.name` | Name of the negative PriorityClass to create | `tpu-keep-warm-priority` |
| `priorityClass.value` | Low-priority value for preemption | `-1000` |
| `image.repository` | Docker image for the placeholder container | `registry.k8s.io/pause` |
| `image.tag` | Docker image tag for the placeholder container | `3.9` |
| `nodeSelector` | Labels to select TPU nodes | `cloud.google.com/gke-tpu-accelerator: tpu-v5p-slice`, `tpu-keep-warm: "true"` |
| `podAnnotations` | Pod annotations (sets `safe-to-evict=false` to block CA) | `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` |
