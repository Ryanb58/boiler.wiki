Welcome to the boiler wiki!


## Grafana Dashboard:

Expose it:

```
kubectl -n istio-system port-forward $(kubectl -n istio-system get pod -l app=grafana -o jsonpath='{.items[0].metadata.name}') 3000:3000 &

```

If you are using Cloud Shell. You will need to expose it via the "Web Preview" feature.


