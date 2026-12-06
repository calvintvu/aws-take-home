# Tradeoffs and Decisions

## Assumptions

1. We want to minimize vendor lock-in. This means deliberately avoiding AWS-exclusive services such as Aurora or Fargate, and opt for more general managed services such as RDS, EKS, and EC2, such that we can easily port over apps and data relatively easier. We also want services with full feature parity in both Commercial and GovCloud AWS partitions.
2. Identity data (names, emails, login records) is not ITAR technical data, so a commercial identity vendor is acceptable.
3. US-person and export-license status is verified by a business process outside the platform and the platform enforces the result.
4. App code is stateless and all state lives in managed data stores.
5. The codebase is a monorepo.
6. We can use tools and services outside of AWS, such as a VPN provider like Tailscale.
7. We will manage two AWS partitions with mirroring setups, so cloud costs may be increased.

## Decisions

- We want to avoid AWS-exclusive services that are susceptible to vendor lock-in.
  - Avoid: ECS, Lambda, Amplify, etc.
  - Opt for: EC2 for VMs, EKS for managed Kubernetes, etc.
  - Even though something like AWS Aurora will make scaling easier since it's a natively distributed database, it will make migrating off those exclusive features difficult and aggresively scaling the app should not be a current priority.

- We will deploy applications on EKS for managed Kubernetes.
  - Alternative is to deploy on EC2 VMs, which means more ongoing operational overhead for deployments such as having VMs pull latest containers and restarting containers. Also, zero-downtime on deployments is not built-in and requires extra engineering time to build.
  - If 1-2 people are doing deploys, then more complex deployment processes are acceptable, but once a team scales and more people are doing deploys, we want a more automated and robust deployment procedure which Kubernetes can give us.
  - Requires more upfront engineering effort, but once set up, requires little ongoing maintenance.
  - Easy scaling and zero-downtime deploys with pod replica counts.

- No rolling our own authentication and authorization services.
  - Costs too much engineering time in terms of building, debugging, and maintaining, even with AI assistance.
  - A vendor will handle complexity for us and devs can focus on features.

- Use a secrets manager to handle storing app credentials. Hardcoded hostnames are ok to exist in repo.

- Developers will connect to a VPN to access private AWS resources.
  - Already common industry wide; many companies have devs connect to a company VPN.
  - More general purpose and can have applications outside of accessing AWS resources, such as accessing a internal website only reachable under VPN.
  - Alternatives include AWS SSM Session Manager and EC2 Bastion host in VPC.
    - EC2 bastion host is an extra server that requires operation overhead
    - AWS SSM Session Manager requires extra setup and is an AWS-specific access mechanism
    - (I'm also not really familiar with these 2)

- I'm unfamiliar with cross-partition communication for AWS, but the idea of connecting two partitions through the public internet makes sense in the context of machine-to-machine communication.
