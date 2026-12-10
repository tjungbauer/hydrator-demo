# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/tjungbauer/hydrator-demo
# cd into the cloned directory
git checkout fbcbff7bd4c1e092b16ef41ddb30ad26d6387abd
helm template hello-dev . --namespace hello-dev --values ./apps/hello/values-dev.yaml --include-crds
```
