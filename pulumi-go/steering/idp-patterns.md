# Pulumi IDP Best Practices for Go

## Overview

Best practices for building Internal Developer Platforms (IDP) with Pulumi Go, based on the four foundational factors: Templates, Components, Environments, and Policies.

## The Four Factors

### 1. Templates

Templates provide standardized starting points for new projects.

```yaml
# Pulumi.yaml template configuration
name: ${PROJECT}
runtime: go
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

```go
package components

import (
	"github.com/pulumi/pulumi-aws/sdk/v6/go/aws/s3"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

// SecureS3BucketArgs defines the inputs for SecureS3Bucket
type SecureS3BucketArgs struct {
	// Enable versioning for data protection
	Versioning pulumi.BoolInput
	// Encryption type: AES256 or aws:kms
	Encryption pulumi.StringInput
	// KMS key ARN for aws:kms encryption
	KmsKeyArn pulumi.StringInput
}

// SecureS3Bucket is a secure S3 bucket with encryption, versioning, and public access blocked
type SecureS3Bucket struct {
	pulumi.ResourceState

	BucketName pulumi.StringOutput `pulumi:"bucketName"`
	BucketArn  pulumi.StringOutput `pulumi:"bucketArn"`
}

// NewSecureS3Bucket creates a new secure S3 bucket
func NewSecureS3Bucket(ctx *pulumi.Context, name string, args *SecureS3BucketArgs, opts ...pulumi.ResourceOption) (*SecureS3Bucket, error) {
	component := &SecureS3Bucket{}
	err := ctx.RegisterComponentResource("custom:storage:SecureS3Bucket", name, component, opts...)
	if err != nil {
		return nil, err
	}

	// Default values
	versioning := args.Versioning
	if versioning == nil {
		versioning = pulumi.Bool(true)
	}

	encryption := args.Encryption
	if encryption == nil {
		encryption = pulumi.String("AES256")
	}

	// Create bucket with encryption
	bucket, err := s3.NewBucket(ctx, name, &s3.BucketArgs{
		Versioning: &s3.BucketVersioningArgs{
			Enabled: versioning,
		},
		ServerSideEncryptionConfiguration: &s3.BucketServerSideEncryptionConfigurationArgs{
			Rule: &s3.BucketServerSideEncryptionConfigurationRuleArgs{
				ApplyServerSideEncryptionByDefault: &s3.BucketServerSideEncryptionConfigurationRuleApplyServerSideEncryptionByDefaultArgs{
					SseAlgorithm:   encryption,
					KmsMasterKeyId: args.KmsKeyArn,
				},
			},
		},
	}, pulumi.Parent(component))
	if err != nil {
		return nil, err
	}

	// Block public access
	_, err = s3.NewBucketPublicAccessBlock(ctx, name+"-public-access-block", &s3.BucketPublicAccessBlockArgs{
		Bucket:                bucket.ID(),
		BlockPublicAcls:       pulumi.Bool(true),
		BlockPublicPolicy:     pulumi.Bool(true),
		IgnorePublicAcls:      pulumi.Bool(true),
		RestrictPublicBuckets: pulumi.Bool(true),
	}, pulumi.Parent(component))
	if err != nil {
		return nil, err
	}

	component.BucketName = bucket.ID().ToStringOutput()
	component.BucketArn = bucket.Arn

	ctx.RegisterResourceOutputs(component, pulumi.Map{
		"bucketName": component.BucketName,
		"bucketArn":  component.BucketArn,
	})

	return component, nil
}
```

**Best Practices:**
- Encode security defaults (encryption, access controls)
- Use Go structs for input validation
- Compose components from other components
- Document all inputs and outputs
- Version components for stability

### 3. Environments (ESC)

Organize ESC environments by service, team, or lifecycle stage.

```yaml
# ESC environment: org/platform/base
values:
  defaults:
    instanceType: t3.micro
    minNodes: 1
    maxNodes: 3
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
    instanceType: t3.large
    minNodes: 3
    maxNodes: 10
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

Implement policy-as-code. Note: Policies are written in TypeScript/Python, but apply to Go stacks.

```typescript
// policies/index.ts
import * as policy from "@pulumi/policy";
import * as aws from "@pulumi/aws";

new policy.PolicyPack("security-policies", {
    policies: [
        {
            name: "s3-no-public-read",
            description: "S3 buckets must not have public-read ACL",
            enforcementLevel: "mandatory",
            validateResource: policy.validateResourceOfType(
                aws.s3.Bucket,
                (bucket, args, reportViolation) => {
                    if (bucket.acl === "public-read") {
                        reportViolation("S3 bucket has public ACL");
                    }
                },
            ),
        },
    ],
});
```

**Best Practices:**
- Catch violations during `pulumi preview`
- Use advisory mode in dev, mandatory in prod
- Implement cost control policies
- Leverage pre-built compliance packs

## Resource Options

Use resource options for advanced control:

```go
database, err := rds.NewInstance(ctx, "production-db", &rds.InstanceArgs{
    // ... configuration
},
    // Protection
    pulumi.Protect(true),
    pulumi.RetainOnDelete(true),

    // Dependencies
    pulumi.DependsOn([]pulumi.Resource{vpc, securityGroup}),

    // Timeouts
    pulumi.Timeouts(&pulumi.CustomTimeouts{
        Create: "30m",
        Update: "30m",
        Delete: "20m",
    }),

    // Ignore external changes
    pulumi.IgnoreChanges([]string{"tags"}),

    // Force replacement on certain changes
    pulumi.ReplaceOnChanges([]string{"engine", "engineVersion"}),
)
```

## Architecture Patterns

### Shared Infrastructure

```go
// Shared VPC
sharedVpc, err := NewVpcNetwork(ctx, "shared-vpc", &VpcNetworkArgs{
    CidrBlock: pulumi.String("10.0.0.0/16"),
})

// Team A's workload
teamACluster, err := NewEksCluster(ctx, "team-a", &EksClusterArgs{
    VpcId:     sharedVpc.VpcId,
    SubnetIds: sharedVpc.PrivateSubnetIds,
    Namespace: pulumi.String("team-a"),
})
```

### Stack References

```go
// In networking stack
ctx.Export("vpcId", vpc.ID())
ctx.Export("privateSubnetIds", pulumi.ToStringArray(subnetIds))

// In application stack
networkStack, err := pulumi.NewStackReference(ctx, "org/networking/prod", nil)
vpcId := networkStack.GetStringOutput(pulumi.String("vpcId"))
```

## Summary

| Factor | Purpose | Key Practice |
|--------|---------|--------------|
| Templates | Standardized starting points | Include secure defaults |
| Components | Reusable infrastructure | Compose and validate |
| Environments | Configuration management | Organize by scope |
| Policies | Governance and compliance | Enforce early |
