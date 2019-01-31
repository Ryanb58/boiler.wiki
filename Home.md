Welcome to the boiler wiki!

## Add istio sidecar container automatically. 

Just add this label:

```
kubectl label namespace default istio-injection=enabled
```

## Grafana Dashboard:

Expose it:

```
kubectl -n istio-system port-forward $(kubectl -n istio-system get pod -l app=grafana -o jsonpath='{.items[0].metadata.name}') 3000:3000 &

```

If you are using Cloud Shell. You will need to expose it via the "Web Preview" feature.


## Dot Viz:

Visualize your services layouts & communication.

```
kubectl -n istio-system port-forward $(kubectl -n istio-system get pod -l app=servicegraph -o jsonpath='{.items[0].metadata.name}') 8088:8088 &
```

Make sure you visit `/dotviz` on the server. Else you won't get the graph.

##