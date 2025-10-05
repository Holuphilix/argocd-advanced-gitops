# **Mini Project: Advanced GitOps with ArgoCD: Multi-Cluster Deployments, Microservices, and CI/CD Integration**

## **Project Overview**

This project explores **advanced GitOps techniques** using **ArgoCD**, focusing on real-world scenarios such as **multi-cluster Kubernetes deployments**, **microservices architectures**, and **CI/CD pipeline integration**. By completing this project, learners will gain hands-on experience in deploying, scaling, and managing applications using GitOps principles with ArgoCD.

## **Why is this Project Relevant**

In modern DevOps practices, **GitOps has become the standard** for managing Kubernetes clusters at scale. ArgoCD provides a reliable, declarative, and automated way to handle continuous delivery. This project is relevant because it equips learners with:

* Practical skills for **multi-cluster and microservices management**.
* Knowledge of integrating **ArgoCD into CI/CD pipelines**.
* Experience with **real-world challenges** such as compliance, security, and rollback strategies.

## **Project Goals and Objectives**

* **Goal:** To gain mastery in applying GitOps principles for complex, real-world Kubernetes deployments using ArgoCD.
* **Objectives:**

  1. Configure and manage **multi-cluster environments** with ArgoCD.
  2. Deploy and manage **microservices architectures** efficiently.
  3. Integrate ArgoCD into a **CI/CD pipeline** for automated delivery.
  4. Explore **case studies and best practices** for real-world GitOps adoption.

## **Prerequisites**

Before starting, ensure you have:

* Basic understanding of **Kubernetes concepts** (pods, deployments, services).
* Familiarity with **Git and version control workflows**.
* Knowledge of **Docker containerization**.
* Installed tools:

  * `kubectl`
  * `argocd` CLI
  * `git`
  * Docker
  * A Kubernetes environment (e.g., Minikube, EKS, or GKE).

## **Project Deliverables**

* A **GitOps-enabled project structure** with ArgoCD.
* Configured **multi-cluster deployments** and microservices applications.
* A working **CI/CD pipeline integrated with ArgoCD**.
* Case study analysis and **documented best practices**.
* Final documentation with **README.md and images**.

## **Tools & Technologies Used**

* **Kubernetes** (Multi-cluster setups using Minikube or AWS EKS)
* **ArgoCD** (GitOps continuous delivery tool)
* **Git & GitHub/GitLab** (Version control and repositories)
* **Docker** (Containerization)
* **GitHub Actions / Jenkins** (CI/CD pipeline integration)
* **Helm / Kustomize** (Configuration management for Kubernetes)

## **Project Components**

1. **Multi-Cluster Deployment Setup**
2. **Microservices Architecture Deployment**
3. **CI/CD Pipeline Integration with ArgoCD**
4. **Case Studies & Best Practices Analysis**
5. **Project Documentation**

## **Task 1: Project Setup and Git Version Control**

In this task, we **created the project directory, essential sub-directories, initialized files, and set up Git version control**, including a `.gitignore` to exclude unnecessary files from tracking.

### Step 1: Create Project Root Directory

```bash
mkdir argocd-advanced-gitops
cd argocd-advanced-gitops
```

### Step 2: Create Essential Sub-Directories

```bash
mkdir -p ci-cd/github/workflows
mkdir -p manifests/{argocd,argocd-config/notifications,base,database,environments/{dev,staging,prod},ingress,microservices/{microservice-1,microservice-2,microservice-3},multi-cluster/{cluster-1,cluster-2},projects,rbac,secrets}
mkdir images
```

### Step 3: Create Root README.md

```bash
touch README.md
```

This `README.md` will serve as the main project documentation file.

### Step 4: Initialize Git Repository

```bash
git init
```

This creates a `.git` folder and initializes the repository.

### Step 5: Create `.gitignore`

```bash
touch .gitignore
```

Add the following contents to `.gitignore`:

```gitignore
# OS-generated files
.DS_Store
Thumbs.db

# Editor/IDE configs
.vscode/
.idea/

# Logs and temp files
*.log
*.tmp
*.bak

# Docker image archives
*.tar

# Kubernetes generated files
*.out
*.swp

# Ignore build artifacts (if any CI/CD creates them)
build/
dist/

# Ignore Terraform state files if infra code is added later
*.tfstate
*.tfstate.backup
.terraform/
```

This ensures unnecessary files are not tracked in the repository.

### Step 6: Stage and Commit Initial Project

```bash
git add .
git commit -m "Initial commit: Project structure, essential directories, and Git setup"
```

### Step 7: Verify Git Status

```bash
git status
```

You should see that all tracked files are committed and the repository is ready for development.

### Final Project Structure

```bash
ARGOCD-ADVANCED-GITOPS/
├── .gitignore
├── README.md
├── ci-cd/
│   └── github/
│       └── workflows/
│           ├── build-and-push.yml
│           └── ci-cd-multi-env.yml
├── images/
├── manifests/
│   ├── argocd/
│   │   ├── argocd-cm.yaml
│   │   ├── argocd-ingress.yaml
│   │   └── argocd-config/
│   │       └── notifications/
│   │           ├── argocd-notifications-cm.yaml
│   │           └── argocd-notifications-secret.yaml
│   ├── base/
│   │   ├── deployment.yaml
│   │   ├── kustomization.yaml
│   │   └── service.yaml
│   ├── database/
│   │   └── database.yaml
│   ├── environments/
│   │   ├── dev/
│   │   │   ├── argocd-application.yaml
│   │   │   ├── kustomization.yaml
│   │   │   └── replicas-patch.yaml
│   │   ├── prod/
│   │   │   ├── argocd-application.yaml
│   │   │   ├── kustomization.yaml
│   │   │   └── replicas-patch.yaml
│   │   └── staging/
│   │       ├── argocd-application.yaml
│   │       ├── kustomization.yaml
│   │       └── replicas-patch.yaml
│   ├── ingress/
│   │   └── argocd-ingress.yaml
│   ├── microservices/
│   │   ├── microservice-1/
│   │   │   ├── argocd-application.yaml
│   │   │   ├── argocd-health.yaml
│   │   │   ├── deployment.yaml
│   │   │   ├── frontend.yaml
│   │   │   ├── rollout.yaml
│   │   │   └── service.yaml
│   │   ├── microservice-2/
│   │   │   ├── argocd-application.yaml
│   │   │   ├── backend.yaml
│   │   │   ├── deployment.yaml
│   │   │   ├── kustomization.yaml
│   │   │   ├── pre-sync-hook.yaml
│   │   │   └── service.yaml
│   │   └── microservice-3/
│   │       ├── argocd-application.yaml
│   │       ├── deployment.yaml
│   │       └── service.yaml
│   ├── multi-cluster/
│   │   ├── cluster-1/
│   │   │   ├── argocd-application.yaml
│   │   │   ├── deployment.yaml
│   │   │   └── service.yaml
│   │   └── cluster-2/
│   │       ├── argocd-application.yaml
│   │       ├── deployment.yaml
│   │       └── service.yaml
│   ├── projects/
│   │   ├── dev-project.yaml
│   │   └── prod-project.yaml
│   ├── rbac/
│   │   ├── argocd-rbac-cm.yaml
│   │   └── rbac-app.yaml
│   └── secrets/
│       └── docker-secret.yaml
├── argocd-notifications-cm.yaml
└── argocd-notifications-secret.yaml
```

✅ **Task 1 Completed**: The project is now initialized with the **full directory structure, README.md, `.gitignore`, and Git version control**. The repository is ready for further development.

## **Task 2: Setting Up Multi-Cluster Kubernetes Environment**

In this task, we will **configure multiple Kubernetes clusters** and **register them with ArgoCD** to enable multi-cluster management.

### Step 1: Set Up Multiple Kubernetes Clusters

You can use either **local clusters** for practice (like Minikube or Kind) or **cloud clusters** (like AWS EKS, GKE, or AKS) for a more realistic setup.

#### Using Minikube

```bash
# Create first cluster
minikube start -p cluster-1

# Create second cluster
minikube start -p cluster-2
```

> Each cluster will have a unique context in your `kubeconfig`.

### Step 2: Verify Cluster Contexts

```bash
kubectl config get-contexts
```

You should see entries for both clusters, e.g., `cluster-1` and `cluster-2`.

### Step 3: Install ArgoCD on the First Cluster

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

> Repeat for each cluster if you want ArgoCD installed per cluster, or use a **central ArgoCD instance** to manage multiple clusters.


### Step 4: Access ArgoCD

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Then open your browser at: `https://localhost:8080`

> Use the default admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### Step 5: Register Clusters with ArgoCD

Use the `argocd` CLI to add each cluster to ArgoCD:

```bash
# Log in to ArgoCD
argocd login localhost:8080

# Add cluster-1
argocd cluster add cluster-1

# Add cluster-2
argocd cluster add cluster-2
```

> `CONTEXT_NAME` refers to the cluster name in your `kubeconfig`.

### Step 6: Verify Registered Clusters

```bash
argocd cluster list
```

You should see all clusters registered and ready for ArgoCD management.

✅ **Task 2 Completed**: Multi-cluster environment is set up and registered with ArgoCD. You can now deploy applications across multiple clusters.

## **Task 3: Deploying Applications to Multiple Clusters with ArgoCD**

In this task, we will **create ArgoCD application definitions** and deploy applications to multiple Kubernetes clusters. This allows you to manage deployments across clusters efficiently.

### Step 1: Structure Your Git Repository for Multi-Cluster Applications

Inside the `manifests/multi-cluster/` directory, create folders for each environment/cluster:

```bash
manifests/multi-cluster/
├── cluster-1/
│   ├── deployment.yaml
│   └── service.yaml
└── cluster-2/
    ├── deployment.yaml
    └── service.yaml
```

> Each cluster can have customized manifests if needed (different namespaces, resource limits, or feature flags).

### Step 2: Deployment Manifest

**Create `deployment.yaml` for cluster-1 application:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: prod
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 80
```

And a corresponding `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
  namespace: prod
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

**Create `deployment.yaml` for cluster-2 application:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: prod
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 80
```
And a corresponding `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
  namespace: prod
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

### Step 3: Create ArgoCD Application Definitions

**Create an ArgoCD application YAML for `cluster-1`:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-cluster1
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/multi-cluster/cluster-1
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Create an ArgoCD application YAML for `cluster-2`:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-cluster2      # <-- changed from cluster1 to cluster2
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/multi-cluster/cluster-2
  destination:
    server: 'https://kubernetes.default.svc'  # or use cluster-2 context name if registered
    namespace: prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Step 4: Apply Application to ArgoCD

```bash
kubectl apply -f manifests/multi-cluster/cluster-1/argocd-application.yaml -n argocd
kubectl apply -f manifests/multi-cluster/cluster-2/argocd-application.yaml -n argocd
```

### Step 5: Verify Deployment

1. Open the ArgoCD dashboard: `https://localhost:8080`.
2. You should see `my-app-cluster1` and `my-app-cluster2` listed.
3. Click **Sync** (or use auto-sync) to deploy the applications.
4. Verify pods are running in each cluster:

```bash
kubectl get pods -n prod --context=cluster-1
kubectl get pods -n prod --context=cluster-2
```

### Step 6: Key Considerations

* **Namespaces**: Ensure each cluster has the correct namespace.
* **Customization**: Use `Kustomize` or `Helm` if you need environment-specific configurations.
* **Scaling**: Adjust replica counts per cluster as required.

✅ **Task 3 Completed**: Applications are deployed to multiple clusters via ArgoCD, and the setup is ready for multi-cluster management.

## **Task 4: Deploying Microservices with ArgoCD**

In this task, we will **organize microservices manifests** in the repository and create **ArgoCD applications for each microservice** to manage them independently.

### Step 1: Structure the Microservices Repository

Inside the `manifests/microservices/` directory, create folders for each microservice:

```bash
manifests/microservices/
├── microservice-1/
│   ├── deployment.yaml
│   └── service.yaml
├── microservice-2/
│   ├── deployment.yaml
│   └── service.yaml
└── microservice-3/
    ├── deployment.yaml
    └── service.yaml
```

> Each folder contains Kubernetes manifests specific to that microservice.

### Step 2: Deployment Manifest for microservice

#### **For Microservice 1 :**

`microservice-1/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: microservice-1
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: microservice-1
  template:
    metadata:
      labels:
        app: microservice-1
    spec:
      containers:
      - name: microservice-1
        image: microservice-1:latest
        ports:
        - containerPort: 8080
```

`microservice-1/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: microservice-1-service
  namespace: dev
spec:
  selector:
    app: microservice-1
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

#### **For Microservice 2 :**

`microservice-2/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: microservice-2
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: microservice-2
  template:
    metadata:
      labels:
        app: microservice-2
    spec:
      containers:
      - name: microservice-2
        image: microservice-2:latest
        ports:
        - containerPort: 8081
```

`microservice-2/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: microservice-2-service
  namespace: dev
spec:
  selector:
    app: microservice-2
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8081
  type: ClusterIP
```

#### **For Microservice 3 :**

`microservice-3/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: microservice-3
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: microservice-3
  template:
    metadata:
      labels:
        app: microservice-3
    spec:
      containers:
      - name: microservice-3
        image: microservice-3:latest
        ports:
        - containerPort: 8082
```

`microservice-3/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: microservice-3-service
  namespace: dev
spec:
  selector:
    app: microservice-3
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8082
  type: ClusterIP
```

### Step 3: Create ArgoCD Applications for Each Microservice

Each microservice should have its **own ArgoCD application**. Application for `microservice-1`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-1
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/microservices/microservice-1
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

`microservice-2 ArgoCD Application`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-2
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/microservices/microservice-2
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

`microservice-3 ArgoCD Application`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-3
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/microservices/microservice-3
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Step 4: Apply Applications in ArgoCD

```bash
kubectl apply -f manifests/microservices/microservice-1/argocd-application.yaml -n argocd
kubectl apply -f manifests/microservices/microservice-2/argocd-application.yaml -n argocd
kubectl apply -f manifests/microservices/microservice-3/argocd-application.yaml -n argocd
```

> Verify in ArgoCD dashboard. Each microservice should appear as a **separate application**.

### Step 5: Verify Deployments

```bash
kubectl get pods -n dev --context=<cluster-context-name>
kubectl get svc -n dev --context=<cluster-context-name>
```

> Each microservice should have running pods and accessible services.

### Step 6: Key Best Practices

1. **Independent Management** – Each microservice can be updated, rolled back, or scaled independently.
2. **Environment Separation** – Use namespaces like `dev`, `staging`, and `prod` for isolation.
3. **Helm/Kustomize** – Consider using Helm or Kustomize for parameterizing microservice deployments.
4. **Auto-Sync** – Enable auto-sync for faster continuous deployment.

✅ **Task 4 Completed**: Microservices are now **structured, deployed, and managed independently** via ArgoCD.

## **Task 5: Integrating ArgoCD into a CI/CD Pipeline**

In this task, we integrate **ArgoCD** into a CI/CD pipeline so that application changes (new code or new Docker images) are automatically built, pushed, and deployed to Kubernetes.

### Step 1: Choose CI Tool

For this project, we’ll use **GitHub Actions** because:

* It integrates directly with your GitHub repository.
* It supports Docker builds and registry pushes.
* It can update Kubernetes manifests automatically.

### Step 2: CI Workflow – Build and Push Docker Image

Create a workflow file in your repo:

📂 `.github/workflows/build-and-push.yml`

```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [ main ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v2

      - name: Log in to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_TOKEN }}

      - name: Build Docker image
        run: docker build -t ${{ secrets.DOCKER_HUB_USERNAME }}/my-app:latest .

      - name: Push Docker image
        run: docker push ${{ secrets.DOCKER_HUB_USERNAME }}/my-app:latest
```

✅ This workflow:

* Runs when code is pushed to `main`.
* Builds and pushes a Docker image to Docker Hub.

### Step 3: Update Kubernetes Manifests

After pushing the new image, we need to update `deployment.yaml` with the new tag.
You can either:

1. **Manually bump the version** in `deployment.yaml` before commit.
2. **Automate image updates** using a GitHub Action or ArgoCD Image Updater.

**GitHub Action step to update manifest:**

```yaml
      - name: Update Kubernetes manifest with new image
        run: |
          sed -i "s|image: .*$|image: ${{ secrets.DOCKER_HUB_USERNAME }}/my-app:latest|g" manifests/microservices/microservice-1/deployment.yaml
          git config --global user.name "github-actions"
          git config --global user.email "actions@github.com"
          git commit -am "Update image to latest"
          git push
```

### Step 4: ArgoCD Continuous Deployment

ArgoCD watches your GitHub repo.
When the manifest (`deployment.yaml`) is updated with the new image tag:

* ArgoCD detects the change.
* It syncs the application automatically (since we enabled `syncPolicy.automated`).
* The updated pod is deployed in Kubernetes.

### Step 5: Enable Auto-Sync and Webhooks

1. In each ArgoCD Application YAML, ensure:

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

2. Configure GitHub → ArgoCD webhook (optional).
   This ensures **instant sync** when manifests change in GitHub.

### Step 6: Verify Deployment

```bash
kubectl get pods -n dev --context=<cluster-context-name>
```

You should see **new pods** running with the updated Docker image.

### ✅ Task 5 Completed

At this stage, your pipeline is:

1. **Push code → GitHub Actions builds & pushes Docker image**.
2. **Manifest is updated with new image tag**.
3. **ArgoCD auto-syncs → Kubernetes cluster gets updated deployment**.

## **Task 6: RBAC and AppProjects (GitOps Managed)**

### Step 1: Create a Project for Each Environment

We use `AppProject` to logically separate applications by environment.

📄 `manifests/projects/dev-project.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: dev
  namespace: argocd
spec:
  description: Development environment applications
  sourceRepos:
    - 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
  destinations:
    - namespace: dev
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```

📄 `manifests/projects/prod-project.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: prod
  namespace: argocd
spec:
  description: Production environment applications
  sourceRepos:
    - 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
  destinations:
    - namespace: prod
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```

### Step 2: Assign Applications to Projects

Update your existing `Application` manifests to use these projects:

📄 For **microservice-1** (dev):

```yaml
spec:
  project: dev
```

📄 Example for **cluster-1** (prod):

```yaml
spec:
  project: prod
```

### Step 3: GitOps RBAC Management

We’ll create a new folder `manifests/rbac/` to store ArgoCD RBAC config.

📄 `manifests/rbac/argocd-rbac-cm.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    # Dev team can fully manage apps in dev project
    p, role:dev-team, applications, get, dev/*, allow
    p, role:dev-team, applications, create, dev/*, allow
    p, role:dev-team, applications, sync, dev/*, allow
    p, role:dev-team, applications, delete, dev/*, deny

    # Prod team can view and sync apps in prod project, but not create/delete
    p, role:prod-team, applications, get, prod/*, allow
    p, role:prod-team, applications, sync, prod/*, allow
    p, role:prod-team, applications, create, prod/*, deny
    p, role:prod-team, applications, delete, prod/*, deny
```

### Step 4: Deploy RBAC Config via ArgoCD

Now create an ArgoCD application to sync RBAC configuration itself.

📄 `manifests/rbac/rbac-app.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: argocd-rbac
  namespace: argocd
spec:
  project: prod
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/rbac
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### ✅ Final Project Structure Update

```bash
argocd-advanced-gitops/
├── manifests/
│   ├── multi-cluster/
│   ├── microservices/
│   ├── projects/
│   │   ├── dev-project.yaml
│   │   └── prod-project.yaml
│   └── rbac/
│       ├── argocd-rbac-cm.yaml
│       └── rbac-app.yaml
├── ci-cd/
├── images/
└── README.md
```

👉 **End Result**:

* RBAC policies are managed as **code** (GitOps).
* `dev-team` and `prod-team` have **different levels of access**.
* Environments are cleanly separated via **AppProjects**.

## **Task 7: Sync Dependencies with Sync-Waves**

In this task, we will configure **ArgoCD Sync Waves** so that resources are deployed in a strict order:
**Database → Backend → Frontend.**

This ensures that the database is available before the backend starts, and the backend is ready before the frontend deploys.


### Step 1: Add Sync-Wave Annotations

ArgoCD uses the annotation `argocd.argoproj.io/sync-wave` to determine deployment order.

* **Lower numbers deploy first**
* **Higher numbers deploy later**
* **Default = `0`**

### **Step 2: Create and Place Files**

📂 File locations in your repo:

```
manifests/
├── database/
│   └── database.yaml
├── microservices/
│   ├── microservice-1/
│   │   ├── argocd-application.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── frontend.yaml        <-- NEW
│   ├── microservice-2/
│   │   ├── argocd-application.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── backend.yaml         <-- NEW
│   └── microservice-3/
│       ├── argocd-application.yaml
│       ├── deployment.yaml
│       └── service.yaml
└── multi-cluster/
    ├── cluster-1/
    │   ├── argocd-application.yaml
    │   ├── deployment.yaml
    │   └── service.yaml
    └── cluster-2/
        ├── argocd-application.yaml
        ├── deployment.yaml
        └── service.yaml
```
#### 1. Database (Sync-Wave: -1)

📂 Location: `manifests/database/database.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-database
  namespace: dev
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-database
  template:
    metadata:
      labels:
        app: my-database
    spec:
      containers:
      - name: my-database
        image: postgres:13
        ports:
        - containerPort: 5432
```

#### 2. Backend (Sync-Wave: 0)

📂 Location: `manifests/microservices/microservice-2/backend.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: dev
  annotations:
    argocd.argoproj.io/sync-wave: "0"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: my-backend:latest
        ports:
        - containerPort: 8080
```

#### 3. Frontend (Sync-Wave: 1)

📂 Location: `manifests/microservices/microservice-1/frontend.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: dev
  annotations:
    argocd.argoproj.io/sync-wave: "1"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: my-frontend:latest
        ports:
        - containerPort: 3000
```

### Step 3: Sync in ArgoCD

1. Push your changes to GitHub.
2. In ArgoCD UI, open your **application**.
3. Click **Sync → Synchronize → Apply Out of Sync**.
4. Verify deployment order:

   * **Database starts first** (wave `-1`)
   * **Backend starts after database** (wave `0`)
   * **Frontend starts last** (wave `1`)

✅ Your dependency-aware sync is now working properly!

## **Task 8: Implement Health Checks and Resource Hooks**

In this task, you will configure **custom health checks** and **resource hooks** to give ArgoCD better visibility and control over your deployments.

### Step 1: Add Health Checks

ArgoCD lets you define **custom health checks** using Lua scripts to determine when a resource is healthy.

📂 `manifests/microservices/microservice-1/argocd-health.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: custom-health
  namespace: argocd
spec:
  description: "Custom health checks for microservices"
  sourceRepos:
    - '*'
  destinations:
    - namespace: dev
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
status:
  health:
    lua: |
      hs = {}
      if obj.status ~= nil then
        if obj.status.availableReplicas == obj.spec.replicas then
          hs.status = "Healthy"
          hs.message = "All replicas are available"
        else
          hs.status = "Progressing"
          hs.message = "Waiting for replicas to be available"
        end
      else
        hs.status = "Progressing"
        hs.message = "Deployment is starting"
      end
      return hs
```

This ensures ArgoCD doesn’t mark your deployment as “Healthy” until all replicas are ready.

### Step 2: Add Resource Hooks

Hooks let you run tasks **before, during, or after** a sync.
Running a database migration job **before deploying your backend**.

📂 `manifests/microservices/microservice-2/pre-sync-hook.yaml`

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate-database
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
      - name: migrate
        image: my-backend:latest
        command: ["npm", "run", "migrate"]
      restartPolicy: Never
```

This job will run **before the backend service** is deployed.

### Step 3: Apply and Test

1. Push your changes to GitHub.
2. Trigger a sync in ArgoCD.
3. Observe:

   * Health status should only turn green when replicas are ready.
   * Migration job should run before backend deployment.

✅ With health checks and hooks, your ArgoCD setup is more **production-ready** and **reliable**.

## **Task 9: Implement Notifications and Alerts**

In this task, we’ll configure **ArgoCD Notifications** so you get alerts for important events like:

* Sync started / completed
* Sync failed
* Application health degraded
* Rollback events

### Step 1: Install ArgoCD Notifications

If you installed ArgoCD using Helm, notifications are usually enabled by default.
Otherwise, apply the notification manifests:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj-labs/argocd-notifications/stable/manifests/install.yaml
```

### Step 2: Configure Notification Subscriptions

📂 File: `ci-cd/argocd-notifications-cm.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  subscriptions: |
    - recipients:
        - slack:#gitops-alerts
      triggers:
        - on-sync-failed
        - on-sync-succeeded
        - on-health-degraded
```

This sends alerts to a **Slack channel**.

### Step 3: Configure Notification Secrets

📂 File: `ci-cd/argocd-notifications-secret.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-notifications-secret
  namespace: argocd
stringData:
  slack-token: xoxb-your-slack-bot-token
```

Replace with your real Slack token.

### Step 4: Verify Notifications

1. Push changes to GitHub.
2. Sync an application in ArgoCD.
3. Break something intentionally (e.g., wrong image tag).
4. You should get alerts in Slack (or your chosen channel).


## **Task 10: Implement Progressive Delivery with Argo Rollouts**

This task introduces **Argo Rollouts**, an advanced deployment controller for Kubernetes, which integrates seamlessly with ArgoCD to enable Canary, Blue-Green, and Progressive Delivery strategies.

### Step 1: Install Argo Rollouts

Apply the Argo Rollouts controller to your cluster:

```bash
kubectl apply -n argocd -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

Verify installation:

```bash
kubectl get pods -n argocd | grep rollouts
```

### Step 2: Create a Canary Deployment

📂 File: `manifests/microservices/microservice-1/rollout.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: microservice-1-rollout
  namespace: dev
spec:
  replicas: 3
  strategy:
    canary:
      steps:
        - setWeight: 20
        - pause: { duration: 30s }
        - setWeight: 50
        - pause: { duration: 1m }
        - setWeight: 100
  selector:
    matchLabels:
      app: microservice-1
  template:
    metadata:
      labels:
        app: microservice-1
    spec:
      containers:
        - name: microservice-1
          image: holuphilix/microservice-1:latest
          ports:
            - containerPort: 80
```

### Step 3: Update ArgoCD Application

Update the ArgoCD Application for `microservice-1` to reference the rollout file.
📂 File: `manifests/microservices/microservice-1/argocd-application.yaml`

```yaml
source:
  repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
  targetRevision: HEAD
  path: manifests/microservices/microservice-1
```

Now ArgoCD will track the **rollout resource** instead of a traditional Deployment.

### Step 4: Monitor Rollout Progress

Use Argo Rollouts CLI to watch the rollout:

```bash
kubectl argo rollouts get rollout microservice-1-rollout -n dev
kubectl argo rollouts dashboard
```

### ✅ **Outcome:**

* Canary deployment releases new versions gradually.
* You can pause, promote, or rollback directly from Argo Rollouts UI/CLI.
* Reduces risk of production outages.

## **Task 11: Secure Secret Management with Sealed Secrets**

In GitOps, storing plain Kubernetes `Secrets` in Git is insecure. Instead, we’ll use **Bitnami Sealed Secrets**, which allows you to encrypt secrets before committing them to Git. The controller decrypts them inside the cluster only.

### Step 1: Install Sealed Secrets Controller

```bash
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/latest/download/controller.yaml
```

Verify:

```bash
kubectl get pods -n kube-system | grep sealed-secrets
```

### Step 2: Create a Kubernetes Secret

Docker Hub credentials

```bash
kubectl create secret docker-registry dockerhub-cred \
  --docker-username=$DOCKER_HUB_USERNAME \
  --docker-password=$DOCKER_HUB_TOKEN \
  --docker-Oluphilix@gmail.com \
  -n dev \
  --dry-run=client -o yaml > dockerhub-secret.yaml
```

### Step 3: Seal the Secret

Encrypt the secret with the Sealed Secrets controller’s public key:

```bash
kubeseal --format=yaml < dockerhub-secret.yaml > dockerhub-sealed-secret.yaml
```

### Step 4: Store in Git Repository

📂 Location: `manifests/secrets/`

```
manifests/
└── secrets/
    └── dockerhub-sealed-secret.yaml
```

### Step 5: Reference in Deployments

Update your microservice `deployment.yaml` to use the sealed secret for pulling images:

```yaml
spec:
  template:
    spec:
      imagePullSecrets:
        - name: dockerhub-cred
```

### ✅ **Outcome:**

* No plain-text secrets in Git.
* Sealed secrets are safe to commit & push.
* Controller automatically decrypts them inside the cluster.

## **Task 12: Manage Multi-Environment Configurations with Kustomize**

In this task, we’ll separate environment-specific configurations (dev, staging, prod) while reusing base manifests for consistency.

### Step 1: Create Base Manifests

📂 Location: `manifests/base/`

`deployment.yaml` 

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: microservice-1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: microservice-1
  template:
    metadata:
      labels:
        app: microservice-1
    spec:
      containers:
        - name: microservice-1
          image: holuphilix/microservice-1:latest
          ports:
            - containerPort: 80
```
📂 Location: `manifests/base/`

`service.yaml` 

```yaml
apiVersion: v1
kind: Service
metadata:
  name: microservice-1
  labels:
    app: microservice-1
spec:
  selector:
    app: microservice-1
  ports:
    - protocol: TCP
      port: 80        # ClusterIP service port
      targetPort: 8080 # Matches containerPort in deployment.yaml
  type: ClusterIP
```

📂 `kustomization.yaml` in `base/`:

```yaml
resources:
  - deployment.yaml
  - service.yaml
```

### Step 2: Create Environment Overlays

📂 Microservice-1: `manifests/environments/`

* `dev/`
* `staging/`
* `prod/`

Each overlay reuses the base and customizes replicas.

📂 `manifests/environments/dev/kustomization.yaml`

```yaml
resources:
  - ../../base

namePrefix: dev-
commonLabels:
  env: dev

patchesStrategicMerge:
  - replicas-patch.yaml
```

📂 `replicas-patch.yaml` for dev

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: microservice-1
spec:
  replicas: 1
```

📂 `manifests/environments/staging/kustomization.yaml`

```yaml
resources:
  - ../../base

namePrefix: staging-
commonLabels:
  env: staging

patchesStrategicMerge:
  - replicas-patch.yaml
```

📂 `replicas-patch.yaml` for staging

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: microservice-1
spec:
  replicas: 2
```

📂 `manifests/environments/prod/kustomization.yaml`

```yaml
resources:
  - ../../base

namePrefix: prod-
commonLabels:
  env: prod

patchesStrategicMerge:
  - replicas-patch.yaml
```

📂 `replicas-patch.yaml` for prod

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: microservice-1
spec:
  replicas: 5
```

### Step 3: Update ArgoCD Applications

For each environment, create an `Application` pointing to its overlay.

📂 `manifests/environments/dev/argocd-application.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-1-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/environments/dev
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

📂 `manifests/environments/staging/argocd-application.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-1-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/environments/staging
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

📂 `manifests/environments/prod/argocd-application.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-1-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: HEAD
    path: manifests/environments/prod
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### ✅ Outcome

* Shared **base manifests** → less duplication.
* Overlays per environment → tailored configs (replicas, labels, resources).
* ArgoCD deploys each environment independently via its own `Application`.

## **Task 13: Managing Secrets Securely with Sealed Secrets**

In GitOps, storing plain-text Kubernetes `Secret` objects in Git is a **security risk**.
To address this, we use **Bitnami Sealed Secrets**, which allows you to store an **encrypted version** of the secret safely in Git.
At runtime, the **Sealed Secrets Controller** inside the cluster decrypts them into normal Kubernetes `Secret` objects.

### Step 1: Install Sealed Secrets Controller

Run the following command to deploy the controller into your cluster (do this for each cluster you want to secure):

```bash
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.27.1/controller.yaml
```

Verify it is running:

```bash
kubectl get pods -n kube-system | grep sealed-secrets
```

### Step 2: Install kubeseal CLI

On your local machine (where you manage Git), install the CLI tool:

```bash
sudo wget https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.27.1/kubeseal-linux-amd64 -O /usr/local/bin/kubeseal
sudo chmod +x /usr/local/bin/kubeseal
```

### Step 3: Create a Kubernetes Secret

Docker registry secret (`docker-secret.yaml`):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: docker-secret
  namespace: dev
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <BASE64_ENCODED_DOCKER_CONFIG>
```

### Step 4: Seal the Secret

Run the following command to encrypt the secret:

```bash
kubectl create secret docker-registry docker-secret \
  --docker-username=$DOCKER_USER \
  --docker-password=$DOCKER_PASS \
  --docker-email=$DOCKER_EMAIL \
  --dry-run=client -o yaml > docker-secret.yaml

kubeseal --format=yaml < docker-secret.yaml > docker-sealedsecret.yaml
```

The output file (`docker-sealedsecret.yaml`) is safe to **commit to Git**.
Only the Sealed Secrets Controller in your cluster can decrypt it.

### Step 5: ArgoCD Sync

Since ArgoCD manages the repo, it will detect the sealed secret manifest and apply it.
The Sealed Secrets controller will convert it into a usable `Secret` in the cluster automatically.

### ✅ **Outcome:**

* Secrets are now **encrypted in Git**.
* Only your cluster can decrypt them.
* ArgoCD continues to manage them as part of GitOps.

## **Task 14: Multi-Environment CI/CD with ArgoCD**

In Task 5, we built a basic **CI/CD pipeline** that automatically built a Docker image, pushed it to Docker Hub, and updated the Kubernetes manifests for a single environment (**dev**).

Now, we’ll extend this to a **multi-environment setup (dev, staging, prod)** and integrate it seamlessly with **ArgoCD GitOps workflows**.

### Step 1: Directory Setup for Environments

We already organized our manifests with **overlays** per environment.
Each environment has its own folder under `manifests/environments/`:

```
manifests/
├── base/
├── environments/
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   ├── replicas-patch.yaml
│   ├── staging/
│   │   ├── kustomization.yaml
│   │   ├── replicas-patch.yaml
│   ├── prod/
│   │   ├── kustomization.yaml
│   │   ├── replicas-patch.yaml
```

This ensures each environment can scale independently (e.g., replicas = 1 in dev, 2 in staging, 5 in prod).

### Step 2: GitHub Actions Workflow

We’ll extend the CI pipeline to **build once** and then **deploy to multiple environments**.

📂 `.github/workflows/ci-cd-multi-env.yml`

```yaml
name: Multi-Env CI/CD Pipeline

on:
  push:
    branches: [ main ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v2

      - name: Log in to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_TOKEN }}

      - name: Build Docker image
        run: |
          IMAGE_TAG=${{ github.sha }}
          docker build -t ${{ secrets.DOCKER_HUB_USERNAME }}/my-app:$IMAGE_TAG .
          docker push ${{ secrets.DOCKER_HUB_USERNAME }}/my-app:$IMAGE_TAG
          echo "IMAGE_TAG=$IMAGE_TAG" >> $GITHUB_ENV

  update-manifests:
    runs-on: ubuntu-latest
    needs: build-and-push
    steps:
      - name: Checkout repo
        uses: actions/checkout@v2

      - name: Update manifests with new image tag
        run: |
          for env in dev staging prod; do
            sed -i "s|image: .*$|image: ${{ secrets.DOCKER_HUB_USERNAME }}/my-app:${{ env.IMAGE_TAG }}|g" manifests/environments/$env/kustomization.yaml
          done
          git config --global user.name "github-actions"
          git config --global user.email "actions@github.com"
          git commit -am "Update image to ${{ env.IMAGE_TAG }} across environments"
          git push
```

✅ What happens here:

1. A Docker image is built **once** (tagged with commit SHA).
2. The manifests for **dev, staging, and prod** are updated to reference this new image.
3. ArgoCD auto-syncs each environment (since we enabled automated sync in earlier tasks).

### Step 3: ArgoCD Applications per Environment

Each environment has its **own Application** already (from Task 12).
for staging:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-1-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/Holuphilix/argocd-advanced-gitops.git'
    targetRevision: main
    path: manifests/environments/staging
  destination:
    server: https://kubernetes.default.svc
    namespace: staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

This way, when GitHub Actions updates manifests in `staging/`, ArgoCD deploys them to the **staging namespace** automatically.

### Step 4: Promotion Strategy

Instead of deploying to all environments at once, you can adopt a **promotion workflow**:

1. Auto-deploy to **dev** on every push.
2. Deploy to **staging** only when a PR is merged or a release is tagged.
3. Deploy to **prod** only after manual approval.

This can be achieved using GitHub Actions conditions:

```yaml
on:
  push:
    branches: [ main ]
  workflow_dispatch:  # manual trigger for prod
```

### ✅ **Outcome**

* **Dev** auto-updates on every commit.
* **Staging** can be updated after testing/PR merge.
* **Prod** can be updated only after approval (safe release process).
* ArgoCD handles the **deployment sync** into each cluster namespace.

## **Task 15: Implementing ArgoCD Notifications**

ArgoCD provides a **notifications system** that can send alerts to Slack, Microsoft Teams, Email, or other channels whenever application events occur (e.g., sync succeeded, failed, or degraded).

This ensures that your team gets **real-time visibility** into GitOps deployments.

### Step 1: Install ArgoCD Notifications

ArgoCD Notifications is usually bundled with newer ArgoCD versions.
Check if it’s enabled:

```bash
kubectl get deployment -n argocd argocd-notifications-controller
```

If not, install it:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/notifications.yaml
```

### Step 2: Configure Notification Settings

Create a ConfigMap (`manifests/argocd-config/notifications/argocd-notifications-cm.yaml`) in the `argocd` namespace:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  # Define notification templates
  template.app-sync-succeeded: |
    message: |
      ✅ Application {{.app.metadata.name}} synced successfully in {{.app.status.operationState.phase}} state.

  template.app-sync-failed: |
    message: |
      ❌ Application {{.app.metadata.name}} failed to sync.
      Reason: {{.app.status.operationState.message}}

  # Define triggers
  trigger.on-sync-succeeded: |
    - send: [slack]
      when: app.status.operationState.phase in ['Succeeded']

  trigger.on-sync-failed: |
    - send: [slack]
      when: app.status.operationState.phase in ['Failed']
```

Apply it:

```bash
kubectl apply -f argocd-notifications-cm.yaml
```

### Step 3: Configure a Notification Service

Create a Secret (`manifests/argocd-config/notifications/argocd-notifications-secret.yaml`) with your Slack webhook:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-notifications-secret
  namespace: argocd
stringData:
  slack-token: <YOUR_SLACK_WEBHOOK_URL>
```

Then update the ConfigMap to include Slack as a service:

```yaml
  service.slack: |
    token: $slack-token
    username: argocd-bot
```

### Step 4: Subscribe Applications to Notifications

You can subscribe at the **application level** by adding an annotation to your ArgoCD `Application`:

```yaml
metadata:
  annotations:
    notifications.argoproj.io/subscribe.on-sync-succeeded.slack: "true"
    notifications.argoproj.io/subscribe.on-sync-failed.slack: "true"
```

This means the app will send Slack messages whenever a sync succeeds or fails.

### ✅ **Outcome**

* Notifications are now enabled.
* Teams receive real-time alerts on **sync success, failure, or health changes**.
* Works with Slack, Teams, Email, Webhooks, or custom integrations.

## **Task 16: Securing ArgoCD Access**

Security is critical when managing infrastructure via GitOps.
In this task, we’ll **secure ArgoCD** by:

1. Enforcing **TLS (HTTPS)** for the ArgoCD UI/API.
2. Optionally integrating with **SSO providers** (Google, Okta, Azure AD, LDAP).
3. Leveraging **RBAC policies** (already defined in **Task 6**) for fine-grained access control.

### Step 1: Enable TLS for ArgoCD

By default, ArgoCD UI runs on HTTP.
We will enable HTTPS using **Ingress + TLS certificate**.

📄 `manifests/ingress/argocd-ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server-ingress
  namespace: argocd
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
      - argocd.holuphilix.dev
    secretName: argocd-tls
  rules:
  - host: argocd.holuphilix.dev
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: argocd-server
            port:
              number: 443
```

* Use **cert-manager** (with Let’s Encrypt) to auto-manage TLS.

### Step 2: Configure ArgoCD to Use TLS

Edit the ArgoCD server deployment to serve HTTPS.

📄 `manifests/argocd/argocd-cm.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  url: https://argocd.holuphilix.dev
```

### Step 3: Integrate SSO (Optional, Enterprise Ready)

ArgoCD supports multiple SSO providers via **OIDC configuration**.
Example: Google OAuth2

📄 `manifests/argocd/argocd-cm.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  url: https://argocd.holuphilix.dev
  dex.config: |
    connectors:
    - type: google
      id: google
      name: Google
      config:
        clientID: $GOOGLE_CLIENT_ID
        clientSecret: $GOOGLE_CLIENT_SECRET
        redirectURI: https://argocd.example.com/api/dex/callback
```

* Store `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` as Kubernetes Secrets.
* This allows users to log in with their Google accounts.

### Step 4: Enforce RBAC (Reuse Task 6)

We already defined **RBAC policies** in **Task 6**.
They will automatically apply here once users authenticate via SSO.

* **Dev team** → Full access to `dev` project.
* **Prod team** → Limited access (sync/view only).

### Step 5: Verify Secure Access

1. Access ArgoCD UI via HTTPS:

   ```
   https://argocd.holuphilix.dev
   ```

2. Log in with SSO (or local admin if SSO not enabled).

3. Confirm RBAC roles restrict access appropriately.

### ✅ **Outcome:**

* ArgoCD UI/API is **secured with TLS (HTTPS)**.
* Teams can log in using **SSO** or **local accounts**.
* RBAC (from Task 6) ensures **principle of least privilege**.

## **Task 17: Conclusion, Push to GitHub Repository & Author Section**

### **Conclusion**

In this project, we successfully implemented **Advanced GitOps techniques with ArgoCD**, covering:

* Multi-environment deployments (**dev, staging, prod**)
* Multi-service management (microservices GitOps)
* Multi-cluster configuration with ArgoCD
* App-of-Apps pattern for scalable deployments
* CI/CD integration with **GitHub Actions + ArgoCD**
* Secure secret management with **Sealed Secrets**
* Notifications via **Slack integration**
* Security hardening with **RBAC and TLS**

👉 With these, you now have a **production-grade GitOps setup** capable of handling **real-world Kubernetes deployments**.

### **Push Project to GitHub Repository**

1. Initialize Git (if not already done):

```bash
git init
git remote add origin git@github.com:Holuphilix/argocd-advanced-gitops.git
```

2. Add and commit changes:

```bash
git add .
git commit -m "Final project: Advanced GitOps with ArgoCD"
```

3. Push to GitHub:

```bash
git branch -M main
git push -u origin main
```

### 👨‍💻 **Author**

**Philip Oluwaseyi Oludolamu**  
-  DevOps Engineer | Cloud & GitOps Enthusiast  
- 📍 Based in Northern Cyprus | Aspiring to work in USA/Spain  
- 💼 Specialized in CI/CD, Kubernetes, Terraform, and GitOps  
- 📧 Email: oluphilix@gmail.com  
- 🌐 GitHub: [Holuphilix](https://github.com/Holuphilix)  
- 💼 LinkedIn: [Philip Oludolamu](https://www.linkedin.com/in/philip-oludolamu)  
