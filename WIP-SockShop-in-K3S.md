# Deploy Sock Shop

```
cd apm/sockshop
kubectl create ns sock-shop
kubectl apply -f k8s/complete-demo.yaml
```

## Test 

```
SOCKS_ENDPOINT=$(kubectl get svc front-end -n sock-shop -o jsonpath='{.spec.clusterIP}:{.spec.ports[0].port}')
```

```
curl $SOCKS_ENDPOINT
```

## Benchmark

```
docker run --rm weaveworksdemos/load-test -d 5 -h $SOCKS_ENDPOINT -c 15 -r 1000
```
