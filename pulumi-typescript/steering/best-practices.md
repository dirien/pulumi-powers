# Pulumi TypeScript Best Practices

## Overview

Essential practices for writing secure, maintainable Pulumi TypeScript infrastructure code. These guidelines automatically apply when editing `.ts` files in Pulumi projects.

## Security

### Secrets Management

**Do:** Use Pulumi ESC for all secrets

```typescript
// Access secrets from ESC
const config = new pulumi.Config();
const dbPassword = config.requireSecret("dbPassword");

// Secrets stay encrypted
const db = new aws.rds.Instance("database", {
    password: dbPassword,  // Pulumi handles encryption
});
```

**Don't:** Hardcode or commit secrets

```typescript
// NEVER do this
const dbPassword = "my-secret-password";
const apiKey = process.env.API_KEY;  // Avoid env vars in code
```

### OIDC Authentication

Prefer OIDC over static credentials:

```yaml
# ESC environment
values:
  aws:
    login:
      fn::open::aws-login:
        oidc:
          roleArn: arn:aws:iam::123456789:role/pulumi-oidc
          sessionName: pulumi-esc
          duration: 1h  # Short-lived credentials
```

### Least Privilege IAM

```typescript
// Good: Specific permissions
const policy = new aws.iam.Policy("api-policy", {
    policy: JSON.stringify({
        Version: "2012-10-17",
        Statement: [{
            Effect: "Allow",
            Action: ["s3:GetObject", "s3:PutObject"],
            Resource: bucket.arn.apply(arn => `${arn}/*`),
        }],
    }),
});

// Avoid: Wildcard permissions
const badPolicy = new aws.iam.Policy("bad-policy", {
    policy: JSON.stringify({
        Statement: [{
            Effect: "Allow",
            Action: ["s3:*"],
            Resource: "*",  // Too permissive
        }],
    }),
});
```

### Resource Protection

Protect stateful resources from accidental deletion:

```typescript
const database = new aws.rds.Instance("production-db", {
    // ... configuration
}, {
    protect: true,  // Prevents accidental deletion
    retainOnDelete: true,  // Keep resource if removed from code
});
```

## Organization

### Component Resources

Encapsulate related resources:

```typescript
interface WebAppArgs {
    domain: pulumi.Input<string>;
    instanceType?: pulumi.Input<string>;
    environment: pulumi.Input<string>;
}

class WebApp extends pulumi.ComponentResource {
    public readonly url: pulumi.Output<string>;
    public readonly instanceId: pulumi.Output<string>;

    constructor(name: string, args: WebAppArgs, opts?: pulumi.ComponentResourceOptions) {
        super("custom:app:WebApp", name, {}, opts);

        const defaultOpts = { parent: this };

        // Create all related resources
        const sg = new aws.ec2.SecurityGroup(`${name}-sg`, { ... }, defaultOpts);
        const instance = new aws.ec2.Instance(`${name}-instance`, {
            instanceType: args.instanceType || "t3.micro",
            // ...
        }, defaultOpts);

        this.url = pulumi.interpolate`https://${args.domain}`;
        this.instanceId = instance.id;

        this.registerOutputs({
            url: this.url,
            instanceId: this.instanceId,
        });
    }
}
```

### Stack References

Share outputs between stacks:

```typescript
// In network stack
export const vpcId = vpc.id;
export const privateSubnetIds = privateSubnets.map(s => s.id);

// In application stack
const networkStack = new pulumi.StackReference("myorg/network/prod");
const vpcId = networkStack.getOutput("vpcId");
const subnetIds = networkStack.getOutput("privateSubnetIds") as pulumi.Output<string[]>;
```

### Configuration Hierarchy

```
Pulumi.yaml           # Project-level defaults
Pulumi.<stack>.yaml   # Stack-specific overrides
ESC environment       # Secrets and dynamic config
```

## Deployment

### Always Preview First

```bash
# Preview changes before applying
pulumi preview

# Only then deploy
pulumi up
```

### Use Deployment Options

```typescript
const resource = new aws.ec2.Instance("server", {
    // ...
}, {
    // Deployment options
    dependsOn: [securityGroup],
    deleteBeforeReplace: true,
    customTimeouts: {
        create: "30m",
        delete: "20m",
    },
});
```

### Staged Rollouts

```bash
# Deploy to dev first
pulumi stack select dev
pulumi up

# Run tests, then promote
pulumi stack select staging
pulumi up

# Finally production
pulumi stack select prod
pulumi up
```

## Resource Tagging

Always tag resources consistently:

```typescript
const defaultTags = {
    Environment: pulumi.getStack(),
    Project: pulumi.getProject(),
    ManagedBy: "Pulumi",
    Team: "platform",
    CostCenter: "engineering",
};

const bucket = new aws.s3.Bucket("data", {
    tags: defaultTags,
});

// For AWS, use default_tags provider config
const provider = new aws.Provider("aws", {
    defaultTags: {
        tags: defaultTags,
    },
});
```

## Error Handling

### Validate Inputs

```typescript
const config = new pulumi.Config();
const environment = config.require("environment");

if (!["dev", "staging", "prod"].includes(environment)) {
    throw new Error(`Invalid environment: ${environment}`);
}
```

### Graceful Failures

```typescript
export = async () => {
    try {
        const cluster = await createCluster();
        return { clusterName: cluster.name };
    } catch (error) {
        pulumi.log.error(`Deployment failed: ${error}`);
        throw error;
    }
};
```

## Testing

### Unit Tests

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as assert from "assert";

pulumi.runtime.setMocks({
    newResource: (args) => ({
        id: `${args.name}-id`,
        state: args.inputs,
    }),
    call: (args) => args.inputs,
});

describe("Infrastructure", () => {
    it("should create bucket with correct tags", async () => {
        const infra = await import("./index");
        const tags = await infra.bucket.tags.promise();
        assert.strictEqual(tags?.ManagedBy, "Pulumi");
    });
});
```

### Policy Tests

```typescript
// Using CrossGuard
new PolicyPack("aws-policies", {
    policies: [{
        name: "s3-no-public-read",
        description: "S3 buckets must not have public-read ACL",
        enforcementLevel: "mandatory",
        validateResource: validateResourceOfType(aws.s3.Bucket, (bucket, args, reportViolation) => {
            if (bucket.acl === "public-read") {
                reportViolation("S3 bucket has public-read ACL");
            }
        }),
    }],
});
```

## Summary Checklist

- [ ] Use ESC for secrets, never hardcode
- [ ] Enable OIDC for cloud authentication
- [ ] Protect stateful resources
- [ ] Create component resources for reusability
- [ ] Use stack references for cross-stack dependencies
- [ ] Always preview before applying
- [ ] Tag all resources consistently
- [ ] Validate configuration inputs
- [ ] Write tests for critical infrastructure
