# Kubernetes: the generator on GKE

Session 4. Cluster `freight` (zonal, europe-west3-a, 1 × e2-standard-4 node),
image `europe-west3-docker.pkg.dev/cc-praveen/freight/generator:v1`.

## `kubectl get pods -o wide`

```
NAME                        READY   STATUS    RESTARTS   AGE   IP            NODE                             NOMINATED NODE   READINESS GATES
generator-988c96bc8-fg9sr   1/1     Running   0          81s   10.104.0.19   gke-freight-main-c93b475c-bsqw   <none>           <none>
```

## `kubectl rollout history deployment/generator`

```
deployment.apps/generator 
REVISION  CHANGE-CAUSE
2         <none>
3         <none>

```

## What happened when I deleted the pod, and why

I deleted the running pod `generator-988c96bc8-kc64w`. Within about 13 seconds a new
pod with a different name, `generator-988c96bc8-phvlb`, was Running in its place,
although I never told Kubernetes to restart anything. The Deployment declares the
desired state, "one copy of this pod", and a controller keeps comparing it with the
actual state: after the delete there were zero copies, so it created a new one. This
loop of desired state against actual state is what makes Kubernetes self-healing.

Rollout: changing `MODE` to `air` and `RATE` to `"5"` in the file created revision 2.
`kubectl rollout undo` went back to the old settings in the cluster, but not in the
file, so I changed the file back too and applied it again.
