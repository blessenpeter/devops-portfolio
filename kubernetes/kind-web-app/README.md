# Kubernetes: web app on a local kind cluster

A Deployment of nginx on a local Kubernetes cluster built with kind, with a ClusterIP Service in front of it. It shows what Kubernetes does for an application: it runs several copies, replaces a lost pod, scales, rolls out a new version without downtime, and gives the pods one stable name and address.

## What is here

| File | Purpose |
|---|---|
| `deployment.yaml` | Deployment `web`: 5 replicas of nginx 1.29, with CPU and memory requests and limits |
| `kind-multi.yaml` | kind configuration for a three-node cluster: one control-plane node and two worker nodes |
| `service.yaml` | Service `web`: type ClusterIP, port 80 to container port 80, selects the pods with the label `app: web` |

## Tools

- kind v0.33.0 (node image: Kubernetes v1.37.0)
- kubectl v1.37
- Docker Desktop

## Run it

```bash
kind create cluster --name lab
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods -o wide
```

For the three-node cluster (tests 5 to 7):

```bash
kind create cluster --name multi --config kind-multi.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get nodes
kubectl get pods -o wide
```

## What I tested

### 1. Self-healing

I deleted one pod. The Deployment's controller created a replacement within seconds, with a new name and a new IP. Output trimmed to the main columns:

```
$ kubectl delete pod web-6d8567df8-pz6vb
$ kubectl get pods -o wide
NAME                  READY   STATUS    AGE   IP
web-6d8567df8-bxzws   1/1     Running   48s   10.244.0.8
web-6d8567df8-xbfz2   1/1     Running   15m   10.244.0.7
web-6d8567df8-zzmtj   1/1     Running   15m   10.244.0.6
```

### 2. Scaling

I changed `replicas` from 3 to 5 in the manifest and applied it. Two pods were added, and the three existing pods were left untouched.

### 3. Rolling update

I changed the image from nginx 1.28 to nginx 1.29 and applied it. The pods were replaced in batches, so some were always running. The old ReplicaSet is kept at 0 pods so the change can be rolled back:

```
$ kubectl get replicasets
NAME            DESIRED   CURRENT   READY   AGE
web-6d8567df8   0         0         0       33m
web-c5748c689   5         5         5       4m44s
```

### 4. Resource requests and limits

Each container requests 50m CPU and 64Mi memory, and is limited to 200m CPU and 128Mi memory. The scheduler uses the requests to choose a node. The limits stop one container from starving the others on the same node.

### 5. Node failure on a three-node cluster

I stopped one worker node (`docker stop multi-worker2`) that held two of the five pods. The node was marked `NotReady` after about a minute. After the default five-minute toleration, the two pods were evicted and the ReplicaSet controller created two replacements on the remaining worker. Output trimmed to the main columns:

```
$ kubectl get nodes
NAME                  STATUS     ROLES           AGE   VERSION
multi-control-plane   Ready      control-plane   22h   v1.37.0
multi-worker          Ready      <none>          22h   v1.37.0
multi-worker2         NotReady   <none>          22h   v1.37.0
$ kubectl get pods -o wide
NAME                   READY   STATUS        AGE   IP           NODE
web-86964cc978-95tsn   1/1     Terminating   21h   10.244.1.2   multi-worker2
web-86964cc978-cz8b7   1/1     Terminating   21h   10.244.1.3   multi-worker2
web-86964cc978-ffvcc   1/1     Running       89s   10.244.2.5   multi-worker
web-86964cc978-lbjvg   1/1     Running       21h   10.244.2.3   multi-worker
web-86964cc978-mblhm   1/1     Running       89s   10.244.2.6   multi-worker
web-86964cc978-s6pqz   1/1     Running       21h   10.244.2.4   multi-worker
web-86964cc978-tmdv6   1/1     Running       21h   10.244.2.2   multi-worker
```

No application pod runs on the control-plane node, because it carries the taint `node-role.kubernetes.io/control-plane:NoSchedule`. When the node came back, the pods stayed where they were: Kubernetes does not rebalance running pods. A rolling restart spread them over both workers again.

### 6. Rollback

`kubectl rollout restart deployment/web` changed the pod template, so the Deployment created a new ReplicaSet and scaled the old one to 0:

```
$ kubectl get rs
NAME             DESIRED   CURRENT   READY   AGE
web-58cf85f98    5         5         5       19s
web-86964cc978   0         0         0       22h
```

`kubectl rollout undo deployment/web` scaled the old ReplicaSet back to 5. No third ReplicaSet was created:

```
$ kubectl get rs
NAME             DESIRED   CURRENT   READY   AGE
web-58cf85f98    0         0         0       3m30s
web-86964cc978   5         5         5       22h
```

In a team, a rollback is normally done by reverting the manifest in Git and applying it, so that the file stays the source of truth.

### 7. Service

`service.yaml` puts a ClusterIP Service named `web` in front of the five pods. The Service gets its own address from the Service range, separate from the node and pod addresses:

```
$ kubectl get services
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP   3d2h
web          ClusterIP   10.96.180.107   <none>        80/TCP    19s
```

The selector of the Service (`app: web`) matches the label on the pods, so the EndpointSlice controller lists the five pod addresses as the endpoints of the Service:

```
$ kubectl get endpointslices -l kubernetes.io/service-name=web
NAME        ADDRESSTYPE   PORTS   ENDPOINTS                                       AGE
web-fn4ng   IPv4          80      10.244.2.10,10.244.1.6,10.244.2.9 + 2 more...   17m
```

Another pod reaches the application by the name of the Service. CoreDNS resolves `web` to the Service address, and a kube-proxy rule forwards the request to one of the endpoints. Output trimmed:

```
$ kubectl run tmp --rm -i --restart=Never --image=busybox:1.36 -- wget -qO- http://web
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

I then deleted the pod with the address `10.244.2.10`. Within seconds the endpoints held the address of the replacement pod (`10.244.1.8`) instead, and the address of the Service had not changed:

```
$ kubectl delete pod web-86964cc978-4wkws
$ kubectl get endpointslices -l kubernetes.io/service-name=web -o jsonpath='{range .items[*].endpoints[*]}{.addresses[0]}{"\n"}{end}'
10.244.1.6
10.244.2.9
10.244.2.11
10.244.1.5
10.244.1.8
$ kubectl get service web
NAME   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.96.180.107   <none>        80/TCP    107m
```

A ClusterIP Service is reachable only from inside the cluster.

## Notes

- The manifest is the source of truth. Every change was made in the file and applied with `kubectl apply`.
- A pod's IP changes when the pod is replaced, so nothing should depend on a pod IP. Callers use the name of the Service instead.

## Clean up

```bash
kind delete cluster --name lab
kind delete cluster --name multi
```

## Next

- A CI check of the manifests in GitHub Actions
