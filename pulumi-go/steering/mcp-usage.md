# Pulumi MCP Server Usage Guide for Go

## Overview

Guidelines for using the Pulumi MCP server tools to generate high-quality Go infrastructure code. Always consult the MCP server before code generation.

## Available Tools

### Pulumi Cloud Tools

| Tool | Description |
|------|-------------|
| `get-stacks` | List stacks in an organization with details |
| `resource-search` | Query resources using Lucene syntax |
| `get-policy-violations` | Retrieve policy violations |
| `get-users` | List organization members |

### Registry Tools

| Tool | Description |
|------|-------------|
| `get-type` | Get schema/documentation for a provider |
| `get-resource` | Get specific resource documentation |
| `get-function` | Get function documentation |
| `list-resources` | Browse provider resource catalog |
| `list-functions` | Browse provider function catalog |

### Neo Delegation Tools

| Tool | Description |
|------|-------------|
| `neo-bridge` | Launch automated infrastructure tasks |
| `neo-get-tasks` | List task status and details |
| `neo-continue-task` | Resume or poll task progress |
| `neo-reset-conversation` | Reset Neo context |

### Deployment Tools

| Tool | Description |
|------|-------------|
| `deploy-to-aws` | Generate AWS infrastructure code |

## Pre-Generation Requirements

Before creating Pulumi Go code:

1. **Retrieve provider documentation**
   ```
   Use get-resource to get the latest resource schema
   ```

2. **Check for existing resources**
   ```
   Use resource-search to find similar resources in the organization
   ```

3. **Verify provider versions**
   ```
   Use get-type to check current provider constraints
   ```

## Search Patterns

### Resource Search Syntax

```
# Find all S3 buckets
type:aws:s3/bucket:Bucket

# Find resources by name pattern
name:*production*

# Find resources in specific stack
stack:myorg/myproject/prod
```

### Registry Search

```
# Get AWS S3 bucket documentation
mcp__pulumi__get-resource provider=aws resource=aws:s3/bucket:Bucket

# List all resources in a provider
mcp__pulumi__list-resources provider=aws
```

## Go-Specific Patterns

### Resource Args from Registry

When the MCP returns resource schema, translate to Go Args:

```go
// From registry schema for aws:s3/bucket:Bucket
bucket, err := s3.NewBucket(ctx, "my-bucket", &s3.BucketArgs{
    Bucket: pulumi.String("my-bucket-name"),
    Acl:    pulumi.String("private"),
    Tags: pulumi.StringMap{
        "Environment": pulumi.String(ctx.Stack()),
    },
})
```

### Input Types

Use proper Pulumi input types:

| Go Type | Pulumi Input |
|---------|--------------|
| `string` | `pulumi.String("value")` |
| `int` | `pulumi.Int(42)` |
| `bool` | `pulumi.Bool(true)` |
| `[]string` | `pulumi.StringArray{...}` |
| `map[string]string` | `pulumi.StringMap{...}` |

## Validation Rules

### Before Code Generation

1. Verify the resource exists in the provider
2. Check required properties from schema
3. Apply consistent patterns from existing stacks

### After Code Generation

1. **Syntax check**
   ```bash
   go build ./...
   ```

2. **Preview changes**
   ```bash
   pulumi preview
   ```

## Quality Standards

### Resource Discovery Flow

```
1. User asks for a resource type
   ↓
2. Search registry for documentation
   mcp__pulumi__get-resource
   ↓
3. Check organization for existing patterns
   mcp__pulumi__resource-search
   ↓
4. Generate Go code following conventions
   ↓
5. Validate with go build && pulumi preview
```

### Code Generation Checklist

- [ ] Consulted registry for current schema
- [ ] Used proper Go naming conventions
- [ ] Applied correct input types (pulumi.String, etc.)
- [ ] Included required tags
- [ ] Used ESC for secrets
- [ ] Added error handling
- [ ] Added appropriate resource options

## Error Handling

### Common Issues

| Error | Solution |
|-------|----------|
| Resource not found | Check provider version and resource name |
| Type mismatch | Verify pulumi.Input types |
| Import path | Use correct SDK version path |

### SDK Import Paths

```go
// AWS SDK v6
"github.com/pulumi/pulumi-aws/sdk/v6/go/aws"
"github.com/pulumi/pulumi-aws/sdk/v6/go/aws/s3"

// Azure Native
"github.com/pulumi/pulumi-azure-native-sdk/v2/resources"

// GCP
"github.com/pulumi/pulumi-gcp/sdk/v7/go/gcp/storage"
```
