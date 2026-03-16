# CKA -- Quick SSH Lab: Check and Restart kubelet

## Objective

-   SSH into a worker node
-   Check kubelet service status
-   Restart kubelet if needed
-   Verify node recovery

------------------------------------------------------------------------

## 1. Verify Node Status (from control plane)

``` bash
kubectl get nodes
```

If you see:

node01 NotReady

The issue is likely on the worker node.

------------------------------------------------------------------------

## 2. SSH into the Worker Node

``` bash
ssh node01
```

------------------------------------------------------------------------

## 3. Check kubelet Status

``` bash
sudo systemctl status kubelet -n 20
```

Expected problematic state:

Active: inactive (dead)

This means kubelet is not running and the node cannot report status to
the control plane.

------------------------------------------------------------------------

## 4. Restart kubelet

``` bash
sudo systemctl restart kubelet
```

------------------------------------------------------------------------

## 5. Verify kubelet is Running

``` bash
systemctl status kubelet
```

Expected:

Active: active (running)

If it does not start, check logs:

``` bash
journalctl -u kubelet -xe
```

------------------------------------------------------------------------

## 6. Return to Control Plane

Exit the node:

``` bash
exit
```

Check node status again:

``` bash
kubectl get nodes
```

The node should transition from:

NotReady → Ready

------------------------------------------------------------------------

## Key Concepts

-   kubelet is the main node agent.
-   If kubelet stops, the node becomes NotReady.
-   Restarting the kubelet service usually restores node health.
-   Always verify recovery from the control plane.

------------------------------------------------------------------------

## Common Mistakes

-   Restarting the entire node unnecessarily
-   Forgetting sudo
-   Not verifying node status after restart
-   Not checking logs when restart fails

------------------------------------------------------------------------

## Exam Mental Flow

kubectl get nodes\
→ ssh node01\
→ systemctl status kubelet\
→ systemctl restart kubelet\
→ exit\
→ kubectl get nodes
