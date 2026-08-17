# Local GitOps & Continuous Delivery Sandbox

This repository contains a self-contained GitOps demonstration that executes entirely inside a isolated **GitHub Actions Runner** using **KinD (Kubernetes in Docker)** and **Argo CD**.

## 🗺️ Architectural Topology

Instead of using traditional, push-based pipelines where your CI tool requires administrative credentials to manipulate your cloud environment, this setup implements **Alternative A: In-Runner GitOps Validation**. 

```
[ GitHub Actions Host ]
└── 🐳 Docker Daemon
└── 📦 KinD Cluster Container (Control Plane & Nodes)
├── ☸️ Namespace: argocd (Argo CD Engine Pods)
└── ☸️ Namespace: default (Target Application Nginx Pods)
```

---

## 🛠️ Step-by-Step Setup Sequence

To run this experiment locally and push it to your own GitHub infrastructure, execute the following command sequence in your terminal:

### 1. Initialize Local Workspace
```bash
# Initialize local repository
git init -b main

# Save your deployment assets, configurations, and pipeline workflows 
# (Ensure deployment.yaml, argo-app.yaml, and argocd-install.yaml are in root)
git add .

# Lock in the baseline state
git commit -m "feat: baseline gitops components"
```

### 2. Connect Remote Repository
Go to [GitHub](https://github.com), create a brand new **empty** repository (do not add a README or License), copy its URL, and link it:
```bash
# Link local tracking metadata to GitHub
git remote add origin https://github.com

# Push upstream to kick off the pipeline
git push -u origin main
```

---

## 🔬 Component Breakdown: Who is the "Client"?

To understand the pipeline logs, you must understand the distinction between the **Client Components** and the **Server Components**:

* **The Client (`kubectl` CLI):** This is the command-line utility running directly on the host operating system of the Ubuntu GitHub runner. It formats commands, encodes files to JSON, and makes outbound API requests.
* **The Server (Kubernetes Control Plane API):** This is the master processing brain running inside the Docker-isolated KinD cluster container. It accepts requests, updates the cluster database (etcd), and manages the physical lifecycle of workloads.

---

## 📜 Pipeline Execution Deep-Dive

Here is exactly what happens line-by-line during the execution of your `.github/workflows/gitops-kind.yml` pipeline:

### Step 1: Setup KinD Cluster
* **Action:** Uses `helm/kind-action` to execute a local nested virtual cluster boot up sequence.
* **Under the Hood:** Spins up a Docker container on the runner host acting as a simulated Kubernetes master node. It drops a local `kubeconfig` security file onto the runner host disk so the **Client (`kubectl`)** can communicate securely with the internal **Server**.

### Step 2: Install Argo CD Controllers
* **Action:** Executes `kubectl create namespace argocd` and applies `argocd-install.yaml`.
* **Under the Hood:** 
  * Because standard client-side `kubectl apply` records complete system state copies inside resource text strings (`kubectl.kubernetes.io/last-applied-configuration`), massive manifests like Argo CD can trigger a `Too long: must have at most 262144 bytes` error.
  * To bypass this, we use the `--server-side=true` flag. This tells the **Client** to strip the heavy tracking metadata overhead and instructs the **Server** to track configurations internally inside its system architecture database instead.
  * The pipeline uses `kubectl wait` to halt script execution until the core Argo CD pods are fully initialized and healthy.

### Step 3: Initialize GitOps Synchronization
* **Action:** Runs `kubectl apply -f deployment.yaml` followed by `argo-app.yaml`.
* **Under the Hood:**
  * In a traditional production cluster, Argo CD mounts external Git tokens and continuously clones manifests from remote servers. However, inside a temporary runner environment, the Argo CD pods are sandboxed and cannot access the runner host disk (`file:///github/workspace`).
  * To bypass this file isolation, the pipeline performs **Direct Seeding**. The runner shell executes `kubectl apply -f deployment.yaml` to deploy the application state straight to the cluster server.
  * The `sed` command modifies `argo-app.yaml` dynamically to point to the cluster's internal loopback destination (`https://default.svc`). When Argo CD receives this layout configuration, it discovers the active `gitops-nginx` pods are already running inside the cluster server, intercepts ownership, and establishes a managed GitOps tracking relationship.

### Step 4: Verify Live Deployment and Synchronization
* **Action:** Pauses execution for 20 seconds, then queries active resource tables.
* **Under the Hood:**
  * The pipeline executes `kubectl get pods -n default` and `kubectl get svc gitops-nginx-service`.
  * The log output returns healthy application containers and an active routing address, validating that the cluster state has been successfully established and brought under active management control.

---

## 🛡️ The GitOps Advantage (Self-Healing)

Now that this setup is complete, you have successfully shifted the deployment responsibility away from traditional push scripting. 

If an automated task or rogue administrative user attempts to manually change settings inside the cluster environment without codifying it first, the Argo CD Controller pod will immediately flag it as **Drift** during its next structural reconciliation check, wipe out the unmanaged change, and force the environment back into matching the configurations declared inside your code repository files.