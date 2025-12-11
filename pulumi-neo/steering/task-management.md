# Pulumi Neo Task Management

## Overview

Neo tasks are asynchronous operations that can analyze, plan, or modify infrastructure. Understanding how to create, monitor, and manage tasks is essential for effective Neo usage.

## Task Creation

### Using MCP Tools

Create tasks using the `neo-bridge` MCP tool:

```
mcp__pulumi__neo-bridge({
    instructions: "Analyze security configurations for all S3 buckets",
    entity: {
        type: "stack",
        stack: "myorg/storage/prod"
    }
})
```

### Task Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `instructions` | Yes | Natural language description of the task |
| `entity` | No | Context object (stack, repo, PR) |

### Writing Effective Instructions

**Good Instructions:**
- Specific about what to analyze/modify
- Include relevant constraints
- Mention expected outcomes

```
"Analyze all S3 buckets in the production stack for public access.
Report any buckets with public-read ACL and suggest remediation."
```

**Avoid:**
- Vague requests: "Fix security issues"
- Multiple unrelated tasks in one instruction
- Instructions without entity context for modifications

## Task Statuses

### Status Descriptions

| Status | Description |
|--------|-------------|
| `pending` | Task queued, waiting to start |
| `running` | Task actively processing |
| `waiting_for_approval` | Task requires user confirmation |
| `completed` | Task finished successfully |
| `failed` | Task encountered an error |

### Monitoring Tasks

List all tasks:

```
mcp__pulumi__neo-get-tasks({
    organization: "myorg"
})
```

Get updates on a specific task:

```
mcp__pulumi__neo-continue-task({
    taskId: "task-xxx-yyy-zzz"
})
```

## Approval Workflow

When Neo proposes infrastructure changes, tasks enter `waiting_for_approval` status.

### Approval Process

1. **Review Proposed Changes**
   - Neo provides detailed change description
   - Review affected resources
   - Understand impact of changes

2. **Approval Request**
   - Task includes `approval_request_id`
   - Can approve or reject the changes

3. **After Approval**
   - Neo executes the approved changes
   - Task continues to completion

### Safety Guidelines

- **Always review** proposed changes before approving
- **Never auto-approve** destructive operations
- **Check scope** - ensure changes affect intended resources
- **Verify reversibility** - understand rollback options

## Task Patterns

### Analysis Tasks

```
instructions: "Scan all EC2 instances for:
- Missing tags (Environment, Owner, CostCenter)
- Outdated AMIs (older than 90 days)
- Excessive permissions in attached IAM roles"

entity: {
    type: "stack",
    stack: "myorg/compute/prod"
}
```

### Modification Tasks

```
instructions: "Enable encryption at rest for all RDS instances
that currently have encryption disabled.
Use the default AWS KMS key for each region."

entity: {
    type: "stack",
    stack: "myorg/databases/prod"
}
```

### Multi-Step Tasks

```
instructions: "Create a new staging environment:
1. Clone the VPC configuration from prod
2. Deploy a smaller EKS cluster (2 nodes instead of 5)
3. Set up the same monitoring dashboards
4. Configure auto-scaling policies for cost optimization"

entity: {
    type: "stack",
    stack: "myorg/platform/prod"
}
```

## Error Handling

### Common Failure Reasons

| Error | Solution |
|-------|----------|
| Permission denied | Check IAM/RBAC permissions |
| Resource not found | Verify entity context |
| Invalid instructions | Clarify and retry |
| Timeout | Break into smaller tasks |

### Retry Strategy

1. Check task error message
2. Resolve underlying issue
3. Create new task with adjusted instructions
4. Reset conversation if context is corrupted

```
mcp__pulumi__neo-reset-conversation({})
```

## Best Practices

1. **One objective per task** - Keep tasks focused
2. **Include context** - Always attach relevant entity
3. **Review before approving** - Never skip change review
4. **Monitor progress** - Check task status regularly
5. **Handle failures gracefully** - Investigate and retry
