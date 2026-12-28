# Running Quench on AWS, Azure and Google Cloud

**Where this stands:** the containers are tested end to end on a local machine. Each Terraform recipe passes `terraform validate` and its own tests against mock providers. None of them has been deployed to a live account yet, so expect some adjustment the first time.

The layout is the same in all three clouds. Control and runner use one image, pinned by digest. A setting picks the role, and the cloud enforces what each role may do.

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Control, exactly one | Fargate service | Container App | Cloud Run service |
| Runners | Fargate, 2 to 10 | Container App, 2 to 10 | Cloud Run, 1 to 10 |
| Scales on | CPU | requests in flight | requests in flight |
| Shared storage | EFS, encrypted | Azure Files | Cloud Storage bucket, versioned |
| Recorded runs, for control only | a folder of its own | a share of its own | a bucket of its own |
| Keys and tokens | Secrets Manager | Key Vault | Secret Manager |
| Identity | an IAM role per part | a managed identity per part | a service account per part |
| Entry | internal load balancer | internal ingress | internal ingress |
| Logs | CloudWatch | Log Analytics | Cloud Logging |

## The rules every recipe has to keep

The tests that come with each recipe fail if any of these stops being true.

- A runner mounts storage read only.
- A runner can't read the signing key.
- A runner can't reach the recorded runs.
- Control can't read the token for your tools.
- There is never more than one control.

The recipes also keep every endpoint on the private network, and every request needs a key.

## AWS

![Quench on AWS](diagrams/deploy-aws.svg)

Interactive version: [docs/interactive/deploy-aws.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/deploy-aws.html)

One internal load balancer takes all requests. Paths ending in `/run` go to the runners, and everything else goes to control. The file system refuses any mount without an IAM identity, and only control's role may write. Each role can mount only its own folder. During an update, the old control task stops before the new one starts, so two writers never overlap.

## Azure

![Quench on Azure](diagrams/deploy-azure.svg)

Interactive version: [docs/interactive/deploy-azure.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/deploy-azure.html)

The same Azure Files share is attached twice, once with write access for control and once read only for runners. Access to Key Vault is granted secret by secret. Container Apps mounts Azure Files with the storage account key, so that key ends up in the Terraform state. Keep the state encrypted and limit who can read it.

During an update, Azure may briefly run the old and new control side by side. Update control when no new runs are arriving.

## Google Cloud

![Quench on Google Cloud](diagrams/deploy-gcp.svg)

Interactive version: [docs/interactive/deploy-gcp.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/deploy-gcp.html)

Storage is a bucket mounted as a folder. Caching is turned off on the mount, because a cached listing could let a revoked workflow keep running. Runners send all their traffic through your VPC, so control sees them as internal callers.

Cloud Run can also overlap two instances for a moment during an update, so the same advice applies.

## What you bring

- A private network, and a container registry with the image
- Three secrets: the signing key, the runner's key for control and the token for your tools
- The list of callers with their rights, and the list of tools a program may call
- An endpoint for your tools that accepts `POST /<tool>` with `{"arguments": {...}}`
- An agent that exports its tool calls as OpenTelemetry spans, with arguments and results included
