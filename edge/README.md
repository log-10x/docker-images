# edge-10x

Runs the Log10x engine as a sidecar beside Fluentd, Fluent Bit or the OTel Collector. It is a native binary with fast startup and low memory use.

## Quick start

```console
docker run ghcr.io/log-10x/edge-10x:latest
```

- [Sidecar guide](https://doc.log10x.com/engine/launcher/sidecar/)
- [Docker guide](https://doc.log10x.com/install/docker/)
- On Kubernetes, use the [Helm charts](https://github.com/log-10x/helm-charts).

## Licence

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

To use your own [licence](https://doc.log10x.com/manage/license/), pass it to the container:

```console
-e TENX_LICENSE_KEY="$(cat license.jwt)"
```
