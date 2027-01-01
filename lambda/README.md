# lambda-10x: Retriever image for AWS Lambda

Runs the Log10x Retriever on AWS Lambda. Deploy it with the [Terraform module](https://github.com/log-10x/terraform-aws-tenx-retriever-lambda), which explains how to copy the image into your own ECR.

## Tags

| Tag | Architectures | Runtime |
|-----|---------------|---------|
| `<version>-native` | x86_64 | Native binary. The module's default. |
| `<version>` | x86_64, arm64 | Java 21 |

Pull from `ghcr.io/log-10x/lambda-10x` or `docker.io/log10x/lambda-10x`:

```console
docker pull --platform linux/amd64 ghcr.io/log-10x/lambda-10x:<version>-native
```

## Licence

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

To use your own [licence](https://doc.log10x.com/manage/license/), set `TENX_LICENSE_KEY` on the function.
