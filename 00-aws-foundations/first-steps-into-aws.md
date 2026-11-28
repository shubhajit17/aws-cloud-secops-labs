# Field Log 01: Back in the Cockpit (`First Steps Into AWS`)

- **Track:** Defending AWS — Section 1 (Welcome to AWS)
- **Sandbox Account:** `LabRoom` (`us-east-1`)
- **Tools:** AWS Management Console, AWS CloudShell, AWS CLI
- **Date:** 2026-11-28

## The Story
After a long stretch away from the AWS Console, stepping back into **LabRoom** felt like sitting in a familiar cockpit after months off the flight deck. The switches were all where I remembered them—the global search bar, the Services menu, the CloudShell trigger, and the region selector tucked into the top corner—but before flipping any real levers, the first rule of cloud operations is simple: **confirm your region, your credentials, and your identity.**

The sandbox spun up cleanly in `us-east-1` (`No allocation` → `Provisioning` → `Ready`), providing a ~2-hour runtime window (with a one-time 1-hour `Extend` option). Checking the region selector first avoids the classic trap of hunting for "missing" resources in the wrong AWS region.

Opening **CloudShell** gave me an authenticated browser terminal immediately without extra local setup. Running `aws sts get-caller-identity` served as a cloud `whoami`, returning the active `Account`, `Arn`, and `UserId`. Switching over to the AttackBox CLI (`aws configure`), I wired up `~/.aws/credentials` and `~/.aws/config` and verified how AWS resolves overlapping credential sources—essential knowledge when troubleshooting stale tokens or unexpected permission errors.

With identity confirmed, the CLI rhythm (`aws <service> <operation> [--parameters] [--region] [--output]`) came right back. Quick read-only recon mapped available regions (`ap-south-1`, `us-east-1`), existing IAM groups (`AWS101`, `LabReadOnly`), and the `firststeps` S3 bucket prefix—relying on `aws <service> help` rather than guesswork before hitting **Terminate Environment** to close the session cleanly.

## Technical Takeaways & Commands

### 1. Identity, Region & Profile Verification
```bash
# Cloud whoami — returns Account, Arn, and UserId
aws sts get-caller-identity

# Inspect active credential sources and default region
aws configure list
echo $AWS_DEFAULT_REGION
aws ec2 describe-availability-zones --output text --query 'AvailabilityZones[0].[RegionName]'

