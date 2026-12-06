# Networking

## VPCs

Each of our VPCs will be its own network with a private and public subnet. Both private and public subnets can route traffic within each subnet. Private subnet will have a routing table to a NAT gateway while the public subnet will have a routing table to an Internet Gateway.

- NAT Gateway: allows for outbound-only internet access for resources that don't have a public IP
- Internet Gateway: allows for two-way internet access for resources that have a public IP

Each VPC will have its own CIDR block, such as:

- commercial-staging - `10.0.0.0/16`
- commercial-staging - `10.1.0.0/16`
- commercial-production - `10.2.0.0/16`
- govcloud-dev - `10.3.0.0/16`
- govcloud-staging - `10.4.0.0/16`
- govcloud-production - `10.5.0.0/16`

This allows us to distinguish between VPCs much easier and to connect VPCs together, or allow a VPN to route to multiple VPCs at a time. Every resource in a VPC will have an IP address in the VPC's CIDR block. VPC route tables will ensure dev, staging and production can't reach each other.

## Developer Access

Compute and data store resources belong in the VPC's private subnet. Each resource will have a private IP (starting with 10.x) that will not be advertised to the public internet. This means developers need to securely forward their traffic into the VPC. We can do this by having developers connect to a company VPN, that will route their traffic through the VPC when trying to talk to a private IP in the VPC, allowing them to access private resources. The VPC will have a private subnet router to handle these requests.

For example, developer on a work laptop sends packet to `10.0.1.1` which the VPN can route to the VPC's subnet router which will advertise `10.0.0.0/16`, allowing developer to reach the private resource.

## Private Connectivity

Pod traffic to AWS services stays private because each VPC has **VPC endpoints**: private entrances to those services inside our own network. Requests go straight from the pod to the service without passing through the internet.

## Cross Partition Communication

AWS has no built-in way to privately connect networks across the commercial and GovCloud partitions. The native tools for linking networks (VPC peering, Transit Gateway, PrivateLink) only work within a single partition. Instead, the GovCloud backend reaches the commercial backend over the public internet. This is the case when GovCloud backend needs commercial data and is cluster-to-cluster traffic.

1. **One narrow entry point.** Commercial exposes a separate public load balancer that serves only the few endpoints GovCloud needs.
2. **Both sides prove their identity (mutual TLS).** Normal HTTPS only proves who the server is. With mutual TLS, the GovCloud backend must also present a certificate issued by our own certificate authority in GovCloud (AWS Private Certificate Authority). Requests without one are rejected.
3. **Known addresses only.** Commercial only accepts traffic from a known set of GovCloud public IP addresses.
4. **One direction only.** GovCloud's outbound firewall only allows connections to that one commercial endpoint, and only GovCloud can start a connection. Commercial has no network path or credentials to call into GovCloud, so ITAR data cannot be pulled out.

Alternatives considered:

- **Site-to-Site VPN:** an encrypted tunnel between the two networks, so services talk to each other using private IP addresses as if they were on one network. Traffic still crosses the internet, but is encrypted at the network level. Trade-off: the two networks' IP address ranges must not overlap, and the tunnel is more infrastructure to run and monitor.
- **Direct Connect:** a dedicated physical connection leased through AWS that bypasses the public internet entirely. It is the most private option and has the most consistent latency, but costs more and takes weeks to set up. It is worth it at larger scale.
