# Node Autoscaling

**Experimental** - VM workers only. Behavior and settings may change between releases.

## How it works

HarborMaster represents each node as a pinned **placeholder Pod** in a
dedicated namespace of the target cluster. Every tick the autoscaler reads:

- **unschedulable demand** - pending Pods the cluster cannot place,
- **node pressure** - memory/disk pressure conditions,
- **sustained CPU/memory utilization** across workers,

and then scales up (reusing the normal Add Node job: drydock VM → disk
prep → kubeadm join) or scales down (drain → remove the last VM worker).

## Enabling it

1. Open the cluster → **Settings** → **Node Autoscaler** (or enable it while creating a cluster).
2. Check **Enable node autoscaling for this cluster**.
3. Set bounds and behavior:
   - **Minimum / maximum workers** (0 = unlimited max)
   - **Allow scale-down of idle workers**
   - **Pending threshold (min)** - how long demand must persist
   - **Scale cooldown (min)**
   - **Scale-up / scale-down utilization (%)**
4. Save. Global defaults live in Settings → Node Autoscaling.

Prerequisites: a drydock that can create the workers, working SSH
credentials, and the cluster deployed.

## Verifying

- The placeholder namespace and one placeholder Pod per worker should exist
  in the target cluster:

  ```bash
  kubectl -n harbor-autoscaler get pods -o wide
  kubectl get nodes
  ```

- Scale events appear in job history as `scale` jobs.
- There is one action per tick - a busy tick doesn't snowball.

## Troubleshooting

- **Namespace created but no placeholder Pods**: the reconciler only runs for
  clusters it can reach (kubeconfig valid, apiserver up) and with the
  autoscaler enabled; check the cluster is *ready* and the kubeconfig
  works with `kubectl --kubeconfig ... get nodes`.
- **No new nodes despite load**: raise the pending threshold check - a
  scale-up needs *unschedulable* demand (pending Pods) or sustained
  utilization above the scale-up %, and it respects the cooldown and max
  workers.
- **Nodes not removed**: scale-down requires the flag, is disabled under
  pressure, and waits for the cooldown.
- Bare-metal hosts are fixed capacity: never autoscaled, only manual inventory.
