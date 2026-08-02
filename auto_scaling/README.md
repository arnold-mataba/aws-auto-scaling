# Auto-Scaling Web Tier

ALB + EC2 Auto Scaling web tier, private compute, single public endpoint,
defined as CloudFormation nested stacks.

## Architecture

```
                          Internet
                             │
                     ┌───────┴────────┐
                     │ Internet Gateway│
                     └───────┬────────┘
        ┌────────────────────┴────────────────────┐
        │           Public Subnets (2 AZs)          │
        │              ┌──────────────┐             │
        │              │      ALB     │             │
        │              └──────┬───────┘             │
        └─────────────────────┼───────────────────────┘
                    │ port 80 only    (Regional NAT Gateway is a VPC-level
                    │                  resource - no subnet of its own;
                    │                  see "Regional NAT Gateway" below)
        ┌───────────┴───────────────────────────────────┐
        │          Private Subnets (2 AZs)              │
        │   ┌─────────────┐        ┌─────────────┐      │
        │   │  EC2 (ASG)  │        │  EC2 (ASG)  │  ...  │  min 1 / desired 1 / max 4
        │   └─────────────┘        └─────────────┘      │
        └────────────────────────────────────────────────┘
```

Stack composition (nested, via `AWS::CloudFormation::Stack`):

```
templates/root.yaml
├── network.yaml   VPC, IGW, subnets, NAT Gateway, route tables
├── alb.yaml       ALB, security group, target group, listener
├── compute.yaml   Instance security group, IAM role, Launch Template
└── scaling.yaml   Auto Scaling Group, CloudWatch alarms, scaling policies
```

Dependency order (root wires this via `!GetAtt` on nested stack outputs):
`network → alb → compute → scaling`.

## Design decisions and why

### Private compute, public ALB only
No EC2 instance has a route to or from the internet directly. The ALB in the
public subnets is the *only* internet-facing resource, which collapses the
attack surface to one thing that can be protected with security groups,
access logs, and (optionally) WAF — instead of N instances each being a
potential entry point. This is what satisfies "backend servers must not be
directly exposed to the public internet" and "no direct inbound access to
servers."

### No SSH, ever — SSM Session Manager instead
The instance security group (`compute.yaml`) has no port 22 ingress rule at
all, not "restricted to a bastion IP." A bastion host would itself be an
open inbound port, which contradicts the requirement. Instead, the instance
IAM role carries `AmazonSSMManagedInstanceCore`, so operational access (if
ever needed) goes through SSM Session Manager: no open inbound port, access
governed by IAM, every session logged to CloudTrail. This rides outbound
over the NAT Gateway that already exists for package installs, so it needed
no extra networking.

### Regional NAT Gateway — not a tradeoff, a genuinely better default
The lab spec calls for "a Regional NAT Gateway" literally: `AWS::EC2::NatGateway`
supports an `AvailabilityMode` property (`regional | zonal`, added by AWS in
November 2025). A **regional** NAT gateway is a single VPC-level resource —
no `SubnetId`, no public subnet of its own, no `AllocationId` to manage, since
AWS automatically allocates and manages its own Elastic IPs per AZ. It
detects active ENIs and automatically expands/contracts its presence across
whichever AZs currently have a workload.

This is *not* the cost/HA tradeoff a traditional single **zonal** NAT gateway
would be (one gateway pinned to one AZ's public subnet, creating a blast
radius if that AZ has an outage). A regional gateway gives multi-AZ high
availability from a single resource by design — there's no availability
being traded away for cost here, which is why `network.yaml` needs no
`AWS::EC2::EIP` or subnet placement for it at all, just `VpcId` and
`AvailabilityMode: regional`.

One operational nuance worth knowing for the live demo, not a design flaw:
when a workload first appears in a previously-empty AZ (e.g. a scale-out
event lands an instance in `PrivateSubnet2` for the first time), it can
take AWS up to 60 minutes to finish optimizing the gateway's zonal affinity
into that AZ. Outbound internet access still works immediately in the
meantime — traffic is simply routed cross-AZ through the gateway's existing
presence — so this affects latency/IP-affinity, not NAT availability. The
one real limitation of regional mode is that it doesn't support private NAT
(`ConnectivityType: private`), which this design doesn't need.

### Simple Scaling (CloudWatch Alarm + Policy), not Target Tracking
Two ways to drive ASG capacity off CPU:
- **Target Tracking** (`TargetValue: 30`) — tell ASG "keep average CPU near
  30% by any means," which manages scale-out *and* scale-in via a pair of
  hidden CloudWatch alarms it creates for you.
- **Simple/Step Scaling** — you build the CloudWatch Alarm and Scaling
  Policy explicitly and wire them together yourself.

The requirement is phrased as an explicit trigger — *"scale-out when
average CPU utilization exceeds 30%"* — which is the Simple Scaling shape,
not Target Tracking's implicit one. It's also more demonstrable: during the
live review you can point at `ScaleOutAlarm` in the CloudWatch console and
say "this is what fired," rather than the mechanism being opaque inside a
managed policy.

30% is a deliberately low threshold for a *lab* — real production tuning
would more typically sit at 60–75% CPU. It's set low here so a scale-out
event can be triggered on demand with a short `stress` run instead of a
full load-testing tool.

### Scale-in threshold is 20%, not 30% — avoiding oscillation
Using the *same* threshold for scale-out and scale-in creates flapping:
adding an instance at 31% CPU immediately drops the group average below
31%, which would trigger an immediate scale-in, re-concentrating load and
pushing CPU back over 30% — repeating indefinitely. `scaling.yaml` avoids
this with three layers of defense, all standard AWS guidance for this exact
failure mode:
1. **Threshold gap (hysteresis)**: scale-out at >30%, scale-in at <20% —
   a 20–30% dead zone where capacity holds steady.
2. **Sustained-breach requirement**: 3 consecutive 60-second evaluation
   periods before either alarm fires, not a single datapoint.
3. **Cooldown**: 300 seconds after any scaling activity before another
   scaling action is considered, giving the fleet time to stabilize and
   CloudWatch time to reflect the new average.

### Per-instance identity in the response body
Each instance's User Data script (`compute.yaml`) queries its own instance
metadata (IMDSv2, token-based) for its instance ID and AZ, and writes them
into `index.html`. Refreshing the ALB DNS name repeatedly shows the served
instance ID changing — this is the mechanism for demonstrating "requests
served by different instances" and for visibly spotting a new instance
appear in rotation after a scale-out event.

### IMDSv2 enforced (`HttpTokens: required`)
Defense-in-depth against SSRF-style credential theft from instance
metadata, independent of whether the app has a known SSRF issue today.

### AMI resolved via SSM parameter, not hardcoded
`compute.yaml` resolves the Amazon Linux 2023 AMI through the public SSM
parameter `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`
at deploy time, so the template doesn't go stale as new AMIs are released.

### ELB health checks on the ASG, not just EC2 status checks
`HealthCheckType: ELB` means an instance that boots but fails the ALB's
HTTP health check (e.g. Apache didn't start) gets replaced automatically,
rather than sitting "healthy" at the EC2 level while serving nothing.

## Nested stacks + CloudFormation Git Sync: the gap, and how this repo handles it

The lab requires both "true" nested stacks (`AWS::CloudFormation::Stack`
with `TemplateURL`) and deployment via CloudFormation Git Sync. These two
don't compose for free:

- Git Sync natively watches exactly **two files**: one CloudFormation
  template and one stack deployment file (parameters/tags). It has no
  built-in step that walks a repo folder, uploads nested child templates to
  S3, and rewrites `TemplateURL`s — that's what `aws cloudformation
  package` does, and Git Sync doesn't run it.
- `TemplateURL` on a nested stack **must** already be an S3 URL — there is
  no "local repo path" concept for nested templates.
- Even if the child templates lived in S3 out-of-band, Git Sync only
  reacts to changes in the root template or deployment file — editing
  `compute.yaml` alone wouldn't trigger anything, since Git Sync isn't
  watching that file.

**How this is resolved here**: `templates/root.yaml` references its
children with plain local relative paths (`./network.yaml`, etc.), exactly
as authored. Deployment is two raw AWS CLI commands, run directly (see
"Deploying" below) — `aws cloudformation package`, which uploads the four
child templates to an S3 bucket and produces `packaged.yaml` with the
`TemplateURL`s rewritten to the resulting S3 locations, then
`aws cloudformation deploy` against that packaged template. This is the
primary, demonstrated deployment path for this lab: repeatable on demand
from the templates in this repo, which satisfies "repeatability through
automated infrastructure provisioning" without depending on a Git Sync
behavior that doesn't actually cover nested-stack content changes.

Git Sync can still optionally be layered on top by pointing it at
`packaged.yaml` in a dedicated branch/commit if you want auto-deploy on
push for the *root* stack shape — just be aware it won't pick up edits to
the nested child templates on its own; those still need a fresh `package`
run to regenerate `packaged.yaml` first.

## Running the demo: deploy → demonstrate → tear down

Set these once per session (adjust to your setup):

```bash
PROFILE=arnold
REGION=us-east-1
BUCKET=arnold-bucket-test
STACK=web-tier-autoscaling
```

### 1. Deploy

```bash
aws cloudformation package \
  --template-file templates/root.yaml \
  --s3-bucket "$BUCKET" \
  --output-template-file packaged.yaml \
  --region "$REGION" --profile "$PROFILE"

aws cloudformation deploy \
  --template-file packaged.yaml \
  --stack-name "$STACK" \
  --capabilities CAPABILITY_NAMED_IAM \
  --region "$REGION" --profile "$PROFILE"
```

`packaged.yaml` is a generated build artifact (not hand-edited or committed)
— re-run `package` any time a template under `templates/` changes, before
re-running `deploy`.

Capture the outputs into variables so the rest of this runbook doesn't rely
on hardcoded, run-specific resource names:

```bash
ALB_DNS=$(aws cloudformation describe-stacks --stack-name "$STACK" \
  --region "$REGION" --profile "$PROFILE" \
  --query "Stacks[0].Outputs[?OutputKey=='AlbDnsName'].OutputValue" --output text)

ASG_NAME=$(aws cloudformation describe-stacks --stack-name "$STACK" \
  --region "$REGION" --profile "$PROFILE" \
  --query "Stacks[0].Outputs[?OutputKey=='AutoScalingGroupName'].OutputValue" --output text)

echo "$ALB_DNS" "$ASG_NAME"
```

### 2. Demonstrate

**Access via the single public endpoint:**
```bash
curl "http://$ALB_DNS"
```

**Requests served by different instances / round-robin** (only one ID until
scale-out, below):
```bash
for i in $(seq 1 10); do curl -s "http://$ALB_DNS" | grep instance; done
```

**Trigger scale-out** — SSM onto an existing instance (no SSH) and stress its CPU:
```bash
INSTANCE_ID=$(aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names "$ASG_NAME" --region "$REGION" --profile "$PROFILE" \
  --query "AutoScalingGroups[0].Instances[0].InstanceId" --output text)

aws ssm start-session --target "$INSTANCE_ID" --region "$REGION" --profile "$PROFILE"
# inside the session:
stress --cpu 2 --timeout 400
```

**Watch it happen**, from a second terminal:
```bash
# Alarm state (INSUFFICIENT_DATA -> OK -> ALARM)
aws cloudwatch describe-alarms --region "$REGION" --profile "$PROFILE" \
  --query "MetricAlarms[?Dimensions[?Value=='$ASG_NAME']].[AlarmName,StateValue,StateReason]" \
  --output table

# Scaling activity (the actual launch)
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name "$ASG_NAME" --region "$REGION" --profile "$PROFILE" \
  --max-items 5 --output table

# Current instances (new one should turn InService/Healthy)
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names "$ASG_NAME" --region "$REGION" --profile "$PROFILE" \
  --query "AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,LifecycleState]" \
  --output table
```

**New instance joining the target group automatically** — re-run the curl
loop from above; a second instance ID now appears in rotation with no
manual registration step.

**Scale-in (extra credit)** — once `stress` ends and average CPU stays below
20% for 3 evaluation periods (plus the 300s cooldown), re-run the instances
query above; it settles back to one instance.

### 3. Tear down

```bash
aws cloudformation delete-stack --stack-name "$STACK" --region "$REGION" --profile "$PROFILE"

aws cloudformation describe-stacks --stack-name "$STACK" --region "$REGION" --profile "$PROFILE"
# expect: "does not exist" once deletion completes
```

Deleting the root stack cascades through every nested stack in
dependency-safe order (ASG/instances → ALB → security groups/IAM role →
NAT Gateway/VPC), stopping all hourly charges. Fully reversible — re-running
step 1 recreates everything identically.
