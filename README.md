# Best Buy Cloud-Native App - Final Project (CST8915)

## Application Overview

This is a cloud-native microservices application built for Best Buy. Customers can browse products and place orders through the Store-Front. Employees manage orders and products through the Store-Admin. Orders are automatically processed by the Makeline Service in the background. All data is stored in MongoDB.

The application is fully containerized with Docker, deployed on Azure Kubernetes Service (AKS), and has an automated CI/CD pipeline using GitHub Actions.

---

## Demo Video

🎥 YouTube Link: **[https://youtu.be/U5SV9DVvO94?si=CfhjVjMcqmsr-H5P]**

---

## Architecture Diagram

```mermaid
graph TD
    Customer["🧑 Customer"] -->|Browse & Order| SF["Store-Front\n(Port 3002)"]
    Employee["👷 Employee"] -->|Manage Orders & Products| SA["Store-Admin\n(Port 3003)"]

    SF -->|Proxy /api/products| PS["Product-Service\n(Port 3001)"]
    SF -->|Proxy /api/orders| OS["Order-Service\n(Port 3000)"]
    SA -->|Proxy /api/products| PS
    SA -->|Proxy /api/orders| OS

    OS -->|Save Orders| DB["MongoDB\n(StatefulSet)"]
    PS -->|Save Products| DB
    MS["Makeline-Service\n(Background Worker)"] -->|Poll & Complete Orders| DB

    subgraph AKS["☁️ Azure Kubernetes Service (AKS)"]
        SF
        SA
        PS
        OS
        MS
        DB
    end

    subgraph Config["🔧 Kubernetes Config"]
        CM["ConfigMap\n(MONGO_URI, Service URLs)"]
        SEC["Secret\n(MongoDB Password)"]
    end

    CM --> OS
    CM --> PS
    CM --> MS
    SEC --> DB
```

---

## Services Explained

| Service | What it does | Port |
|---|---|---|
| Store-Front | Customer shopping website - browse products, add to cart, place orders | 3002 |
| Store-Admin | Employee portal - view orders, manage products, update order status | 3003 |
| Order-Service | REST API - creates and manages customer orders in MongoDB | 3000 |
| Product-Service | REST API - manages product catalog in MongoDB | 3001 |
| Makeline-Service | Background worker - polls for pending orders and marks them completed | - |
| MongoDB | Database - stores all orders and products using a StatefulSet with persistent storage | 27017 |

---

## Why These Design Choices?

- **StatefulSet for MongoDB** - MongoDB needs stable storage and a fixed identity. If the pod restarts, data must survive. StatefulSets give each pod its own persistent volume.
- **ConfigMap for configuration** - Service URLs and MongoDB URI are stored in a ConfigMap so we can change them without rebuilding Docker images.
- **Secrets for sensitive data** - MongoDB password is stored as a Kubernetes Secret, not hardcoded in code.
- **Server-side proxy in Store-Front/Store-Admin** - The browser cannot reach internal Kubernetes services directly. The Node.js servers act as proxies, forwarding browser requests to internal services.
- **Separate repo per service** - Each microservice has its own GitHub repo and CI/CD pipeline. This is real-world practice - each team owns their service independently.
- **Liveness and Readiness Probes** - All services have `/health` endpoints. Kubernetes uses these to restart unhealthy pods automatically.

---

## Repository Links & Docker Hub Images

| Service | GitHub Repository | Docker Hub Image |
|---|---|---|
| Store-Front | [bestbuy-store-front](https://github.com/Divyang2599/bestbuy-store-front) | [divyang25/bestbuy-store-front](https://hub.docker.com/r/divyang25/bestbuy-store-front) |
| Store-Admin | [bestbuy-store-admin](https://github.com/Divyang2599/bestbuy-store-admin) | [divyang25/bestbuy-store-admin](https://hub.docker.com/r/divyang25/bestbuy-store-admin) |
| Order-Service | [bestbuy-order-service](https://github.com/Divyang2599/bestbuy-order-service) | [divyang25/bestbuy-order-service](https://hub.docker.com/r/divyang25/bestbuy-order-service) |
| Product-Service | [bestbuy-product-service](https://github.com/Divyang2599/bestbuy-product-service) | [divyang25/bestbuy-product-service](https://hub.docker.com/r/divyang25/bestbuy-product-service) |
| Makeline-Service | [bestbuy-makeline-service](https://github.com/Divyang2599/bestbuy-makeline-service) | [divyang25/bestbuy-makeline-service](https://hub.docker.com/r/divyang25/bestbuy-makeline-service) |

---

## Deployment Instructions

### Prerequisites
- Azure CLI installed
- kubectl installed
- Docker Desktop installed
- An Azure student subscription

### Step 1 - Create AKS Cluster
```bash
az login
az group create --name bestbuy-rg --location canadacentral
az aks create --resource-group bestbuy-rg --name bestbuy-aks --node-count 1 --node-vm-size Standard_D2as_v4 --generate-ssh-keys
az aks get-credentials --resource-group bestbuy-rg --name bestbuy-aks
```

### Step 2 - Deploy All Services
```bash
cd "Deployment Files"
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f mongodb-statefulset.yaml
kubectl apply -f product-service-deployment.yaml
kubectl apply -f order-service-deployment.yaml
kubectl apply -f makeline-service-deployment.yaml
kubectl apply -f store-admin-deployment.yaml
kubectl apply -f store-front-deployment.yaml
```

### Step 3 - Fix MongoDB DNS for Order and Makeline Services
```bash
kubectl edit configmap app-config
# Change MONGO_URI to: mongodb://mongodb-0.mongodb:27017/bestbuydb
kubectl rollout restart deployment/order-service
kubectl rollout restart deployment/makeline-service
```

### Step 4 - Get Public URLs
```bash
kubectl get services
# Look for EXTERNAL-IP of store-front and store-admin
```

### Step 5 - Verify All Pods Running
```bash
kubectl get pods
```

---

## CI/CD Pipeline

Each microservice has a GitHub Actions pipeline with 4 stages:

1. **Build** - Builds Docker image and pushes to Docker Hub with commit SHA tag
2. **Test** - Runs `npm test`
3. **Release** - Tags image as `latest` on Docker Hub
4. **Deploy** - Updates the running deployment on AKS using `kubectl set image`

Secrets required per repo: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `KUBE_CONFIG_DATA`
Variables required per repo: `DOCKER_IMAGE_NAME`, `DEPLOYMENT_NAME`, `CONTAINER_NAME`


---

## Bonus Features Implemented

- ✅ Liveness and Readiness Probes on all services
- ✅ Server-side proxy architecture (secure - backend services not exposed to browser)
- ✅ Meaningful commit history across all repositories
