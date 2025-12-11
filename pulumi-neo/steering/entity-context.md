# Pulumi Neo Entity Context

## Overview

Entity context provides Neo with information about what infrastructure to operate on. Proper context ensures Neo can access the right resources and make accurate recommendations.

## Entity Types

### Stack Context

Reference a Pulumi stack for infrastructure operations:

```json
{
    "type": "stack",
    "stack": "myorg/myproject/prod"
}
```

**Use Cases:**
- Analyzing deployed resources
- Modifying existing infrastructure
- Comparing stack configurations

**Stack Format:**
```
<organization>/<project>/<stack>
```

**Examples:**
```
myorg/website/prod
myorg/api-service/staging
myorg/shared-infra/dev
```

### Repository Context

Reference a code repository for infrastructure-as-code analysis:

```json
{
    "type": "repository",
    "repository": {
        "owner": "myorg",
        "name": "infrastructure",
        "branch": "main"
    }
}
```

**Use Cases:**
- Reviewing infrastructure code
- Suggesting improvements
- Checking for best practice violations

### Pull Request Context

Reference a specific PR for change review:

```json
{
    "type": "pull_request",
    "pullRequest": {
        "owner": "myorg",
        "repo": "infrastructure",
        "number": 123
    }
}
```

**Use Cases:**
- Security review of proposed changes
- Impact analysis
- Compliance checks

### Policy Issue Context

Reference a specific policy violation:

```json
{
    "type": "policy_issue",
    "policyIssue": {
        "id": "policy-violation-id"
    }
}
```

**Use Cases:**
- Understanding policy failures
- Remediating compliance issues
- Implementing fixes

## Context Selection Guide

### When to Use Stack Context

Use stack context when:
- Operating on deployed resources
- Querying current infrastructure state
- Making changes to running infrastructure

```
"Analyze the production stack for cost optimization opportunities"

Entity: stack → myorg/platform/prod
```

### When to Use Repository Context

Use repository context when:
- Reviewing infrastructure code patterns
- Suggesting code improvements
- Static analysis of IaC files

```
"Review the networking module for AWS best practices"

Entity: repository → infrastructure repo, main branch
```

### When to Use PR Context

Use PR context when:
- Reviewing proposed infrastructure changes
- Pre-merge security scanning
- Impact assessment before deployment

```
"Check if PR #45 introduces any security risks"

Entity: pull_request → PR #45 in infrastructure repo
```

## Multiple Contexts

Neo can work with multiple contexts in complex scenarios:

```
"Compare the S3 bucket configurations between staging and production"

Contexts:
1. stack → myorg/storage/staging
2. stack → myorg/storage/prod
```

## Context Best Practices

### Be Specific

```
# Good - specific stack
"Analyze myorg/api-service/prod for security issues"

# Less effective - no context
"Analyze for security issues"
```

### Match Context to Task

| Task Type | Best Context |
|-----------|--------------|
| Resource analysis | Stack |
| Code review | Repository |
| Change review | Pull Request |
| Policy fix | Policy Issue |

### Verify Context Before Modifications

Before making changes, always confirm:
1. Correct organization
2. Correct project/repository
3. Correct stack/branch
4. Correct scope (single resource vs all resources)

## Cross-Stack Operations

For tasks spanning multiple stacks:

```
instructions: "Audit network connectivity between the VPC stack
and the application stack. Verify security groups allow
necessary traffic while blocking unnecessary access."

// Neo will analyze both stacks in the context
entity: {
    type: "stack",
    stack: "myorg/network/prod"
}
```

Neo can automatically discover related stacks through:
- Stack references
- Resource dependencies
- Shared tags

## Context Troubleshooting

### "Stack not found"

- Verify stack name format: `org/project/stack`
- Check organization membership
- Ensure stack exists: `pulumi stack ls`

### "Repository access denied"

- Verify GitHub/GitLab integration
- Check repository permissions
- Confirm branch exists

### "No resources in context"

- Stack may be empty or not deployed
- Check stack outputs: `pulumi stack output`
- Verify deployment succeeded
