# Getting Started with Pulumi TypeScript

## Trigger

Activate when users request:
- "Get started with Pulumi"
- "Create a new Pulumi TypeScript project"
- "Initialize Pulumi infrastructure"
- "Set up Pulumi for AWS/Azure/GCP"

## Interactive Setup Flow

### Step 1: Check Existing Project

Look for existing Pulumi artifacts:
- `Pulumi.yaml`
- `package.json` with `@pulumi/*` dependencies
- `Pulumi.*.yaml` stack configuration files
- `index.ts` or `src/` directory

If found, ask:
> "I found an existing Pulumi project. Would you like to continue with it or start fresh?"

### Step 2: Select Cloud Provider

Ask the user which cloud provider they want to use:
- **AWS** — `pulumi new aws-typescript`
- **Azure** — `pulumi new azure-typescript`
- **GCP** — `pulumi new gcp-typescript`
- **Kubernetes** — `pulumi new kubernetes-typescript`
- **Multi-cloud** — `pulumi new typescript`

Use MCP tools to get provider information:
```
mcp__pulumi__get-type provider=aws
```

### Step 3: Create Foundation Files

Generate the standard project structure:

```
my-project/
├── Pulumi.yaml           # Project configuration
├── Pulumi.dev.yaml       # Stack configuration (dev)
├── package.json          # Node.js dependencies
├── tsconfig.json         # TypeScript configuration
├── index.ts              # Main entry point
└── README.md             # Project documentation
```

**Pulumi.yaml** example:
```yaml
name: my-project
runtime:
  name: nodejs
  options:
    typescript: true
description: Infrastructure as Code with Pulumi TypeScript
```

### Step 4: Configure ESC Environment

Recommend ESC for secrets management:

```bash
# Create a new ESC environment
esc env init <org>/dev

# Edit the environment
esc env edit <org>/dev
```

Example ESC configuration:
```yaml
values:
  aws:
    login:
      fn::open::aws-login:
        oidc:
          roleArn: arn:aws:iam::123456789:role/pulumi-oidc
          sessionName: pulumi-esc
  environmentVariables:
    AWS_ACCESS_KEY_ID: ${aws.login.accessKeyId}
    AWS_SECRET_ACCESS_KEY: ${aws.login.secretAccessKey}
    AWS_SESSION_TOKEN: ${aws.login.sessionToken}
  pulumiConfig:
    aws:region: us-west-2
```

Link ESC to stack:
```bash
pulumi config env add <org>/dev
```

### Step 5: Create First Resource

Help users create their first resource using MCP to search documentation:

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

// Create an S3 bucket
const bucket = new aws.s3.Bucket("my-bucket", {
    tags: {
        Environment: pulumi.getStack(),
        ManagedBy: "Pulumi",
    },
});

// Export the bucket name
export const bucketName = bucket.id;
```

### Step 6: Initialize and Deploy

Guide through deployment:

```bash
# Install dependencies
npm install

# Preview changes
pulumi preview

# Deploy infrastructure
pulumi up

# View outputs
pulumi stack output
```

## Quick Reference

| Command | Description |
|---------|-------------|
| `pulumi new` | Create new project |
| `pulumi stack init` | Create new stack |
| `pulumi preview` | Preview changes |
| `pulumi up` | Deploy changes |
| `pulumi destroy` | Tear down infrastructure |
| `pulumi stack output` | View stack outputs |
| `esc env init` | Create ESC environment |
| `esc run` | Run command with ESC credentials |

## Next Steps

After initial setup, suggest:
1. Add more resources using Registry documentation
2. Create component resources for reusability
3. Set up stack references for multi-stack architectures
4. Configure CI/CD with Pulumi Deployments
5. Implement policy-as-code with CrossGuard
