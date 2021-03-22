Kubernetes Deployment
======================================

Kubernetes cluster
------------------------------

The TIM is deployed at the NCSA Test Stand (NTS). Access to NTS requires use of the NCSAnet VPN. Then, an SSH tunnel should be established using
```
ssh -L 127.0.0.1:6443:141.142.238.20:6443 lsst-login
```
Create a kubeconfig `$HOME/.kube/config.ncsa-test-stand.proxy` as shown below, where the `insecure-skip-tls-verify: true` is necessary due to the SSH tunnel.
```
apiVersion: v1
clusters:
- cluster:
    insecure-skip-tls-verify: true
    server: https://127.0.0.1:6443
  name: lsst-test-stand
contexts:
- context:
    cluster: lsst-test-stand
    user: username
  name: cluster-admin@lsst-test-stand
current-context: cluster-admin@lsst-test-stand
kind: Config
preferences: {}
users:
- name: username
  user:
    client-certificate-data: REDACTED
    client-key-data: REDACTED
```

Activate the kubeconfig prior to executing `helm` or `kubectl` with:
``` 
export KUBECONFIG="$HOME/.kube/config.ncsa-test-stand.proxy"
```

Deployment method
------------------------------

The deployment is packaged as a Helm chart and is installed using `helm install` and `kubectl` (see Secrets below).

Secrets
----------------------

Secrets are manually generated until something like Vault is available. See `secrets.sample` for details.

Persistent volumes
----------------------

There is a problem with persistent volumes on the NCSA Integration cluster that prevents PVCs from rebinding to PVs. If you use the Retain reclaim policy, a new PVC (that can be created when Helm uninstalls and reinstalls a chart, for example) cannot bind to the PV. If you set the Delete or Recycle policy, the files stored in the PV are deleted when the PVC is deleted. For this reason, PVs are created completely by the Kubernetes cluster admin, and the app PVCs are manually created using 
```
kubectl apply -n lsst-dm -f charts/transfer-ingest-monitor/persistence.yaml 
```
and are then left untouched unless necessary, because the cluster admin must then recreate the PVs manually.