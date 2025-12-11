# Pulumi MCP Server Usage Guide for Python

## Overview

Guidelines for using the Pulumi MCP server tools to generate high-quality Python infrastructure code. Always consult the MCP server before code generation.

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

Before creating Pulumi Python code:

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

## Python-Specific Patterns

### Resource Args from Registry

When the MCP returns resource schema, translate to Python:

```python
# From registry schema for aws:s3/bucket:Bucket
bucket = aws.s3.Bucket(
    "my-bucket",
    bucket="my-bucket-name",
    acl="private",
    tags={
        "Environment": pulumi.get_stack(),
    },
)
```

### Args Classes vs Dictionaries

```python
# Using Args class (type-safe, recommended)
bucket = aws.s3.Bucket(
    "bucket",
    versioning=aws.s3.BucketVersioningArgs(enabled=True),
)

# Using dictionary (simpler, dynamic)
bucket = aws.s3.Bucket(
    "bucket",
    versioning={"enabled": True},
)
```

## Validation Rules

### Before Code Generation

1. Verify the resource exists in the provider
2. Check required properties from schema
3. Apply consistent patterns from existing stacks

### After Code Generation

1. **Type check (optional)**
   ```bash
   mypy __main__.py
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
4. Generate Python code following conventions
   ↓
5. Validate with pulumi preview
```

### Code Generation Checklist

- [ ] Consulted registry for current schema
- [ ] Used Python naming conventions (snake_case)
- [ ] Added type hints where appropriate
- [ ] Included required tags
- [ ] Used ESC for secrets
- [ ] Added appropriate resource options

## Package Naming

```python
# AWS
import pulumi_aws as aws

# Azure Native (preferred)
import pulumi_azure_native as azure

# GCP
import pulumi_gcp as gcp

# Kubernetes
import pulumi_kubernetes as k8s
```

## Error Handling

### Common Issues

| Error | Solution |
|-------|----------|
| Resource not found | Check provider version and resource name |
| Type error | Verify Args class usage |
| Import error | Check requirements.txt has correct package |

### Package Versions

```
# requirements.txt
pulumi>=3.0.0,<4.0.0
pulumi-aws>=6.0.0,<7.0.0
pulumi-azure-native>=2.0.0,<3.0.0
pulumi-gcp>=7.0.0,<8.0.0
```
