# Pulumi IDP Best Practices for TypeScript

## Overview

Best practices for building Internal Developer Platforms (IDP) with Pulumi TypeScript, based on the four foundational factors: Templates, Components, Environments, and Policies.

## The Four Factors

### 1. Templates

Templates provide standardized starting points for new projects.

```typescript
// Template structure example
// my-template/
// ├── Pulumi.yaml
// ├── index.ts
// └── README.md

// Pulumi.yaml template configuration
// name: ${PROJECT}
// runtime: nodejs
// description: ${DESCRIPTION}
// template:
//   config:
//     aws:region:
//       description: AWS region
//       default: us-west-2
```

**Best Practices:**
- Create templates for common infrastructure patterns
- Include sensible defaults with override options
- Document required and optional configurations
- Version templates alongside your components

### 2. Components

Build reusable, composable infrastructure components.

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

export interface SecureS3BucketArgs {
    /**
     * Enable versioning for data protection
     */
    versioning?: pulumi.Input<boolean>;
    /**
     * Encryption configuration
     */
    encryption?: "AES256" | "aws:kms";
    /**
     * KMS key ARN for aws:kms encryption
     */
    kmsKeyArn?: pulumi.Input<string>;
}

/**
 * A secure S3 bucket with encryption, versioning, and public access blocked
 */
export class SecureS3Bucket extends pulumi.ComponentResource {
    public readonly bucket: aws.s3.Bucket;
    public readonly bucketName: pulumi.Output<string>;

    constructor(
        name: string,
        args: SecureS3BucketArgs = {},
        opts?: pulumi.ComponentResourceOptions,
    ) {
        super("custom:storage:SecureS3Bucket", name, {}, opts);

        // Block all public access by default
        const publicAccessBlock = new aws.s3.BucketPublicAccessBlock(
            `${name}-public-access-block`,
            {
                bucket: this.bucket.id,
                blockPublicAcls: true,
                blockPublicPolicy: true,
                ignorePublicAcls: true,
                restrictPublicBuckets: true,
            },
            { parent: this },
        );

        this.bucket = new aws.s3.Bucket(
            name,
            {
                versioning: {
                    enabled: args.versioning ?? true,
                },
                serverSideEncryptionConfiguration: {
                    rule: {
                        applyServerSideEncryptionByDefault: {
                            sseAlgorithm: args.encryption ?? "AES256",
                            kmsMasterKeyId: args.kmsKeyArn,
                        },
                    },
                },
            },
            { parent: this },
        );

        this.bucketName = this.bucket.id;
        this.registerOutputs({
            bucketName: this.bucketName,
        });
    }
}
```

**Best Practices:**
- Encode security defaults (encryption, access controls)
- Use input validation with TypeScript types
- Compose components from other components
- Document all inputs and outputs
- Version components for stability

### 3. Environments (ESC)

Organize ESC environments by service, team, or lifecycle stage.

```yaml
# ESC environment: org/platform/base
# Base configuration shared across all environments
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
# Production-specific configuration
imports:
  - org/platform/base
  - org/aws/oidc-prod

values:
  # Override defaults for production
  defaults:
    instanceType: t3.large
    minNodes: 3
    maxNodes: 10

  pulumiConfig:
    app:environment: production

  tags:
    Environment: production
```

**Best Practices:**
- One environment per service/team/stage
- Compose environments through imports
- Use OIDC for cloud authentication
- Store secrets in external providers (Vault, AWS SM)
- Version tag before changes

### 4. Policies (CrossGuard)

Implement policy-as-code for compliance and governance.

```typescript
import * as policy from "@pulumi/policy";
import * as aws from "@pulumi/aws";

const securityPolicies = new policy.PolicyPack("security-policies", {
    policies: [
        // Prevent public S3 buckets
        {
            name: "s3-no-public-read",
            description: "S3 buckets must not have public-read ACL",
            enforcementLevel: "mandatory",
            validateResource: policy.validateResourceOfType(
                aws.s3.Bucket,
                (bucket, args, reportViolation) => {
                    if (bucket.acl === "public-read" || bucket.acl === "public-read-write") {
                        reportViolation("S3 bucket has public ACL");
                    }
                },
            ),
        },

        // Require encryption
        {
            name: "s3-encryption-required",
            description: "S3 buckets must have encryption enabled",
            enforcementLevel: "mandatory",
            validateResource: policy.validateResourceOfType(
                aws.s3.Bucket,
                (bucket, args, reportViolation) => {
                    if (!bucket.serverSideEncryptionConfiguration) {
                        reportViolation("S3 bucket must have encryption enabled");
                    }
                },
            ),
        },

        // Cost control - limit instance sizes
        {
            name: "ec2-instance-size-limit",
            description: "EC2 instances must use approved sizes",
            enforcementLevel: "advisory", // Warning in dev, mandatory in prod
            validateResource: policy.validateResourceOfType(
                aws.ec2.Instance,
                (instance, args, reportViolation) => {
                    const allowedTypes = ["t3.micro", "t3.small", "t3.medium", "t3.large"];
                    if (!allowedTypes.includes(instance.instanceType)) {
                        reportViolation(
                            `Instance type ${instance.instanceType} not in allowed list`,
                        );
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
- Leverage pre-built compliance packs (CIS, PCI DSS)
- Version policy packs

## Resource Options

Use resource options for advanced control:

```typescript
const database = new aws.rds.Instance("production-db", {
    // ... configuration
}, {
    // Protection
    protect: true,
    retainOnDelete: true,

    // Dependencies
    dependsOn: [vpc, securityGroup],

    // Timeouts
    customTimeouts: {
        create: "30m",
        update: "30m",
        delete: "20m",
    },

    // Ignore external changes
    ignoreChanges: ["tags"],

    // Force replacement on certain changes
    replaceOnChanges: ["engine", "engineVersion"],
});
```

## Architecture Patterns

### Shared Infrastructure

Multiple workloads on shared infrastructure with isolation:

```typescript
// Shared VPC component
const sharedVpc = new VpcNetwork("shared-vpc", {
    cidrBlock: "10.0.0.0/16",
});

// Team A's workload
const teamACluster = new EksCluster("team-a", {
    vpcId: sharedVpc.vpcId,
    subnetIds: sharedVpc.privateSubnetIds,
    namespace: "team-a",
});

// Team B's workload
const teamBCluster = new EksCluster("team-b", {
    vpcId: sharedVpc.vpcId,
    subnetIds: sharedVpc.privateSubnetIds,
    namespace: "team-b",
});
```

### Stack References

Cross-stack dependencies for separation of concerns:

```typescript
// In networking stack
export const vpcId = vpc.id;
export const privateSubnetIds = subnets.map(s => s.id);

// In application stack
const networkStack = new pulumi.StackReference("org/networking/prod");
const vpcId = networkStack.getOutput("vpcId");
```

## Summary

| Factor | Purpose | Key Practice |
|--------|---------|--------------|
| Templates | Standardized starting points | Include secure defaults |
| Components | Reusable infrastructure | Compose and validate |
| Environments | Configuration management | Organize by scope |
| Policies | Governance and compliance | Enforce early |
