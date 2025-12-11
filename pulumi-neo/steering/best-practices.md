# Pulumi Neo Best Practices

## Overview

Guidelines for using Pulumi Neo effectively and safely for infrastructure automation.

## Writing Effective Instructions

### Be Specific

**Good:**
```
"Analyze all S3 buckets in the prod stack for:
1. Public access settings
2. Encryption configuration
3. Lifecycle policies
Report findings with severity levels."
```

**Avoid:**
```
"Check S3 security"
```

### Provide Context

Always include relevant information:
- Target environment (prod, staging, dev)
- Specific resources or resource types
- Expected outcomes or constraints

### One Objective Per Task

Break complex operations into focused tasks:

```
# Instead of:
"Set up a complete monitoring stack with Prometheus, Grafana,
alerting rules, and dashboards"

# Do:
Task 1: "Create Prometheus deployment with persistent storage"
Task 2: "Deploy Grafana with authentication configured"
Task 3: "Set up alerting rules for critical metrics"
Task 4: "Create dashboards for key services"
```

## Safety Guidelines

### Review Before Approving

**Always:**
- Read the complete change description
- Verify affected resources
- Check for unintended modifications
- Understand rollback options

**Never:**
- Auto-approve without review
- Approve changes you don't understand
- Skip review for "simple" changes

### Environment Awareness

```
# Explicit environment targeting
"In the STAGING environment, upgrade the EKS cluster to 1.28"

# Not:
"Upgrade the EKS cluster to 1.28"
```

### Destructive Operations

For operations that delete or replace resources:

1. **Request preview first**
   ```
   "Show me what would be deleted if we remove unused security groups"
   ```

2. **Verify scope**
   ```
   "Confirm: This will only affect security groups with no attached ENIs
   in the staging stack, correct?"
   ```

3. **Execute with caution**
   ```
   "Proceed with removing the 3 unused security groups identified"
   ```

## Task Patterns

### Analysis Pattern

```
instructions: "Perform a cost analysis:
- Identify underutilized EC2 instances (CPU < 10% avg)
- Find unattached EBS volumes
- List idle load balancers
- Recommend right-sizing options
Output as a prioritized list by potential savings."

entity: { type: "stack", stack: "myorg/compute/prod" }
```

### Remediation Pattern

```
instructions: "Fix the identified security issues:
1. Enable S3 bucket encryption (AES-256)
2. Block public access on all buckets
3. Enable access logging to central audit bucket

Wait for my approval before making changes."

entity: { type: "stack", stack: "myorg/storage/prod" }
```

### Migration Pattern

```
instructions: "Plan migration of RDS instances to encrypted storage:
1. Identify all unencrypted RDS instances
2. Assess downtime requirements for each
3. Create step-by-step migration plan
4. Do NOT execute - only plan and report"

entity: { type: "stack", stack: "myorg/databases/prod" }
```

## Error Handling

### When Tasks Fail

1. **Check the error message** - Usually indicates the root cause
2. **Verify permissions** - IAM roles may lack needed access
3. **Check resource state** - Resources may have changed since task started
4. **Reset if needed** - Use `neo-reset-conversation` for fresh context

### Retry Strategy

```
# If task times out
"The previous task timed out. Let's break it down:
First, just list all the affected resources."

# If permission denied
"I see a permission error. Can you verify IAM access
for modifying RDS instances?"

# If resources changed
"Resources seem to have changed. Please re-analyze
the current state before proceeding."
```

## Integration Patterns

### With CI/CD

```yaml
# GitHub Actions example
- name: Security Scan with Neo
  run: |
    # Create analysis task
    TASK_ID=$(pulumi-neo create-task \
      --instructions "Scan for security vulnerabilities" \
      --stack myorg/app/staging)

    # Wait for completion
    pulumi-neo wait-task --id $TASK_ID --timeout 300

    # Check results
    pulumi-neo get-results --id $TASK_ID
```

### With PR Reviews

```
"For PR #123, analyze:
1. Security implications of changes
2. Cost impact estimates
3. Compliance with our tagging policy
4. Potential breaking changes

Format as a PR comment."
```

## Performance Tips

### Scope Appropriately

```
# Scoped to specific resource type - faster
"Analyze S3 buckets for encryption settings"

# Entire stack - slower
"Analyze all resources for security issues"
```

### Use Filters

```
# Filtered query
"Find EC2 instances tagged Environment=production with public IPs"

# Unfiltered - may timeout
"Find all resources with issues"
```

### Monitor Long-Running Tasks

For tasks expected to take time:

```
# Start task
mcp__pulumi__neo-bridge({ instructions: "..." })

# Periodically check
mcp__pulumi__neo-continue-task({ taskId: "..." })
```

## Summary Checklist

- [ ] Write specific, focused instructions
- [ ] Include appropriate entity context
- [ ] Review all changes before approving
- [ ] Be explicit about target environments
- [ ] Break complex tasks into steps
- [ ] Handle errors gracefully
- [ ] Never auto-approve destructive changes
- [ ] Monitor long-running tasks
