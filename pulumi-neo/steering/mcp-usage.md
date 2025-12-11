# Pulumi Neo MCP Tools Guide

## Overview

The Pulumi MCP server provides dedicated tools for interacting with Pulumi Neo. This guide covers the Neo-specific tools and their usage patterns.

## Neo MCP Tools

### neo-bridge

Create and launch infrastructure automation tasks.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `instructions` | string | Yes | Natural language task description |
| `entity` | object | No | Context object (stack, repo, PR) |

**Example:**
```
mcp__pulumi__neo-bridge({
    instructions: "Analyze security configurations for all S3 buckets",
    entity: {
        type: "stack",
        stack: "myorg/storage/prod"
    }
})
```

**Response:**
```json
{
    "taskId": "task-xxx-yyy-zzz",
    "status": "pending",
    "message": "Task created successfully"
}
```

### neo-get-tasks

List all Neo tasks for an organization.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `organization` | string | Yes | Organization name |

**Example:**
```
mcp__pulumi__neo-get-tasks({
    organization: "myorg"
})
```

**Response:**
```json
{
    "tasks": [
        {
            "id": "task-xxx",
            "status": "running",
            "instructions": "...",
            "createdAt": "2024-01-15T10:00:00Z"
        }
    ]
}
```

### neo-continue-task

Resume or poll a task for updates.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `taskId` | string | Yes | Task ID to continue |

**Example:**
```
mcp__pulumi__neo-continue-task({
    taskId: "task-xxx-yyy-zzz"
})
```

**Response varies by status:**

**Running:**
```json
{
    "status": "running",
    "progress": "Analyzing 15 of 42 resources...",
    "percentComplete": 35
}
```

**Waiting for Approval:**
```json
{
    "status": "waiting_for_approval",
    "approval_request_id": "approval-xxx",
    "proposedChanges": [
        {
            "resource": "aws:s3/bucket:data-bucket",
            "action": "update",
            "changes": ["encryption: none -> AES256"]
        }
    ]
}
```

**Completed:**
```json
{
    "status": "completed",
    "results": {
        "summary": "...",
        "findings": [...]
    }
}
```

### neo-reset-conversation

Reset the Neo conversation context.

**Parameters:** None

**Example:**
```
mcp__pulumi__neo-reset-conversation({})
```

**Use Cases:**
- Clear corrupted context
- Start fresh conversation
- Reset after errors

## Usage Patterns

### Create and Monitor Pattern

```
1. Create task
   mcp__pulumi__neo-bridge({ instructions: "...", entity: {...} })
   → Returns taskId

2. Poll for completion
   mcp__pulumi__neo-continue-task({ taskId: "..." })
   → Returns status and progress

3. Repeat step 2 until status is "completed" or "failed"
```

### Approval Workflow Pattern

```
1. Create modification task
   mcp__pulumi__neo-bridge({
       instructions: "Enable encryption on S3 buckets"
   })

2. Check status
   mcp__pulumi__neo-continue-task({ taskId: "..." })
   → status: "waiting_for_approval"
   → approval_request_id: "approval-xxx"

3. Review proposed changes (shown in response)

4. User approves or rejects through Pulumi Cloud UI

5. Continue monitoring
   mcp__pulumi__neo-continue-task({ taskId: "..." })
   → status: "completed" or "failed"
```

### Error Recovery Pattern

```
1. Task fails
   mcp__pulumi__neo-continue-task({ taskId: "..." })
   → status: "failed"
   → error: "Permission denied for iam:CreateRole"

2. Reset context if corrupted
   mcp__pulumi__neo-reset-conversation({})

3. Create new task with adjusted scope/instructions
   mcp__pulumi__neo-bridge({
       instructions: "Analyze IAM roles (read-only, no modifications)"
   })
```

## Entity Context Reference

### Stack Entity

```json
{
    "type": "stack",
    "stack": "myorg/project/stack"
}
```

### Repository Entity

```json
{
    "type": "repository",
    "repository": {
        "owner": "myorg",
        "name": "repo-name",
        "branch": "main"
    }
}
```

### Pull Request Entity

```json
{
    "type": "pull_request",
    "pullRequest": {
        "owner": "myorg",
        "repo": "repo-name",
        "number": 123
    }
}
```

### Policy Issue Entity

```json
{
    "type": "policy_issue",
    "policyIssue": {
        "id": "violation-id"
    }
}
```

## Best Practices

### Task Instructions

1. **Be specific** - Include exactly what to analyze/modify
2. **Set boundaries** - Specify "read-only" for analysis tasks
3. **Include expectations** - Describe desired output format

### Polling Strategy

```
# Don't poll too frequently
wait 5 seconds between polls for short tasks
wait 30 seconds between polls for long tasks

# Set reasonable timeouts
timeout after 10 minutes for analysis tasks
timeout after 30 minutes for modification tasks
```

### Error Handling

```
# Check for failure status
if (response.status === "failed") {
    log(response.error)
    // Decide: retry, modify, or abort
}

# Handle timeout
if (pollingTime > maxTimeout) {
    log("Task timeout - may still be running")
    // Save taskId for later checking
}
```

## Common Issues

| Issue | Solution |
|-------|----------|
| Task stuck in pending | Check organization permissions |
| Permission denied | Verify IAM/RBAC access for operations |
| Entity not found | Confirm stack/repo exists and is accessible |
| Timeout | Break task into smaller operations |
| Context confusion | Reset conversation and retry |

## Integration Example

```python
import time

# Create task
result = mcp__pulumi__neo_bridge(
    instructions="Analyze production stack security",
    entity={"type": "stack", "stack": "myorg/app/prod"}
)

task_id = result["taskId"]

# Poll until complete
while True:
    status = mcp__pulumi__neo_continue_task(taskId=task_id)

    if status["status"] == "completed":
        print("Results:", status["results"])
        break
    elif status["status"] == "failed":
        print("Error:", status["error"])
        break
    elif status["status"] == "waiting_for_approval":
        print("Approval needed:", status["proposedChanges"])
        # Wait for user approval in UI
        break

    time.sleep(10)  # Poll every 10 seconds
```
