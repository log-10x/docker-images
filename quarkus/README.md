# quarkus-10x: the Retriever image

Runs the Log10x Retriever on Kubernetes: it indexes, queries and streams logs kept in object storage.

## Quick start

Deploy it with the [Retriever chart](https://github.com/log-10x/helm-charts/tree/main/charts/retriever).

To run the image alone:

```console
docker run ghcr.io/log-10x/quarkus-10x:latest
```

For volumes, settings and examples, see the [Docker guide](https://doc.log10x.com/install/docker/).

## Licence

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

To use your own [licence](https://doc.log10x.com/manage/license/), pass it to the container:

```console
-e TENX_LICENSE_KEY="$(cat license.jwt)"
```
