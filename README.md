# packaged-helm-example
Helm chart Example for packaged implementation

## Installation 

Just make sure you have set your `KUBECONFIG` environment variable, along with creating a sample namespace `packaged-test` on your cluster and run 
```sh
helm install tiny-app . --namespace packaged-test
```
