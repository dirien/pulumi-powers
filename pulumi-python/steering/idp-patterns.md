# Pulumi IDP Best Practices for Python

## Overview

Best practices for building Internal Developer Platforms (IDP) with Pulumi Python, based on the four foundational factors: Templates, Components, Environments, and Policies.

## The Four Factors

### 1. Templates

Templates provide standardized starting points for new projects.

```yaml
# Pulumi.yaml template configuration
name: ${PROJECT}
runtime: python
description: ${DESCRIPTION}
template:
  config:
    aws:region:
      description: AWS region
      default: us-west-2
```

**Best Practices:**
- Create templates for common infrastructure patterns
- Include sensible defaults with override options
- Document required and optional configurations
- Version templates alongside your components

### 2. Components

Build reusable, composable infrastructure components.

```python
from typing import Optional, Mapping
import pulumi
from pulumi import Input, Output, ResourceOptions
import pulumi_aws as aws


@pulumi.input_type
class SecureS3BucketArgs:
    """Arguments for SecureS3Bucket component."""

    def __init__(
        self,
        versioning: Optional[Input[bool]] = None,
        encryption: Optional[Input[str]] = None,
        kms_key_arn: Optional[Input[str]] = None,
        tags: Optional[Input[Mapping[str, Input[str]]]] = None,
    ):
        """
        Args:
            versioning: Enable versioning for data protection (default: True)
            encryption: Encryption type - AES256 or aws:kms (default: AES256)
            kms_key_arn: KMS key ARN for aws:kms encryption
            tags: Resource tags
        """
        self.versioning = versioning if versioning is not None else True
        self.encryption = encryption or "AES256"
        self.kms_key_arn = kms_key_arn
        self.tags = tags


class SecureS3Bucket(pulumi.ComponentResource):
    """
    A secure S3 bucket with encryption, versioning, and public access blocked.

    This component implements security best practices by default:
    - Server-side encryption enabled
    - Versioning enabled
    - All public access blocked
    """

    bucket_name: Output[str]
    bucket_arn: Output[str]

    def __init__(
        self,
        name: str,
        args: SecureS3BucketArgs,
        opts: Optional[ResourceOptions] = None,
    ):
        super().__init__("custom:storage:SecureS3Bucket", name, {}, opts)

        child_opts = ResourceOptions(parent=self)

        # Create bucket with encryption
        self.bucket = aws.s3.Bucket(
            name,
            versioning=aws.s3.BucketVersioningArgs(
                enabled=args.versioning,
            ),
            server_side_encryption_configuration=aws.s3.BucketServerSideEncryptionConfigurationArgs(
                rule=aws.s3.BucketServerSideEncryptionConfigurationRuleArgs(
                    apply_server_side_encryption_by_default=aws.s3.BucketServerSideEncryptionConfigurationRuleApplyServerSideEncryptionByDefaultArgs(
                        sse_algorithm=args.encryption,
                        kms_master_key_id=args.kms_key_arn,
                    ),
                ),
            ),
            tags=args.tags,
            opts=child_opts,
        )

        # Block all public access
        aws.s3.BucketPublicAccessBlock(
            f"{name}-public-access-block",
            bucket=self.bucket.id,
            block_public_acls=True,
            block_public_policy=True,
            ignore_public_acls=True,
            restrict_public_buckets=True,
            opts=child_opts,
        )

        self.bucket_name = self.bucket.id
        self.bucket_arn = self.bucket.arn

        self.register_outputs({
            "bucket_name": self.bucket_name,
            "bucket_arn": self.bucket_arn,
        })
```

**Best Practices:**
- Encode security defaults (encryption, access controls)
- Use `@pulumi.input_type` for typed inputs
- Compose components from other components
- Document all inputs and outputs with docstrings
- Version components for stability

### 3. Environments (ESC)

Organize ESC environments by service, team, or lifecycle stage.

```yaml
# ESC environment: org/platform/base
values:
  defaults:
    instance_type: t3.micro
    min_nodes: 1
    max_nodes: 3
  tags:
    ManagedBy: Pulumi
    Team: platform
```

```yaml
# ESC environment: org/platform/prod
imports:
  - org/platform/base
  - org/aws/oidc-prod

values:
  defaults:
    instance_type: t3.large
    min_nodes: 3
    max_nodes: 10
  pulumiConfig:
    app:environment: production
```

**Best Practices:**
- One environment per service/team/stage
- Compose environments through imports
- Use OIDC for cloud authentication
- Store secrets in external providers
- Version tag before changes

### 4. Policies (CrossGuard)

Implement policy-as-code for compliance and governance.

```python
# policies/__main__.py
from pulumi_policy import (
    EnforcementLevel,
    PolicyPack,
    ResourceValidationArgs,
    ResourceValidationPolicy,
)


def s3_no_public_read_validator(
    args: ResourceValidationArgs,
    report_violation,
):
    if args.resource_type == "aws:s3/bucket:Bucket":
        acl = args.props.get("acl")
        if acl in ["public-read", "public-read-write"]:
            report_violation("S3 bucket has public ACL")


def s3_encryption_required_validator(
    args: ResourceValidationArgs,
    report_violation,
):
    if args.resource_type == "aws:s3/bucket:Bucket":
        encryption = args.props.get("serverSideEncryptionConfiguration")
        if not encryption:
            report_violation("S3 bucket must have encryption enabled")


def ec2_instance_size_validator(
    args: ResourceValidationArgs,
    report_violation,
):
    if args.resource_type == "aws:ec2/instance:Instance":
        allowed_types = ["t3.micro", "t3.small", "t3.medium", "t3.large"]
        instance_type = args.props.get("instanceType")
        if instance_type not in allowed_types:
            report_violation(
                f"Instance type {instance_type} not in allowed list: {allowed_types}"
            )


PolicyPack(
    name="security-policies",
    policies=[
        ResourceValidationPolicy(
            name="s3-no-public-read",
            description="S3 buckets must not have public-read ACL",
            enforcement_level=EnforcementLevel.MANDATORY,
            validate=s3_no_public_read_validator,
        ),
        ResourceValidationPolicy(
            name="s3-encryption-required",
            description="S3 buckets must have encryption enabled",
            enforcement_level=EnforcementLevel.MANDATORY,
            validate=s3_encryption_required_validator,
        ),
        ResourceValidationPolicy(
            name="ec2-instance-size-limit",
            description="EC2 instances must use approved sizes",
            enforcement_level=EnforcementLevel.ADVISORY,
            validate=ec2_instance_size_validator,
        ),
    ],
)
```

**Best Practices:**
- Catch violations during `pulumi preview`
- Use advisory mode in dev, mandatory in prod
- Implement cost control policies
- Leverage pre-built compliance packs (CIS, PCI DSS)
- Version policy packs

## Resource Options

Use resource options for advanced control:

```python
database = aws.rds.Instance(
    "production-db",
    # ... configuration
    opts=pulumi.ResourceOptions(
        # Protection
        protect=True,
        retain_on_delete=True,

        # Dependencies
        depends_on=[vpc, security_group],

        # Timeouts
        custom_timeouts=pulumi.CustomTimeouts(
            create="30m",
            update="30m",
            delete="20m",
        ),

        # Ignore external changes
        ignore_changes=["tags"],

        # Force replacement on certain changes
        replace_on_changes=["engine", "engine_version"],
    ),
)
```

## Architecture Patterns

### Shared Infrastructure

```python
# Shared VPC
shared_vpc = VpcNetwork(
    "shared-vpc",
    VpcNetworkArgs(cidr_block="10.0.0.0/16"),
)

# Team A's workload
team_a_cluster = EksCluster(
    "team-a",
    EksClusterArgs(
        vpc_id=shared_vpc.vpc_id,
        subnet_ids=shared_vpc.private_subnet_ids,
        namespace="team-a",
    ),
)
```

### Stack References

```python
# In networking stack
pulumi.export("vpc_id", vpc.id)
pulumi.export("private_subnet_ids", [s.id for s in subnets])

# In application stack
network_stack = pulumi.StackReference("org/networking/prod")
vpc_id = network_stack.get_output("vpc_id")
subnet_ids = network_stack.get_output("private_subnet_ids")
```

## Summary

| Factor | Purpose | Key Practice |
|--------|---------|--------------|
| Templates | Standardized starting points | Include secure defaults |
| Components | Reusable infrastructure | Compose and validate |
| Environments | Configuration management | Organize by scope |
| Policies | Governance and compliance | Enforce early |
