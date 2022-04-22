## Deploy with Kubernetes

### Get all nodes in cluster
```
$kubectl get node
$kubectl get node -o wide
```

### Deployment

Create deployment file
* Deployment
* ReplicaSet

```
$kubectl create deployment demo --image somkiat/demo-api:1.0 --dry-run -o yaml | egrep -v status
$kubectl create deployment demo --image somkiat/demo-api:1.0 --dry-run -o yaml | egrep -v status > api_deployment.yml
```

Deploy to cluster
```
$kubectl apply -f api_deployment.yml

$kubectl get all
$kubectl get pod
$kubectl get deployment
```

### Service

Create service file
```
$kubectl create service clusterip demo --tcp=8080:8080 --dry-run -o yaml
$kubectl create service clusterip demo --tcp=8080:8080 --dry-run -o yaml > api-service.yaml
```

Deploy to cluster
```
$kubectl apply -f api_service.yml

$kubectl get all
$kubectl get service
```

### Testing
```
$kubectl port-forward svc/demo 8080:8080

$curl localhost:8080
$curl localhost:8080/actuator/health
```