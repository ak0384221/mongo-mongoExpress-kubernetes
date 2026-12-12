# MongoDB and Mongo Express on Kubernetes

A small Kubernetes example that deploys MongoDB and a Mongo Express web UI.

## Architecture

```text
Browser
   |
   | port 8081
   v
mongo-express-service (LoadBalancer)
   |
   | port 8081 -> targetPort 8081
   v
mongo-express Deployment
   |
   | mongodb://<credentials>@mongodb-service:27017
   v
mongodb-service (ClusterIP)
   |
   | port 27017 -> targetPort 27017
   v
mongodb Deployment
```

The project uses one replica for each application. MongoDB is available only inside the cluster, while Mongo Express is exposed through a `LoadBalancer` Service.

## Project Files

| File | Resource | Purpose |
| --- | --- | --- |
| `00-namespace.yaml` | Namespace | Creates the `dev` namespace |
| `01-secret.yaml` | Secret | Stores MongoDB root credentials |
| `02-configmap.yaml` | ConfigMap | Stores the internal MongoDB service name |
| `03-mongo.yaml` | Deployment | Runs MongoDB 7 |
| `04-mongo-svc.yaml` | Service | Exposes MongoDB on port `27017` inside the cluster |
| `05-mongo-express.yaml` | Deployment | Runs Mongo Express `1.0.2` |
| `06.me-svc.yaml` | Service | Exposes Mongo Express through a load balancer on port `8081` |

## Prerequisites

- A Kubernetes cluster
- `kubectl` configured for that cluster
- A load balancer implementation if using a cloud or local provider that supports `type: LoadBalancer`
- Internet access for Kubernetes nodes to pull `mongo:7` and `mongo-express:1.0.2`

For local clusters such as Minikube or Docker Desktop, `type: LoadBalancer` may require provider-specific forwarding or tunneling.

## Deploy

From the project directory:

```bash
kubectl apply -f .
```

This creates all resources in the namespace selected by your current `kubectl` context. The manifests do not set `metadata.namespace`, so the `dev` namespace is created but the Secret, ConfigMap, Deployments, and Services are not automatically placed in it.

To keep all namespaced resources in `dev`, update the manifests to include `namespace: dev` under `metadata`, or use a context/namespace that targets `dev`:

```bash
kubectl config set-context --current --namespace=dev
kubectl apply -f .
```

Verify the deployment:

```bash
kubectl get deployments,pods,services,secrets,configmaps
kubectl get pods
kubectl get deployment mongodb mongo-express
kubectl get service mongodb-service mongo-express-service
```

## Access Mongo Express

Wait for the Mongo Express pod to become ready:

```bash
kubectl wait --for=condition=available deployment/mongo-express --timeout=120s
```

If a load balancer external address is assigned:

```bash
kubectl get service mongo-express-service
```

Open:

```text
http://<EXTERNAL-IP>:8081
```

For Minikube:

```bash
minikube service mongo-express-service
```

For port forwarding without an external load balancer:

```bash
kubectl port-forward service/mongo-express-service 8081:8081
```

Then open `http://localhost:8081`.

## Credentials

The MongoDB credentials are stored in `mongodb-secret`:

| Secret key | Decoded value |
| --- | --- |
| `mongo-root-username` | `admin` |
| `mongo-root-password` | `MyPass123` |

Both values are Base64-encoded in `01-secret.yaml`.

> [!WARNING]
> These credentials are for local development and demonstration only. Do not use or commit real production credentials. Replace the Secret values and use a Kubernetes secret management solution for production environments.

You can inspect the Secret without decoding it:

```bash
kubectl get secret mongodb-secret
```

## Configuration

MongoDB receives its credentials from `mongodb-secret` through environment variables:

- `MONGO_INITDB_ROOT_USERNAME`
- `MONGO_INITDB_ROOT_PASSWORD`

Mongo Express reads:

- `DB_USER` and `DB_PASS` from `mongodb-secret`
- `DB_HOST` from the `mongodb-configmap`
- `ME_CONFIG_MONGODB_URL` built from those values

The MongoDB connection target is `mongodb-service:27017`.

## Data Persistence

Both applications use Deployments and neither manifest defines a `PersistentVolumeClaim`. MongoDB data therefore uses the container filesystem and may be lost if the MongoDB pod is deleted or recreated.

For persistent storage, add a PersistentVolumeClaim and mount it at `/data/db` in the MongoDB container.

## Troubleshooting

### Check pod status

```bash
kubectl get pods
kubectl describe pod -l app=mongodb
kubectl describe pod -l app=mongo-express
```

### View logs

```bash
kubectl logs deployment/mongodb
kubectl logs deployment/mongo-express
```

### Restart a deployment

```bash
kubectl rollout restart deployment/mongodb
kubectl rollout restart deployment/mongo-express
kubectl rollout status deployment/mongodb
kubectl rollout status deployment/mongo-express
```

### Verify MongoDB connectivity

Run a temporary MongoDB shell pod:

```bash
kubectl run mongo-client --rm -it --image=mongo:7 -- bash
```

Inside the pod:

```bash
mongosh "mongodb://admin:MyPass123@mongodb-service:27017"
```

## Cleanup

Delete the resources created from this directory:

```bash
kubectl delete -f .
```

If you apply into a custom namespace and are using `metadata.namespace: dev`, remove that namespace with:

```bash
kubectl delete namespace dev
```
