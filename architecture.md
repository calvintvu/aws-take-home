# Architecture

## High Level

We will have multiple VPCs represent different environments. We will utilize AWS services to separate stateless app code from stateful app data.

## Compliance Boundary & Environments

The isolation boundary is the AWS account rather than the VPC. Commercial (`aws`) and GovCloud (`aws-us-gov`) are separate AWS partitions with separate IAM, so each partition gets its own AWS Organization, and IAM roles cannot be trusted across partitions.

Both Organizations use the same account layout:

Commercial Org (`aws`)

- management
- security
- shared services
- networking
- dev / staging / production

GovCloud Org (`aws-us-gov`)

- management
- security
- shared services
- networking
- dev / staging / production

This gives 6 VPCs that holds all of that environment's resources (e.g. dev, staging, and production each get their own clusters and database instances):

- `commercial-dev`
- `commercial-staging`
- `commercial-production`
- `govcloud-dev`
- `govcloud-staging`
- `govcloud-production`

Nothing is reachable across accounts unless explicitly connected, and network rules control traffic into and out of each VPC.

What lives where:

- **Commercial** stores and processes commercial data only. ITAR data never enters a commercial account.
- **GovCloud** stores all ITAR-controlled data and runs every service that processes it. It may also process commercial data pulled from commercial (see Cross-Partition Data Flow), but commercial data's system of record stays in commercial.

## Services/Components

- `VPC` - define our virtual private clouds
- `EKS` - compute
- `S3`/`RDS`/`Elasticache` - for stateful data store (blob storage, relational database, cache)
- `ECR` - storing application images
  - ECR can't replicate images across partitions, so built images are pushed to both AWS partitions (`aws` and `aws-us-gov`)
- `Secrets Manager` - securely store application secrets
- `Route 53` - DNS

## Cross-Partition Data Flow

Two rules govern all traffic:

1. ITAR data flows only from GovCloud to an authorized user's browser and must never enter commercial infrastructure
2. Commercial data is allowed to flow from commercial into GovCloud

A frontend hosted in either commercial or GovCloud can make a request to backends hosted in either commercial or GovCloud. Commercial backend serves commercial data and GovCloud backend serves ITAR data. When a frontend makes a request to the GovCloud backend, the backend will check if the user making the request is authorized to perform the action. In this request path, there will not be any joining of commercial or ITAR data.

When a feature needs commercial and ITAR data combined server-side, the GovCloud backend will pull the commercial data and join inside GovCloud partition. Commercial backends never call GovCloud backends.

## Observability

Enable CloudWatch to collect metrics, generally for measuring resource usage and/or performance. Tune data retention policy to balance cost and kept data.

## Deployment Model

- Use Infrastructure as Code to version control cloud infrastructure setup and maintain a source of truth
- Deploy on Kubernetes (`EKS`)
- Use GitOps for deployment process:
  - On each PR merge, Github runners build app images and push to `ECR`
  - Automated PRs can commit latest image tags to repo
  - Use ArgoCD to automatically sync cluster state using the latest image tags from repo's latest `main`

## Reliability & Scalability

- Enable backups/snapshots for data (`RDS`)
- Enable replicas for `RDS` and/or `Elasticache`
- Multiple availability zones for `EKS` nodes and `RDS` replicas for failover
- Can consider autoscaling workloads in Kubernetes with Horizontal Pod Autoscaler (`HPA`), or Event Driven Autoscaler (`KEDA`)
- Maintain a Pod Disruption Budget (`PDB`) such that there are always healthy pods serving traffic
