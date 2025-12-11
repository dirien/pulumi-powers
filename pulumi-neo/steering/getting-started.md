# Getting Started with Pulumi Neo

## Overview

Pulumi Neo is an AI agent designed for platform engineers, enabling infrastructure management through natural language conversations.

## Trigger

Activate when users request:
- "Use Pulumi Neo"
- "Automate infrastructure with Neo"
- "Create a Neo task"
- "Ask Neo to analyze/modify/create infrastructure"

## Prerequisites

### Required Setup

1. **Pulumi Cloud Account**
   - Active Pulumi Cloud subscription with Neo access
   - Organization membership with appropriate permissions

2. **Authentication**
   - `PULUMI_ACCESS_TOKEN` environment variable set
   - Or authenticated via `pulumi login`

3. **MCP Server**
   - Pulumi MCP server connected and authenticated
   - OAuth flow completed through browser

### Verify Access

```bash
# Check Pulumi login
pulumi whoami -v

# Verify organization access
pulumi org list
```

## What Neo Can Do

### Infrastructure Analysis

```
"Analyze the security configuration of our production S3 buckets"
"Review IAM policies for least privilege compliance"
"Check for exposed resources in the staging stack"
```

### Infrastructure Modifications

```
"Upgrade the Kubernetes cluster to version 1.28"
"Add encryption at rest to all RDS instances"
"Enable versioning on S3 buckets tagged with 'data-retention'"
```

### Complex Workflows

```
"Create a new VPC with public and private subnets across 3 AZs"
"Set up a CI/CD pipeline for the application stack"
"Migrate resources from us-east-1 to eu-west-1"
```

## Creating Your First Task

### Basic Task Creation

Use the MCP `neo-bridge` tool to create tasks:

```
Create a task to analyze security configurations for the production stack
```

The MCP tool will:
1. Create the task with your instructions
2. Attach relevant entity context
3. Return a task ID for monitoring

### Monitoring Task Progress

```
Check the status of my Neo tasks
```

Use `neo-get-tasks` to list all tasks and their statuses.

### Task Lifecycle

```
┌─────────┐     ┌─────────┐     ┌────────────────────┐
│ pending │ ──► │ running │ ──► │ waiting_for_approval│
└─────────┘     └─────────┘     └────────────────────┘
                                          │
                    ┌─────────────────────┤
                    ▼                     ▼
              ┌───────────┐         ┌──────────┐
              │ completed │         │  failed  │
              └───────────┘         └──────────┘
```

## Entity Context

Neo works best when given context about what infrastructure to operate on:

### Stack Context

```
Analyze the myorg/myproject/prod stack for security issues
```

### Repository Context

```
Review the infrastructure code in the main branch of my-infra-repo
```

### Pull Request Context

```
Check if PR #123 introduces any security vulnerabilities
```

## Quick Reference

| Action | Example |
|--------|---------|
| Create task | "Create a Neo task to upgrade EKS cluster" |
| Check status | "What's the status of my Neo tasks?" |
| Continue task | "Continue monitoring task-xyz" |
| Reset context | "Reset the Neo conversation" |

## Next Steps

After getting started:
1. Learn about [Task Management](./task-management.md)
2. Understand [Entity Context](./entity-context.md)
3. Review [Best Practices](./best-practices.md)
4. Explore [MCP Usage](./mcp-usage.md)
