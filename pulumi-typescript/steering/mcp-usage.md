# Pulumi MCP Server Usage Guide

## Overview

Guidelines for using the Pulumi MCP server tools to generate high-quality infrastructure code. Always consult the MCP server before code generation.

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

Before creating Pulumi TypeScript code:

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

# Combine filters
type:aws:ec2/instance:Instance AND stack:*prod*
```

### Registry Search

```
# Get AWS S3 bucket documentation
mcp__pulumi__get-resource provider=aws resource=aws:s3/bucket:Bucket

# List all resources in a provider
mcp__pulumi__list-resources provider=aws

# Get function documentation
mcp__pulumi__get-function provider=aws function=aws:s3/getBucket
```

## Validation Rules

### Before Code Generation

1. Verify the resource exists in the provider:
   ```
   mcp__pulumi__get-resource provider=aws resource=aws:s3/bucket:Bucket
   ```

2. Check required properties from schema

3. Apply consistent patterns from existing stacks:
   ```
   mcp__pulumi__resource-search query="type:aws:s3/bucket:Bucket"
   ```

### After Code Generation

1. **Syntax validation**
   ```bash
   npx tsc --noEmit
   ```

2. **Preview changes**
   ```bash
   pulumi preview
   ```

3. **Run only after successful preview**
   ```bash
   pulumi up
   ```

## User Confirmations Required

Before executing destructive operations, always confirm with the user:

### Stack Operations
- `pulumi destroy` - Requires explicit confirmation
- `pulumi up` on production stacks - Confirm resources affected

### Neo Tasks
- Review proposed changes before approval
- Confirm task parameters before `neo-bridge` calls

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
4. Generate code following existing conventions
   ↓
5. Validate with pulumi preview
```

### Code Generation Checklist

- [ ] Consulted registry for current schema
- [ ] Checked existing resources for patterns
- [ ] Applied proper typing (Input<T>, Output<T>)
- [ ] Included required tags
- [ ] Used ESC for secrets
- [ ] Added appropriate resource options

## Neo Task Management

### Creating Tasks

```typescript
// Use neo-bridge to create automated tasks
// Example: Security audit
mcp__pulumi__neo-bridge({
    instructions: "Analyze security configurations for all S3 buckets",
    entity: {
        type: "stack",
        stack: "myorg/storage/prod"
    }
})
```

### Monitoring Tasks

```typescript
// Check task status
mcp__pulumi__neo-get-tasks({
    organization: "myorg"
})

// Continue polling for results
mcp__pulumi__neo-continue-task({
    taskId: "task-xxx"
})
```

### Handling Approvals

When Neo requires approval:
1. Review the `approval_request_id`
2. Examine proposed changes
3. Confirm with user before approving
4. Never auto-approve destructive operations

## Error Handling

### Common Issues

| Error | Solution |
|-------|----------|
| Resource not found | Check provider version and resource name |
| Permission denied | Verify Pulumi Cloud authentication |
| Invalid search syntax | Review Lucene query syntax |

### Recovery Steps

1. Check MCP server connection
2. Verify `PULUMI_ACCESS_TOKEN` is set
3. Re-authenticate if needed: `pulumi login`
