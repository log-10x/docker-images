# pipeline-10x

Runs Log10x pipelines, including the compiler that builds symbol libraries from source code.

## Quick start

```console
docker run ghcr.io/log-10x/pipeline-10x:latest
```

For volumes, settings and examples, see the [Docker guide](https://doc.log10x.com/install/docker/).

To compile on a schedule in Kubernetes, use the [cron chart](https://github.com/log-10x/helm-charts/tree/main/charts/cron-10x).

## Licence

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

To use your own [licence](https://doc.log10x.com/manage/license/), pass it to the container:

```console
-e TENX_LICENSE_KEY="$(cat license.jwt)"
```
