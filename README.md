# AWS Private Storage Access

**Cloud networking • AWS VPC • S3 gateway endpoint • IAM**

Cloud architecture case study for a private EC2 workload that needs controlled access to an S3 bucket without a public IP address or a NAT path for S3 traffic.

> **Project status:** Learning-project documentation and a proposed validation plan. Original Terraform files, deployment logs and live-account evidence are not available in this repository. No infrastructure was deployed for this portfolio update.

## Objective

Design a segmented AWS network with a private workload, a predictable route to regional S3, and permissions limited to the intended test objects.

## Architecture at a glance

```mermaid
flowchart LR
  subgraph VPC["VPC · 10.0.0.0/16"]
    direction TB
    subgraph PRIVATE["Private subnet · 10.0.2.0/24"]
      EC2["EC2 workload<br/>No public IP"]
    end
    RT["Private route table"]
    VPCE["S3 gateway endpoint"]
    EC2 -->|"HTTPS"| RT --> VPCE
  end
  IAM["IAM instance role"] -.-> EC2
  VPCE --> S3[("Private S3 bucket")]
```

## Design highlights

| Component | Responsibility |
| --- | --- |
| VPC and private subnet | Isolate the workload from direct public access |
| Private route table | Direct regional S3 traffic to the gateway endpoint |
| Gateway endpoint | Provide a private S3 access path |
| IAM instance role | Grant only required S3 operations |
| S3 bucket | Block public access and restrict object access |
| Security group | Permit required outbound HTTPS; no unnecessary inbound rules |

## Repository guide

| Document | Contents |
| --- | --- |
| [Architecture and security design](docs/architecture.md) | Network layout, design decisions and access controls |
| [Validation & troubleshooting](docs/validation.md) | Proposed positive/negative tests and evidence checklist |

## Learning outcomes

- Distinguish network reachability from IAM authorization.
- Explain how subnet route tables and regional S3 prefix lists work together.
- Plan least-privilege storage access and review infrastructure changes before deployment.
- Identify cost and public-exposure risks in a cloud design.

## References

- [AWS: S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [AWS: S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [AWS: VPC endpoint bucket policy considerations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies-vpc-endpoint.html)

Part of the [Udhaya Prasath N portfolio](https://github.com/Udhaya-XO).
