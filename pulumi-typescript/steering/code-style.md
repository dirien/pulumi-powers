# Pulumi TypeScript Code Style Guide

## Overview

This guide establishes conventions for writing consistent, maintainable Pulumi TypeScript infrastructure code.

## Project Structure

Recommended directory layout:

```
project/
├── Pulumi.yaml              # Project metadata
├── Pulumi.dev.yaml          # Dev stack config
├── Pulumi.prod.yaml         # Prod stack config
├── package.json             # Dependencies
├── tsconfig.json            # TypeScript config
├── index.ts                 # Main entry point
├── config.ts                # Configuration helpers
├── components/              # Reusable components
│   ├── vpc.ts
│   └── cluster.ts
└── resources/               # Resource definitions
    ├── networking.ts
    └── compute.ts
```

## Naming Conventions

### Resources

Use descriptive, lowercase names with hyphens:

```typescript
// Good
const webServer = new aws.ec2.Instance("web-server", { ... });
const apiGateway = new aws.apigateway.RestApi("api-gateway", { ... });

// Avoid
const instance1 = new aws.ec2.Instance("Instance1", { ... });
const myAPI = new aws.apigateway.RestApi("my_api", { ... });
```

### Variables and Functions

Use camelCase for variables and functions:

```typescript
const instanceType = "t3.micro";
const subnetIds = vpc.privateSubnetIds;

function createSecurityGroup(name: string, vpcId: pulumi.Input<string>) {
    // ...
}
```

### Component Resources

Use PascalCase for component class names:

```typescript
class VpcNetwork extends pulumi.ComponentResource {
    // ...
}

class KubernetesCluster extends pulumi.ComponentResource {
    // ...
}
```

## Code Organization

### Imports

Order imports consistently:

```typescript
// 1. Pulumi core
import * as pulumi from "@pulumi/pulumi";

// 2. Cloud providers (alphabetically)
import * as aws from "@pulumi/aws";
import * as azure from "@pulumi/azure-native";
import * as gcp from "@pulumi/gcp";

// 3. Other Pulumi packages
import * as docker from "@pulumi/docker";
import * as kubernetes from "@pulumi/kubernetes";

// 4. Local modules
import { VpcNetwork } from "./components/vpc";
import { getConfig } from "./config";
```

### Resource Definitions

Order resource properties consistently:

```typescript
const bucket = new aws.s3.Bucket("data-bucket", {
    // 1. Required properties first
    bucket: "my-unique-bucket-name",

    // 2. Optional configuration
    acl: "private",
    versioning: {
        enabled: true,
    },

    // 3. Tags last
    tags: {
        Environment: pulumi.getStack(),
        Project: pulumi.getProject(),
        ManagedBy: "Pulumi",
    },
}, {
    // 4. Resource options in second argument
    protect: true,
    dependsOn: [otherResource],
});
```

## TypeScript Patterns

### Configuration Access

Use typed configuration:

```typescript
const config = new pulumi.Config();

// Type-safe config access
const instanceType = config.get("instanceType") || "t3.micro";
const instanceCount = config.getNumber("instanceCount") || 1;
const enableMonitoring = config.getBoolean("enableMonitoring") ?? true;

// Required secrets
const dbPassword = config.requireSecret("dbPassword");
```

### Output Transformations

Use `.apply()` for single outputs:

```typescript
const bucketArn = bucket.arn.apply(arn => `${arn}/*`);
```

Use `pulumi.all()` for multiple outputs:

```typescript
const connectionString = pulumi.all([db.endpoint, db.port, db.name])
    .apply(([endpoint, port, name]) =>
        `postgresql://${endpoint}:${port}/${name}`
    );
```

### Component Resources

Structure components properly:

```typescript
interface VpcArgs {
    cidrBlock: pulumi.Input<string>;
    availabilityZones: pulumi.Input<string>[];
    enableNatGateway?: pulumi.Input<boolean>;
    tags?: pulumi.Input<Record<string, string>>;
}

class VpcNetwork extends pulumi.ComponentResource {
    public readonly vpcId: pulumi.Output<string>;
    public readonly publicSubnetIds: pulumi.Output<string>[];
    public readonly privateSubnetIds: pulumi.Output<string>[];

    constructor(name: string, args: VpcArgs, opts?: pulumi.ComponentResourceOptions) {
        super("custom:network:VpcNetwork", name, {}, opts);

        const vpc = new aws.ec2.Vpc(`${name}-vpc`, {
            cidrBlock: args.cidrBlock,
            enableDnsHostnames: true,
            tags: args.tags,
        }, { parent: this });

        this.vpcId = vpc.id;

        // ... create subnets ...

        this.registerOutputs({
            vpcId: this.vpcId,
            publicSubnetIds: this.publicSubnetIds,
            privateSubnetIds: this.privateSubnetIds,
        });
    }
}
```

### Conditional Resources

Use ternary for conditional creation:

```typescript
const natGateway = enableNatGateway
    ? new aws.ec2.NatGateway("nat-gateway", { ... })
    : undefined;
```

Use `for` loops for multiple resources:

```typescript
const subnets: aws.ec2.Subnet[] = [];
for (let i = 0; i < availabilityZones.length; i++) {
    subnets.push(new aws.ec2.Subnet(`subnet-${i}`, {
        vpcId: vpc.id,
        availabilityZone: availabilityZones[i],
        cidrBlock: `10.0.${i}.0/24`,
    }));
}
```

## Stack References

Access outputs from other stacks:

```typescript
const networkStack = new pulumi.StackReference("org/network/prod");
const vpcId = networkStack.getOutput("vpcId");
const subnetIds = networkStack.getOutput("subnetIds") as pulumi.Output<string[]>;
```

## Error Handling

Use proper async/await patterns:

```typescript
export = async () => {
    try {
        const cluster = new eks.Cluster("cluster", { ... });

        return {
            kubeconfig: cluster.kubeconfig,
            clusterName: cluster.name,
        };
    } catch (error) {
        pulumi.log.error(`Failed to create cluster: ${error}`);
        throw error;
    }
};
```

## Best Practices

1. **Always tag resources** with Environment, Project, and ManagedBy
2. **Use ESC for secrets** instead of stack config files
3. **Enable resource protection** for stateful resources
4. **Run `pulumi preview`** before every `pulumi up`
5. **Export meaningful outputs** for cross-stack references
6. **Use component resources** for reusable infrastructure patterns
