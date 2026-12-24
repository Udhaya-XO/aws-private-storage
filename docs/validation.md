# Proposed validation and troubleshooting

This is a **test plan**, not a record of executed AWS tests. Any future lab requires an authorized AWS sandbox, cost review and synthetic test data. No cloud resources were provisioned or tested during this portfolio update.

## Acceptance criteria

| ID | Check | Expected result | Evidence to collect |
| --- | --- | --- | --- |
| V01 | Verify private subnet and route-table association | Correct subnet and route table | Redacted subnet configuration |
| V02 | Inspect EC2 instance and security group | No public IP; no unnecessary ingress | Redacted instance/SG details |
| V03 | Inspect private route table | Regional S3 managed prefix-list route points to gateway endpoint | Route-table output |
| V04 | Read an allowed test object | Success with temporary role credentials | Sanitized response |
| V05 | Attempt to read an unrelated object or bucket | Access denied | Sanitized error |
| V06 | Verify bucket public access settings | Public access blocked | Redacted configuration |
| V07 | Review infrastructure plan | No unintended public exposure or unnecessary cost | Reviewed plan, if source becomes available |
| V08 | Check cleanup | Test resources removed and cost reviewed | Resource inventory |

**Current result:** All eight checks are proposed, pending an authorized lab or original evidence.

## Troubleshooting guide

| Symptom | First checks |
| --- | --- |
| S3 request times out | Confirm Region, route association, endpoint route, outbound HTTPS and network ACLs |
| Request returns AccessDenied | Review instance-role permissions, endpoint policy and bucket policy; evaluate explicit denies |
| Instance unexpectedly has a public IP | Review subnet assignment settings and instance launch options |
| Console access unexpectedly denied | Review endpoint-restricted bucket policies and recovery access |
| Cost accumulates after test | Identify active compute, storage or other billable resources and review cleanup |

## Evidence handling

Do not save real account IDs, credentials, private bucket names, Terraform state, or personally identifiable object data in a public portfolio. Use redacted screenshots and sanitized logs only. Describe a check as passed only when actual evidence is available.
