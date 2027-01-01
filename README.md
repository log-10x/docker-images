# Log10x Docker images

Docker images for [Log10x](https://www.log10x.com/?utm_source=github&utm_medium=readme&utm_campaign=docker-images&utm_content=hero), which shows what each log pattern costs and lowers the log bill.

```console
docker run ghcr.io/log-10x/edge-10x:latest
```

## Images

| Image | Use |
|-------|-----|
| [`edge-10x`](edge) | Runs beside Fluentd, Fluent Bit or the OTel Collector as a sidecar. |
| [`filebeat-10x`](fwd/filebeat) | Filebeat with the engine built in. Used by the [Filebeat chart](https://github.com/log-10x/elastic-helm-charts/tree/main/charts/filebeat). |
| [`pipeline-10x`](pipeline) | Runs Log10x pipelines, including the compiler. |
| [`compiler-10x`](compiler) | Builds symbol libraries from source code. Adds `git`, `helm` and podman to `pipeline-10x`. |
| [`quarkus-10x`](quarkus) | Runs the Retriever on Kubernetes. |
| [`lambda-10x`](lambda) | Runs the Retriever on AWS Lambda. |
| [`git-config-fetcher`](ext/git-config-fetcher) | Clones configuration and symbol repositories before a pod starts. |

Images are published to `ghcr.io/log-10x` and to `log10x` on Docker Hub. For volumes, settings and examples, see the [Docker guide](https://doc.log10x.com/install/docker/).

On Kubernetes, use the [Log10x Helm charts](https://github.com/log-10x/helm-charts).

## License

The Dockerfiles and build files are [MIT licensed](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

To use your own [licence](https://doc.log10x.com/manage/license/), pass it to the container:

```console
-e TENX_LICENSE_KEY="$(cat license.jwt)"
```
