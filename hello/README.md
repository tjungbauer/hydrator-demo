# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/tjungbauer/hydrator-demo
# cd into the cloned directory
git checkout 5ba8abd2227f40449488476b6070abb7875acfda
helm template hello-prod . --namespace hello-prod --values ./apps/hello/values-prod.yaml --include-crds
```
