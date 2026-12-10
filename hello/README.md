# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/tjungbauer/hydrator-demo
# cd into the cloned directory
git checkout fbcbff7bd4c1e092b16ef41ddb30ad26d6387abd
helm template hello-prod . --namespace hello-prod --values ./apps/hello/values-prod.yaml --include-crds
```
