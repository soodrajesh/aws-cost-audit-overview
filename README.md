# AWS Cost Audit — How It Works

This is a look at how the [AWS Cost Optimisation Audit](https://gogenops.com/aws-cost-saving/) service works — the architecture, the exact IAM permissions it needs, and what a finding looks like in the report.

**This repo does not contain the scanning engine.** It's documentation of the approach, not the tool — the engine is closed-source and runs as part of a paid engagement.

## How a scan works

```mermaid
flowchart TD
    A[Read-only AWS credentials] --> B["Cost Explorer: 6-month trend + anomaly detection"]
    B --> C["Coverage check: which billed services actually get scanned"]
    C --> D["Resource-level scan: 12 analysers, every enabled region"]
    D --> E["Live AWS Price List API pricing"]
    E --> F["Recommendations: quick-win / strategic / long-term, with ROI"]
    F --> G["PDF + JSON report"]
```

Cost Explorer is queried once up front — its output does two jobs: it drives the spend-trend section of the report, and it tells the resource-level scan which services are worth checking, so high-spend services with no matching analyser show up explicitly as a coverage gap instead of silently going unchecked.

Every recommendation ships as a description plus the exact steps to act on it — the tool never modifies anything in the account itself.

## What gets checked

EC2 · RDS · S3 · Lambda · ELB · CloudWatch · NAT Gateway · DynamoDB · ElastiCache · ECS/Fargate · ECR · Data Transfer

Each analyser looks for the usual suspects for that service — idle instances, unattached volumes, old snapshots, buckets with no lifecycle rule, idle NAT gateways, over-provisioned capacity, and so on.

## Required IAM permissions

Everything below is read-only. This is the exact policy a scan runs under — nothing more.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ce:GetCostAndUsage",
        "ce:GetCostForecast",
        "pricing:GetProducts",
        "ec2:Describe*",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:DescribeAlarms",
        "rds:Describe*",
        "s3:ListAllMyBuckets",
        "s3:GetBucketLifecycleConfiguration",
        "s3:GetBucketLocation",
        "lambda:ListFunctions",
        "lambda:GetFunctionConfiguration",
        "elasticloadbalancing:Describe*",
        "logs:DescribeLogGroups",
        "sts:GetCallerIdentity",
        "dynamodb:ListTables",
        "dynamodb:DescribeTable",
        "application-autoscaling:DescribeScalableTargets",
        "elasticache:DescribeCacheClusters",
        "elasticache:DescribeReplicationGroups",
        "ecs:ListClusters",
        "ecs:ListServices",
        "ecs:DescribeServices",
        "ecs:DescribeTaskDefinition"
      ],
      "Resource": "*"
    }
  ]
}
```

`pricing:GetProducts` is optional — without it, cost estimates fall back to a hardcoded price table instead of live pricing.

## What a finding looks like

A redacted excerpt from a report — illustrative figures, not a real account:

```
EC2 — idle 41 days                    $184.20/mo
EBS — unattached                        $9.60/mo
NAT Gateway — 0 bytes transferred/30d  $32.40/mo
S3 — no lifecycle rule                 $14.80/mo
─────────────────────────────────────────────────
Found this scan                       $241.00/mo
```

Every finding in the real report is tagged quick-win, strategic, or long-term by effort and risk, and priced against AWS's live Price List API rather than a rule of thumb.

## Want an audit run against your own account?

[gogenops.com/aws-cost-saving](https://gogenops.com/aws-cost-saving/) — flat fee, read-only, 5 business days.
