## rabbitmq
```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install --set rabbitmq.username=test --set rabbitmq.password=test --set volumePermissions.enabled=true rabbitmq bitnami/rabbitmq
```
## mongodb
```
helm install --set mongodbRootPassword=example --set mongodbUsername=root --set mongodbPassword=example --set mongodbDatabase=squad --set volumePermissions.enabled=true mongodb bitnami/mongodb
```
## ingress
```
helm install --set rbac.create=true nginx-ingress bitnami/nginx-ingress-controller
```
```
./k8s/helm/ingress.yaml
```
or for local:
```
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: test-ingress
spec:
  backend:
    serviceName: api-gateway
    servicePort: 80
```

## Identity secret

```
apiVersion: v1
kind: Secret
metadata:
  name: identity
type: "Opaque"
data:
  ClientId: "base64-encoded-string"
  ClientSecret: "base64-encoded-string"
```

## Connection strings
```
apiVersion: v1
kind: Secret
metadata:
  name: connection-strings
type: "Opaque"
data:
  ServiceBus: "base64-encoded-string"
  RabbitMQHealthCheck: "base64-encoded-string"
  MongoDb: "base64-encoded-string"
```