# AWS for Cloud Engineering — The Complete Notebook

*A structured, professional reference covering everything a Cloud Engineer is expected to know: infrastructure, compute, networking, storage, databases, security, DevOps/IaC, containers, serverless, monitoring, cost management, and the Well-Architected Framework — with commands, examples, and hands-on practice built in.*

---

## How to use this notebook

This is organized like a full course, broken into modules. Each module has:
- **Concept** — what it is and why it exists
- **Core mechanics** — how it actually works under the hood
- **Hands-on** — CLI commands / config you can run yourself
- **Cloud Engineer must-knows** — the things that separate a real engineer from someone who's only clicked around the console
- **Common pitfalls** — mistakes that show up in interviews and in production incidents

Work through it top to bottom. Sections build on each other — networking (Module 4) is assumed knowledge by the time you hit containers and databases.

---

# MODULE 1 — Cloud Computing Foundations

### What "the cloud" actually is
AWS is Amazon renting out **compute, storage, networking, and managed software** from data centers it owns, billed on-demand instead of you buying and racking physical hardware. The core value propositions:
- **Elasticity** — scale resources up/down based on demand instead of provisioning for peak capacity year-round
- **CapEx → OpEx** — no upfront hardware purchase; you pay for what you use
- **Global reach** — deploy in Mumbai, Frankfurt, and São Paulo without building a data center in any of them
- **Managed services** — AWS operates the undifferentiated heavy lifting (patching a database engine, replicating storage) so you focus on your product

### Service models (know these cold — they come up in every interview)
| Model | You manage | AWS manages | Example |
|---|---|---|---|
| IaaS | OS, runtime, app, data | Physical hardware, virtualization, network | EC2, VPC |
| PaaS | App code, data | OS, runtime, scaling infra | Elastic Beanstalk, RDS |
| SaaS | Just your usage | Everything | Amazon Chime, WorkMail |
| FaaS (Serverless) | Function code only | Everything else, including scaling | Lambda |

### The Shared Responsibility Model
This is the single most-tested security concept in AWS certifications and real audits.
- **AWS is responsible for security OF the cloud**: physical data centers, hardware, network infrastructure, hypervisor.
- **You are responsible for security IN the cloud**: IAM policies, data encryption, OS patching (on EC2), security group rules, application-level vulnerabilities.
- The split shifts depending on the service: for EC2 you patch the OS; for RDS AWS patches the DB engine; for Lambda you're only responsible for your code and IAM permissions.

---

# MODULE 2 — AWS Global Infrastructure

### The hierarchy
```
AWS Global Infrastructure
 └── Region (e.g. ap-south-1, Mumbai)
      └── Availability Zone (AZ) — e.g. ap-south-1a, ap-south-1b, ap-south-1c
           └── Data Center(s) — physically isolated buildings
```

- **Region**: a geographic area (e.g., `ap-south-1` = Mumbai, `us-east-1` = N. Virginia). Regions are fully isolated from each other — resources don't replicate across regions unless you explicitly configure it.
- **Availability Zone (AZ)**: one or more discrete data centers within a region, with independent power, cooling, and networking, connected to other AZs in the region via low-latency links. Always deploy across **at least 2 AZs** for high availability — this is the single most common Well-Architected finding.
- **Edge Locations**: smaller sites used by CloudFront (CDN) and Route 53 for caching content closer to users — there are 400+ globally, far more than regions.
- **Local Zones / Wavelength**: extensions of a region placed closer to large population centers or telco networks for ultra-low-latency use cases (gaming, AR/VR, 5G).

### Choosing a region — the 4 factors
1. **Latency** — pick the region closest to your users
2. **Compliance/data residency** — some data (e.g., government, finance) legally must stay in-country
3. **Service availability** — not every service launches in every region simultaneously
4. **Cost** — pricing varies by region (e.g., `us-east-1` is usually cheapest)

**Must-know**: `us-east-1` is special — it's AWS's oldest region, hosts some global service control planes (e.g., IAM, CloudFront edge config), and is usually the cheapest and first to get new features.

---

# MODULE 3 — Identity and Access Management (IAM)

IAM is the backbone of AWS security. Get this wrong and everything downstream is compromised.

### Core entities
- **Root user** — created with the account; has unrestricted access. **Never use this day-to-day.** Enable MFA on it, lock away the credentials, and use it only for account-level tasks (closing account, changing support plan).
- **IAM Users** — individual identities for people or applications (legacy pattern for apps — prefer roles now).
- **IAM Groups** — collections of users; attach policies to the group, not individual users.
- **IAM Roles** — a set of permissions that can be *assumed* temporarily by a user, service, or external identity. This is the modern, preferred way to grant access — no long-lived credentials.
- **IAM Policies** — JSON documents defining permissions (Allow/Deny on Actions against Resources, optionally with Conditions).

### Anatomy of a policy
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadOnMyBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-app-bucket",
        "arn:aws:s3:::my-app-bucket/*"
      ],
      "Condition": {
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    }
  ]
}
```

### Policy types
| Type | Purpose |
|---|---|
| Identity-based | Attached to a user/group/role |
| Resource-based | Attached to a resource (e.g., S3 bucket policy, Lambda resource policy) — allows cross-account access |
| Permissions boundary | A ceiling — max permissions an identity can ever have, even if other policies grant more |
| Service Control Policy (SCP) | Org-level guardrail in AWS Organizations — restricts what accounts *can* do, even for the root user of member accounts |

### Evaluation logic (critical, always asked in interviews)
1. Default = implicit **Deny**
2. Explicit **Deny** anywhere always wins, no exceptions
3. Explicit **Allow** overrides the implicit deny
4. Final decision = Deny unless there's an Allow and no Deny

### Best practices (write these into muscle memory)
- **Least privilege** — grant only what's needed, nothing more
- **Use roles, not long-lived access keys**, especially for EC2/Lambda/ECS (via Instance Profiles / Execution Roles)
- **Enable MFA** for all human users, especially privileged ones
- **Rotate access keys** if you must use them; better — eliminate them entirely with IAM Identity Center (SSO)
- **Use IAM Access Analyzer** to detect unintended public/cross-account access
- **Tag-based access control** for scaling permissions across many resources
- Never hardcode credentials in code — use roles or Secrets Manager/Parameter Store

### Hands-on
```bash
# Create a role that EC2 can assume
aws iam create-role --role-name EC2-S3-ReadOnly \
  --assume-role-policy-document file://trust-policy.json

# Attach a managed policy
aws iam attach-role-policy --role-name EC2-S3-ReadOnly \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create an instance profile and add the role
aws iam create-instance-profile --instance-profile-name EC2-S3-Profile
aws iam add-role-to-instance-profile \
  --instance-profile-name EC2-S3-Profile --role-name EC2-S3-ReadOnly
```

---

# MODULE 4 — Networking: VPC (the foundation everything else sits on)

If you only deeply master one AWS topic, make it this one. Nearly every architecture question comes back to VPC design.

### Core concepts
- **VPC (Virtual Private Cloud)**: your own logically isolated network within AWS, defined by a CIDR block (e.g., `10.0.0.0/16`).
- **Subnet**: a subdivision of the VPC's CIDR, tied to a single AZ.
  - **Public subnet**: has a route to an Internet Gateway
  - **Private subnet**: no direct route to the internet; outbound internet access (if needed) goes through a NAT Gateway
- **Route Table**: controls where traffic from a subnet is directed
- **Internet Gateway (IGW)**: allows a VPC to communicate with the internet — one per VPC
- **NAT Gateway**: allows instances in a private subnet to initiate outbound internet traffic (e.g., to download OS updates) without being reachable from the internet
- **Elastic IP**: a static, public IPv4 address you can attach/detach from resources

### Security layers (know the difference — classic interview trap)
| | Security Group | Network ACL (NACL) |
|---|---|---|
| Level | Instance (ENI) | Subnet |
| Rules | Allow only | Allow AND Deny |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must explicitly allow both directions) |
| Evaluation | All rules evaluated | Rules evaluated in order (lowest number first) |

### VPC connectivity patterns
- **VPC Peering** — direct 1:1 connection between two VPCs, non-transitive (A↔B and B↔C does *not* mean A↔C)
- **Transit Gateway** — hub-and-spoke model connecting many VPCs/on-prem networks; transitive routing; scales far better than peering
- **VPN (Site-to-Site)** — encrypted tunnel over the public internet between your data center and AWS
- **Direct Connect** — dedicated physical network connection from your data center to AWS, bypassing the public internet (lower latency, higher consistency, higher cost)
- **VPC Endpoints** — private connectivity to AWS services without traversing the internet
  - *Gateway endpoints*: S3 and DynamoDB only, free
  - *Interface endpoints (PrivateLink)*: most other services, billed hourly + per GB

### A production-grade 2-tier VPC layout
```
VPC: 10.0.0.0/16
├── AZ-a
│   ├── Public Subnet   10.0.1.0/24  → ALB, NAT Gateway
│   └── Private Subnet  10.0.11.0/24 → App servers / EKS nodes
├── AZ-b
│   ├── Public Subnet   10.0.2.0/24  → ALB, NAT Gateway
│   └── Private Subnet  10.0.12.0/24 → App servers / EKS nodes
└── Private DB Subnets (isolated, no NAT route) → RDS Multi-AZ
```

### Hands-on
```bash
aws ec2 create-vpc --cidr-block 10.0.0.0/16 --tag-specifications \
  'ResourceType=vpc,Tags=[{Key=Name,Value=prod-vpc}]'

aws ec2 create-subnet --vpc-id vpc-xxxx --cidr-block 10.0.1.0/24 \
  --availability-zone ap-south-1a

aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --vpc-id vpc-xxxx --internet-gateway-id igw-xxxx

aws ec2 create-nat-gateway --subnet-id subnet-xxxx --allocation-id eipalloc-xxxx
```

### Cloud Engineer must-knows
- Always design across **≥2 AZs**, minimum 3 for anything serious
- Private subnets for databases and app servers; only load balancers sit in public subnets
- NAT Gateways cost money per hour + per GB processed — a common surprise on the bill
- `/16` for the VPC, `/24` for subnets is a common, comfortable default (65k vs 256 IPs)

---

# MODULE 5 — Compute

## 5.1 EC2 (Elastic Compute Cloud)
Virtual machines. The most fundamental compute primitive.

**Instance type families** (memorize the letter meanings):
| Prefix | Optimized for | Example use |
|---|---|---|
| `t` | Burstable, general purpose | Dev/test, low-traffic web apps |
| `m` | Balanced compute/memory | General app servers |
| `c` | Compute-optimized | Batch processing, video encoding |
| `r` | Memory-optimized | In-memory caches, big databases |
| `i` | Storage-optimized (high IOPS local SSD) | NoSQL databases, data warehousing |
| `g`/`p` | GPU | ML training/inference, graphics |

**Pricing models:**
| Model | Discount | Use case |
|---|---|---|
| On-Demand | None (baseline) | Unpredictable, short-term workloads |
| Reserved Instance (1-3 yr) | Up to ~72% | Steady, predictable baseline load |
| Savings Plans | Up to ~72%, more flexible than RIs | Compute committed spend across EC2/Fargate/Lambda |
| Spot Instances | Up to ~90% | Fault-tolerant, interruptible workloads (batch, CI runners) |
| Dedicated Hosts | None (premium) | Compliance requiring physical isolation |

**Key EC2 concepts:**
- **AMI (Amazon Machine Image)** — the template (OS + software) an instance is launched from
- **EBS (Elastic Block Store)** — persistent block storage volumes attached to instances (survives instance termination if not set to delete-on-termination)
- **Instance Store** — ephemeral, physically-attached storage — wiped on stop/terminate
- **Security Groups** — instance-level firewall (see Module 4)
- **User Data** — bootstrap script run on first boot (great for automated setup)
- **Auto Scaling Group (ASG)** — automatically adds/removes instances based on demand (CPU, custom CloudWatch metrics, schedules)
- **Placement Groups** — Cluster (low latency), Spread (max isolation), Partition (large distributed systems like Kafka/Cassandra)

**Hands-on**
```bash
aws ec2 run-instances \
  --image-id ami-0abcd1234 \
  --instance-type t3.micro \
  --key-name my-key \
  --security-group-ids sg-xxxx \
  --subnet-id subnet-xxxx \
  --user-data file://bootstrap.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-01}]'
```

## 5.2 Lambda (Serverless Functions)
Run code without managing servers; billed per invocation + duration (ms-level granularity).

- **Trigger sources**: API Gateway, S3 events, DynamoDB Streams, EventBridge, SQS, SNS
- **Cold start**: the latency penalty of spinning up a new execution environment — mitigated with Provisioned Concurrency
- **Execution role**: an IAM role Lambda assumes — grants it permission to touch other AWS resources
- **Layers**: share code/dependencies across functions without bundling them each time
- **Limits to know**: 15-minute max execution time, 10GB max memory, 250MB deployment package (unzipped, or up to 10GB via container image)

```python
import json

def lambda_handler(event, context):
    name = event.get("queryStringParameters", {}).get("name", "world")
    return {
        "statusCode": 200,
        "body": json.dumps({"message": f"Hello, {name}!"})
    }
```

## 5.3 Containers on AWS
- **ECS (Elastic Container Service)** — AWS's own container orchestrator; simpler than Kubernetes
  - **Fargate launch type** — fully serverless, no EC2 to manage
  - **EC2 launch type** — you manage the underlying instances (cheaper at scale, more control)
- **EKS (Elastic Kubernetes Service)** — managed Kubernetes control plane; use when you need K8s portability or already run K8s elsewhere
- **ECR (Elastic Container Registry)** — private Docker image registry

**ECS core concepts**: Task Definition (blueprint, like a pod spec) → Task (running instance) → Service (keeps N tasks running, integrates with ALB and ASG) → Cluster (logical grouping)

```bash
aws ecs register-task-definition --cli-input-json file://task-def.json
aws ecs create-service --cluster my-cluster --service-name web-svc \
  --task-definition web-task:1 --desired-count 3 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxxx],securityGroups=[sg-xxxx],assignPublicIp=ENABLED}"
```

## 5.4 Choosing the right compute — decision framework
- Need full OS control / legacy software / GPU workloads → **EC2**
- Event-driven, short-lived, unpredictable traffic, want zero server management → **Lambda**
- Containerized microservices, want simplicity → **ECS/Fargate**
- Containerized microservices, need K8s ecosystem/portability → **EKS**
- Simple web app, don't want to think about infra at all → **Elastic Beanstalk** (PaaS wrapper around EC2/ASG/ELB) or **App Runner** (fully managed container deploy from source/image)

---

# MODULE 6 — Storage

## 6.1 S3 (Simple Storage Service)
Object storage — the backbone of most AWS architectures.

- **Bucket**: a globally-unique-named container for objects (key-value pairs)
- **Durability**: 11 nines (99.999999999%) — data is redundantly stored across ≥3 AZs
- **Consistency**: strong read-after-write consistency (for all operations, since Dec 2020)

**Storage classes (know cost vs. retrieval trade-off):**
| Class | Use case | Retrieval |
|---|---|---|
| Standard | Frequently accessed | Instant |
| Intelligent-Tiering | Unknown/changing access patterns | Instant, auto-moves between tiers |
| Standard-IA | Infrequent access, needs millisecond access | Instant, retrieval fee |
| One Zone-IA | Infrequent, non-critical, re-creatable | Instant, single AZ |
| Glacier Instant Retrieval | Archive, needs millisecond access | Instant |
| Glacier Flexible Retrieval | Archive | Minutes–hours |
| Glacier Deep Archive | Long-term compliance archive | Hours (cheapest tier) |

**Key features:**
- **Versioning** — keeps every version of an object; protects against accidental deletion/overwrite
- **Lifecycle policies** — automatically transition objects between storage classes or expire them
- **Bucket policies** — resource-based JSON policy controlling access
- **Block Public Access** — account/bucket-level setting; keep this ON unless you have a deliberate reason not to
- **Static website hosting** — serve HTML/JS/CSS directly from S3
- **Pre-signed URLs** — grant temporary, time-limited access to a private object without changing permissions
- **Server-side encryption**: SSE-S3 (AWS-managed keys), SSE-KMS (customer-managed keys via KMS, auditable), SSE-C (customer-provided keys)
- **S3 Event Notifications** — trigger Lambda/SQS/SNS on object create/delete

```bash
aws s3api create-bucket --bucket my-unique-bucket-name --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

aws s3api put-bucket-versioning --bucket my-unique-bucket-name \
  --versioning-configuration Status=Enabled

aws s3 cp ./file.txt s3://my-unique-bucket-name/uploads/file.txt

aws s3api put-bucket-lifecycle-configuration --bucket my-unique-bucket-name \
  --lifecycle-configuration file://lifecycle.json
```

## 6.2 EBS (Elastic Block Store)
Network-attached block storage for EC2, like a virtual hard drive.
| Type | Best for |
|---|---|
| gp3 | General purpose SSD — default choice today |
| io2 Block Express | High-performance databases needing max IOPS |
| st1 | Throughput-heavy, sequential (big data, logs) |
| sc1 | Cold, infrequent access, cheapest |

- Snapshots are incremental and stored in S3
- EBS volumes are AZ-locked — must snapshot and restore to move across AZs

## 6.3 EFS (Elastic File System)
Managed **NFS** — shared file storage that multiple EC2 instances / Lambda / containers can mount simultaneously. Scales automatically, unlike EBS. Use when you need a shared POSIX filesystem (e.g., WordPress uploads shared across web servers).

## 6.4 Storage decision framework
- Unstructured objects (images, backups, static assets, data lake) → **S3**
- Boot volume / database local disk for a single EC2 instance → **EBS**
- Shared file system across multiple compute instances → **EFS**
- Archival, rarely accessed, compliance retention → **S3 Glacier**

---

# MODULE 7 — Databases

## 7.1 RDS (Relational Database Service)
Managed relational databases: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and **Aurora** (AWS's own MySQL/Postgres-compatible engine, ~5x throughput of standard MySQL).

- **Multi-AZ**: synchronous standby replica in a different AZ for failover (high availability, not for read scaling)
- **Read Replicas**: asynchronous copies for scaling read traffic (can even be cross-region)
- **Automated backups & Point-in-Time Recovery**
- AWS handles patching, backups, failover — you don't get OS-level (SSH) access

## 7.2 DynamoDB
Fully managed, serverless **NoSQL** key-value/document database. Single-digit millisecond latency at any scale.
- **Partition key** (+ optional sort key) determines data distribution
- **Capacity modes**: On-Demand (pay per request) vs Provisioned (set RCU/WCU, cheaper at predictable scale)
- **Global Secondary Index (GSI)** / **Local Secondary Index (LSI)** — alternate query patterns
- **DynamoDB Streams** — change-data-capture feed, great for triggering Lambda on writes
- **Global Tables** — multi-region, active-active replication

## 7.3 Other databases worth knowing
| Service | Type |
|---|---|
| ElastiCache (Redis/Memcached) | In-memory cache — session storage, leaderboard, rate-limiting |
| Redshift | Data warehouse — petabyte-scale analytics (OLAP) |
| Neptune | Graph database |
| DocumentDB | MongoDB-compatible document store |
| Timestream | Time-series data (IoT, metrics) |
| QLDB | Immutable ledger database |

### RDS vs DynamoDB — the classic decision
- Relational data, complex joins/transactions, existing SQL-based app → **RDS**
- Massive scale, simple access patterns, need predictable low-latency at any traffic level → **DynamoDB**

```bash
aws rds create-db-instance \
  --db-instance-identifier prod-db \
  --db-instance-class db.t3.medium \
  --engine postgres \
  --master-username admin \
  --master-user-password '********' \
  --allocated-storage 20 \
  --multi-az \
  --vpc-security-group-ids sg-xxxx
```

---

# MODULE 8 — Networking & Content Delivery (beyond VPC)

## 8.1 Elastic Load Balancing (ELB)
| Type | Layer | Use case |
|---|---|---|
| Application Load Balancer (ALB) | L7 (HTTP/HTTPS) | Path/host-based routing, microservices, WebSockets |
| Network Load Balancer (NLB) | L4 (TCP/UDP) | Extreme performance, static IP, millions of req/sec |
| Gateway Load Balancer (GWLB) | L3 | Third-party security appliances (firewalls, IDS) |

## 8.2 Route 53
Managed DNS + domain registration.
- **Routing policies**: Simple, Weighted (canary/A-B testing), Latency-based, Failover, Geolocation, Geoproximity, Multi-value
- **Health Checks** — automatically fail over DNS to a healthy endpoint
- **Alias records** — like a CNAME but works at the zone apex and is free to query when pointing to AWS resources

## 8.3 CloudFront (CDN)
Caches content at 400+ edge locations worldwide, reducing latency and origin load.
- **Origin**: S3, ALB, EC2, or any custom HTTP origin
- **Origin Access Control (OAC)**: restricts S3 bucket access to only come via CloudFront, not directly
- Integrates with **AWS WAF** and **AWS Shield** for security at the edge

---

# MODULE 9 — Security & Compliance Services

| Service | What it does |
|---|---|
| **KMS (Key Management Service)** | Managed encryption keys; integrates with almost every AWS service for encryption at rest |
| **Secrets Manager** | Store & auto-rotate secrets (DB credentials, API keys) |
| **Systems Manager Parameter Store** | Cheaper alternative to Secrets Manager for config/secrets (no built-in rotation) |
| **WAF (Web Application Firewall)** | Filters HTTP traffic — blocks SQLi, XSS, rate-limits, geo-blocks |
| **Shield** | DDoS protection — Standard (free, automatic) / Advanced (paid, with 24/7 DRT support) |
| **GuardDuty** | ML-based threat detection across your account (unusual API calls, compromised credentials) |
| **Security Hub** | Aggregates findings from GuardDuty, Inspector, Config, etc. into one dashboard, mapped to compliance frameworks (CIS, PCI-DSS) |
| **Inspector** | Automated vulnerability scanning for EC2 and container images |
| **Macie** | ML-based discovery of sensitive data (PII) in S3 |
| **AWS Config** | Tracks resource configuration changes over time; enforces compliance rules |
| **CloudTrail** | Logs every API call made in your account — your audit trail, non-negotiable to enable |
| **Artifact** | On-demand access to AWS compliance reports (SOC, ISO, PCI) |

### Encryption — the two states you must always be able to explain
- **At rest**: data encrypted when stored (KMS-backed, S3 SSE, EBS encryption, RDS encryption)
- **In transit**: data encrypted while moving over the network (TLS/SSL — ACM issues free certs for this)

---

# MODULE 10 — Monitoring, Logging & Observability

## 10.1 CloudWatch
The central monitoring service.
- **Metrics** — numeric time-series data (CPUUtilization, RequestCount, custom metrics via PutMetricData)
- **Alarms** — trigger actions (SNS notification, Auto Scaling, Lambda) when a metric crosses a threshold
- **Logs** — centralized log aggregation (Log Groups → Log Streams); use **CloudWatch Logs Insights** to query them
- **Dashboards** — custom visualizations
- **Events / EventBridge** — react to state changes or run on a schedule (cron-like)

## 10.2 X-Ray
Distributed tracing — visualize the request path across microservices, spot bottlenecks and errors in a service graph.

## 10.3 CloudTrail (again, because it matters)
Every `CreateBucket`, `TerminateInstances`, `PutRolePolicy` — logged, with who/when/from-where. This is your forensic trail after any incident. Send logs to S3 + enable log file validation to detect tampering.

### The monitoring stack, end to end
```
Application → CloudWatch Logs (raw logs)
            → CloudWatch Metrics (numeric health)
            → CloudWatch Alarms (thresholds) → SNS (notify) / Auto Scaling (react)
            → X-Ray (trace across services)
CloudTrail → every API call, for audit/security
Config     → resource configuration compliance over time
```

---

# MODULE 11 — Infrastructure as Code (IaC) & DevOps

## 11.1 CloudFormation
AWS-native IaC — define infrastructure in YAML/JSON templates, deploy as "Stacks."
```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-app-assets
      VersioningConfiguration:
        Status: Enabled
```
- **Stack**: a deployed collection of resources from a template
- **Change Sets**: preview what will change before applying
- **Drift detection**: detect when someone manually changed a resource outside of CloudFormation

## 11.2 AWS CDK (Cloud Development Kit)
Define infrastructure using real programming languages (TypeScript, Python, Java) that compile down to CloudFormation. Preferred by teams who want type safety, loops, and abstraction instead of raw YAML.
```python
from aws_cdk import Stack, aws_s3 as s3
class MyStack(Stack):
    def __init__(self, scope, id):
        super().__init__(scope, id)
        s3.Bucket(self, "MyBucket", versioned=True)
```

## 11.3 Terraform (not AWS-native, but essential to know)
Multi-cloud IaC by HashiCorp — extremely common in real job postings alongside CloudFormation/CDK. Uses HCL, maintains state files, and is often the actual expectation in "AWS Cloud Engineer" job descriptions.

## 11.4 CI/CD on AWS
| Service | Role |
|---|---|
| CodeCommit | Git repo (largely superseded by GitHub/GitLab in practice) |
| CodeBuild | Compiles/tests code, produces artifacts |
| CodeDeploy | Automates deployment to EC2/ECS/Lambda |
| CodePipeline | Orchestrates the full release pipeline stage-by-stage |

A typical pipeline: **Source (GitHub) → Build (CodeBuild) → Test → Deploy (CodeDeploy to ECS) → Manual approval → Prod**

---

# MODULE 12 — Serverless & Application Integration

Decoupling services so they don't call each other directly and fail together is core to cloud-native design.

| Service | Pattern |
|---|---|
| **SQS (Simple Queue Service)** | Message queue — decouples producers/consumers, buffers load. Standard (at-least-once, best-effort order) vs FIFO (exactly-once, strict order) |
| **SNS (Simple Notification Service)** | Pub/Sub — one message fans out to many subscribers (email, SQS, Lambda, SMS) |
| **EventBridge** | Event bus — route events between AWS services, SaaS apps, and custom apps based on rules; the modern backbone for event-driven architecture |
| **Step Functions** | Orchestrate multi-step workflows (state machines) across Lambda, ECS, etc., with built-in retry/error handling |
| **API Gateway** | Front door for APIs — REST/HTTP/WebSocket APIs, throttling, auth, request validation, in front of Lambda/EC2/ECS |

### Classic serverless architecture
```
Client → API Gateway → Lambda → DynamoDB
                     ↘ SNS → Email/SMS
S3 Upload → S3 Event → Lambda (process) → SQS → Lambda (consumer) → RDS
```

---

# MODULE 13 — Cost Management

- **AWS Free Tier** — 12 months of limited free usage on many services, plus always-free tiers (e.g., Lambda 1M requests/month)
- **Cost Explorer** — visualize and analyze spend over time
- **AWS Budgets** — set spend/usage thresholds and get alerted before overages
- **Cost and Usage Report (CUR)** — the most granular billing data, exportable to S3/Athena for analysis
- **Trusted Advisor** — automated checks across cost, performance, security, fault tolerance
- **Tagging strategy** — tag everything (`Environment`, `Team`, `Project`, `CostCenter`) from day one; untagged resources are un-attributable spend, and this is the #1 real-world FinOps pain point
- **Savings Plans / Reserved Instances** for predictable workloads; **Spot** for flexible workloads

### Practical cost-control habits
- Set a **Budget alert** at 50%/80%/100% of expected monthly spend on every account
- Delete unattached EBS volumes and unused Elastic IPs (both silently cost money)
- Right-size instances using CloudWatch utilization data (Compute Optimizer automates this)
- Turn off non-prod environments outside business hours (scheduled Lambda + ASG scale-to-zero)

---

# MODULE 14 — The AWS Well-Architected Framework

The 6 pillars every architecture review is measured against — this is asked in almost every cloud engineering interview:

1. **Operational Excellence** — run and monitor systems, continuously improve processes (IaC, small reversible changes, runbooks)
2. **Security** — protect data, systems, and assets (least privilege, defense in depth, encrypt everywhere)
3. **Reliability** — recover from failure, meet demand (multi-AZ, auto-scaling, backups, chaos testing)
4. **Performance Efficiency** — use resources efficiently, adapt to changing requirements (right instance types, caching, serverless where possible)
5. **Cost Optimization** — avoid unnecessary spend (right-sizing, Spot, Savings Plans, turn off idle resources)
6. **Sustainability** — minimize environmental impact (efficient resource usage, managed services over self-managed)

---

# MODULE 15 — Reference Architecture: putting it all together

A realistic production-grade 3-tier web app on AWS:

```
                          Route 53 (DNS)
                                │
                          CloudFront (CDN) ── WAF (filters malicious traffic)
                                │
                    ┌───────────────────────┐
                    │   Application Load     │
                    │   Balancer (public)    │
                    └───────────────────────┘
                     │AZ-a           │AZ-b
              ┌──────────────┐┌──────────────┐
              │ ECS/EKS tasks ││ ECS/EKS tasks │  (private subnets, Auto Scaling)
              └──────────────┘└──────────────┘
                     │                │
              ┌──────────────────────────────┐
              │   RDS Aurora (Multi-AZ)        │  (private, isolated subnet)
              │   + ElastiCache (Redis)        │
              └──────────────────────────────┘

  S3 (static assets, backups)   ──  CloudWatch + X-Ray (observability)
  Secrets Manager (DB creds)    ──  CloudTrail + Config (audit/compliance)
  IAM roles per service         ──  KMS (encryption everywhere)
  CodePipeline (CI/CD)          ──  CloudFormation/CDK/Terraform (IaC)
```

This single diagram touches almost every module above — this is the mental model to hold when you approach any new AWS design question.

---

# MODULE 16 — Certification Path

| Certification | Level | Focus |
|---|---|---|
| Cloud Practitioner | Foundational | High-level overview, non-technical friendly |
| Solutions Architect – Associate | Associate | The most valuable general cert — architecture design |
| Developer – Associate | Associate | App development on AWS (Lambda, DynamoDB, CI/CD) |
| SysOps Administrator – Associate | Associate | Operations, monitoring, troubleshooting |
| Solutions Architect – Professional | Professional | Complex multi-account, migration, cost-optimized designs |
| DevOps Engineer – Professional | Professional | CI/CD, IaC, automation at scale |
| Specialty (Security, Networking, ML, Data Analytics) | Specialty | Deep-dive in one domain |

**Recommended path for you**: Cloud Practitioner (optional, quick confidence builder) → **Solutions Architect Associate** (the one that matters most for job applications) → Developer Associate (pairs well with your FastAPI/Node background) → pick a Professional/Specialty later based on where you specialize.

---

# MODULE 17 — Hands-On Practice Roadmap

Given your background (FastAPI/Node backends, React frontends, and live products like HAMARCHE), here's a project-based way to actually internalize this instead of just reading:

1. **Deploy a static site**: Host a React build on S3 + CloudFront + Route 53 with a custom domain and HTTPS (ACM).
2. **Deploy a backend API**: Put your FastAPI or Express backend on EC2 behind an ALB, in a proper 2-AZ VPC, with a Multi-AZ RDS Postgres database in private subnets.
3. **Go serverless**: Rebuild the same API's core endpoints as Lambda functions behind API Gateway, storing data in DynamoDB — compare cost and operational overhead against Step 2.
4. **Containerize it**: Dockerize the backend, push to ECR, and run it on ECS Fargate with auto scaling — this is the most in-demand production pattern today.
5. **Add IaC**: Rebuild the entire Step 4 infrastructure using CloudFormation or CDK (Python, since you already know it) instead of clicking in the console.
6. **Add CI/CD**: Wire up CodePipeline (or GitHub Actions with an OIDC role into AWS) so every push to `main` auto-deploys.
7. **Add observability**: Wire up CloudWatch dashboards + alarms + X-Ray tracing, and simulate a failure to watch your alarms fire.
8. **Apply it to HAMARCHE**: once comfortable, this entire stack maps directly onto scaling your own e-commerce backend — a genuinely strong portfolio + real-business story for interviews.

---

# Appendix A — Command Cheat Sheet

```bash
# Identity
aws sts get-caller-identity

# S3
aws s3 ls
aws s3 sync ./local-folder s3://my-bucket/path --delete
aws s3api head-object --bucket my-bucket --key path/to/file

# EC2
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"
aws ec2 start-instances --instance-ids i-0123456789
aws ec2 stop-instances --instance-ids i-0123456789

# ECS
aws ecs list-clusters
aws ecs describe-services --cluster my-cluster --services web-svc
aws ecs update-service --cluster my-cluster --service web-svc --desired-count 5

# Logs
aws logs tail /aws/lambda/my-function --follow

# CloudFormation
aws cloudformation deploy --template-file template.yaml --stack-name my-stack \
  --capabilities CAPABILITY_IAM
```

# Appendix B — Glossary of Must-Know Acronyms
| Acronym | Meaning |
|---|---|
| ARN | Amazon Resource Name — the unique identifier for any AWS resource |
| AZ | Availability Zone |
| CIDR | Classless Inter-Domain Routing (IP addressing notation) |
| ENI | Elastic Network Interface |
| IAM | Identity and Access Management |
| IGW | Internet Gateway |
| KMS | Key Management Service |
| NACL | Network Access Control List |
| RDS | Relational Database Service |
| RTO/RPO | Recovery Time/Point Objective — DR metrics |
| SG | Security Group |
| SLA | Service Level Agreement |
| VPC | Virtual Private Cloud |

---

*This notebook is a foundation, not a finish line — AWS ships new features constantly. Pair it with hands-on building (Module 17), and revisit the Well-Architected Framework (Module 14) every time you design something new.*
