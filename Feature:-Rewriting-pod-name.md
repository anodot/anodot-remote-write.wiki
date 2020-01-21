*Problem*

Kubernetes pods which are managed by Deployments and Replicasets has unique random names, each time pod is re-created - new random name is assigned to pod.

For example:
```bash
cloudwatch-exporter-945b6685d-hxfcz       1/1     Running   0  123d
elastic-exporter-6c476798f7-6xgls         1/1     Running   0  14d
```

Prometheus metrics for such pod will look like this:
```bash
container_memory_usage_bytes{job="kubelet",namespace="monitoring",node="cluster-node1",pod_name="elastic-exporter-6c476798f7-6xgls"}
container_memory_usage_bytes{job="kubelet",namespace="monitoring",node="cluster-node2",pod_name="cloudwatch-exporter-945b6685d-hxfcz"}
```

Random names are problematic as we sometimes required to maintain the history of a given ReplicaSets behaviour e.g. for detecting anomalies over time. Frequent changes may also cause metrics churn logic to be ineffective and may create too many temporary redundant metric instances.
In most cases, the random name is needed for the Pod's lifetime only for troubleshooting purposes. On all other cases, it is only required that Pod will have a unique global name no matter what it is. 
  


*Solution*

Each pods in deployment/replicaset/daemonset is assigned with unique label `anodot.com/podName=${deployment-name}-${ordinal}`, where ordinal is incrementally assigned to each pod.
When metrics arrives to anodot-prometheus-remote-write, original `pod` and `pod_name` is replaced with `anodot.com/podName` value.

anodot-prometheus-remote-write application, keeps track of all pods information (mapping between original pod name and pod name under `anodot.com/podName` label)
If there are no mapping information for given pod, **such metrics will not be sent** to Anodot.

Lets take a look at next example on how re-writing is done:

1.
```bash
kubectl get pods

NAME                                          READY   STATUS    RESTARTS   AGE
    cloudwatch-exporter-945b6685d-hxfcz       1/1     Running   0          124d
```
2.
```bash
kubectl describe pods cloudwatch-exporter-945b6685d-hxfcz
Name:           cloudwatch-exporter-945b6685d-hxfcz
Namespace:      monitoring
Labels:         anodot.com/podName=cloudwatch-exporter-0
                pod-template-hash=501622418
```
3.
Kubelet metrics scraped by Prometheus looks like this:
```bash
container_memory_usage_bytes{container_name="elastic-seporter",job="kubelet",namespace="monitoring",pod_name="cloudwatch-exporter-945b6685d-hxfcz"}
```
4. After anodot-prometheus-remote-write process this metrics, `pod_name` value will be changed to `cloudwatch-exporter-0` before sending metrics to Anodot system.


**Enabling feature**
1. Install anodot-pod-relabel helm chart by following steps here https://github.com/anodot/helm-charts/tree/master/charts/anodot-pod-relabel
2. set `K8S_RELABEL_SERVICE_URL` under `Values.configuration.env` in anodot-remote-write values.yaml and install application by following steps under [Installation](https://github.com/anodot/anodot-remote-write/wiki/Installation) page