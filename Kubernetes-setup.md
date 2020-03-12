## rabbitmq
```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install --set rabbitmq.username=test --set rabbitmq.password=test rabbitmq bitnami/rabbitmq
```
## mongodb
```
helm install --name mongodb --set mongodbRootPassword=example,mongodbUsername=root,mongodbPassword=example,mongodbDatabase=squad stable/mongodb
```
## ingress
```
helm install stable/nginx-ingress --name nginx-ingress --set rbac.create=true
```
```
./k8s/helm/ingress.yaml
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