# Getting Started with Pulumi Go

## Trigger

Activate when users request:
- "Get started with Pulumi Go"
- "Create a new Pulumi Go project"
- "Initialize Pulumi infrastructure with Go"
- "Set up Pulumi for AWS/Azure/GCP with Go"

## Interactive Setup Flow

### Step 1: Check Existing Project

Look for existing Pulumi artifacts:
- `Pulumi.yaml`
- `go.mod` with `github.com/pulumi/pulumi` dependencies
- `Pulumi.*.yaml` stack configuration files
- `main.go` in root directory

If found, ask:
> "I found an existing Pulumi project. Would you like to continue with it or start fresh?"

### Step 2: Select Cloud Provider

Ask the user which cloud provider they want to use:
- **AWS** — `pulumi new aws-go`
- **Azure** — `pulumi new azure-go`
- **GCP** — `pulumi new gcp-go`
- **Kubernetes** — `pulumi new kubernetes-go`
- **Multi-cloud** — `pulumi new go`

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
├── go.mod                # Go module definition
├── go.sum                # Dependency checksums
├── main.go               # Main entry point
└── README.md             # Project documentation
```

**Pulumi.yaml** example:
```yaml
name: my-project
runtime: go
description: Infrastructure as Code with Pulumi Go
```

**main.go** template:
```go
package main

import (
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		// Infrastructure code here
		return nil
	})
}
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

```go
package main

import (
	"github.com/pulumi/pulumi-aws/sdk/v6/go/aws/s3"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		// Create an S3 bucket
		bucket, err := s3.NewBucket(ctx, "my-bucket", &s3.BucketArgs{
			Tags: pulumi.StringMap{
				"Environment": pulumi.String(ctx.Stack()),
				"ManagedBy":   pulumi.String("Pulumi"),
			},
		})
		if err != nil {
			return err
		}

		// Export the bucket name
		ctx.Export("bucketName", bucket.ID())
		return nil
	})
}
```

### Step 6: Initialize and Deploy

Guide through deployment:

```bash
# Initialize Go modules
go mod tidy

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
| `pulumi new go` | Create new Go project |
| `pulumi stack init` | Create new stack |
| `pulumi preview` | Preview changes |
| `pulumi up` | Deploy changes |
| `pulumi destroy` | Tear down infrastructure |
| `pulumi stack output` | View stack outputs |
| `go mod tidy` | Clean up dependencies |
| `esc env init` | Create ESC environment |
| `esc run` | Run command with ESC credentials |

## Next Steps

After initial setup, suggest:
1. Add more resources using Registry documentation
2. Create component resources for reusability
3. Set up stack references for multi-stack architectures
4. Configure CI/CD with Pulumi Deployments
5. Implement policy-as-code with CrossGuard
