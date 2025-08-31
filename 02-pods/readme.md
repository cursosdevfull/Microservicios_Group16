# Pods

### Listar los pods
```
kubectl get pods
kubectl get po
```

### Crear un pod
```
kubectl run server-web --image nginx:alpine
```

### Crear un port-forward
```
kubectl port-forward server-web 7000:80
```

### Eliminar un pod
```
kubectl delete po server-web
```

### Ejecutar un manifiesto
```
kubectl apply -f <nombre del manifiesto>
```

### Eliminar un manifiesto
```
kubectl delete -f <nombre del manifiesto>
```
### Describir un pod
```
kubectl describe <recurso> <nombre del pod>
```
### Visualizar logs
```
kubectl logs <nombre del pod>
```
### Ingresar a un contenedor
```
kubectl exec -it web-sonarqube -- sh
kubectl exec -it web-sonarqube -c sonar -- sh
```
### Visualizar el manifiesto de un pod
```
kubectl get po <nombre del pod> -o yaml
``` 
### Listar los pods con sus etiquetas
```
kubectl get po --show-labels
```
### Filtrar pods por etiquetas
```
kubectl get po -l env=dev -l ...
```
