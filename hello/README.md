# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/tjungbauer/hydrator-demo
# cd into the cloned directory
git checkout 1d7236e5dd541d01d937b823ec346a0bef2ebcbc
helm template hello-dev . --namespace hello-dev --values ./apps/hello/values-dev.yaml --include-crds
```
