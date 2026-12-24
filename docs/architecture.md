# Architecture and security design

## Requirements and constraints

| ID | Requirement |
| --- | --- |
| R1 | Workload has no public IPv4 address or unnecessary inbound rules. |
| R2 | Private subnet uses its own route table and a regional S3 gateway endpoint. |
| R3 | Workload authenticates using an IAM instance role, not stored access keys. |
| R4 | S3 public access is blocked; object privileges are scoped to test resources. |
| R5 | Infrastructure review and validation precede any deployment; no live data or resources are required for this design review. |

## Proposed layout

| Network component | Example |
| --- | --- |
| VPC IPv4 CIDR | 10.0.0.0/16 |
| Optional public subnet reserved for separate workloads | 10.0.1.0/24 |
| Private application subnet | 10.0.2.0/24 |
| Private route table | Local VPC route; S3 managed prefix-list route to gateway endpoint |
| EC2 | No public IP; scoped role; outbound HTTPS for S3 |
| S3 | Same AWS Region; non-public test bucket |

The optional public subnet is not necessary to this S3 path. The private subnet does not need a default route to an internet gateway or NAT device for regional S3 traffic.

## Request lifecycle

1. EC2 uses its private address and resolves the regional S3 endpoint.
2. The private subnet route table directs traffic matching S3's managed prefix list to its gateway endpoint.
3. EC2's IAM instance role supplies temporary credentials.
4. The endpoint policy, IAM permissions and applicable bucket policy determine whether the operation is authorized.
5. S3 returns the response along the permitted path.

The endpoint controls connectivity, not access by itself. IAM access and network access must both be reviewed.

## Security and operations

| Risk | Proposed control |
| --- | --- |
| Public bucket or object exposure | S3 Block Public Access and scoped policies |
| Excess permissions | Allow only required bucket/object actions; review endpoint policy |
| Long-lived access keys | EC2 instance profile; never commit credentials |
| Unnecessary network access | No inbound rules unless justified; restrict egress to required S3 HTTPS traffic |
| Policy lockout | Evaluate endpoint-only bucket conditions with a recovery/admin path before applying |
| Data exposure | Use synthetic test objects only |
| Unexpected cost | Avoid unnecessary NAT resources; review EC2, storage and request costs before provisioning |

## Infrastructure-as-code planning

A future Terraform lab could group resources into network, storage, identity and compute components. Use variables for Region and CIDR ranges, keep state and credentials out of version control, and review the plan before applying. No original infrastructure configuration or state files were supplied, so this repository does not represent a deployable Terraform module.

See [validation and troubleshooting](validation.md) for acceptance checks.
