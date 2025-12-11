---
name: "pulumi-neo"
displayName: "Manage infrastructure with Pulumi Neo"
description: "AI-powered infrastructure automation with Pulumi Neo - conversational infrastructure management, automated tasks, security analysis, and multi-step cloud workflows"
keywords: ["pulumi", "neo", "ai", "infrastructure", "automation", "agent", "cloud", "aws", "azure", "gcp", "kubernetes"]
author: "Pulumi"
---

# Pulumi Neo Power

Manage cloud infrastructure through conversational AI with Pulumi Neo - an AI agent for platform engineers.

## Capabilities

- **Conversational Infrastructure**: Natural language infrastructure management
- **Automated Tasks**: Create and monitor infrastructure automation tasks
- **Security Analysis**: Analyze security configurations and compliance
- **Multi-Step Workflows**: Execute complex cloud operations
- **Entity Context**: Reference stacks, repos, PRs, and policies

## Onboarding

When the user asks to use Pulumi Neo or wants to automate infrastructure tasks:

1. **Check Prerequisites**
   - Verify Pulumi Cloud account with Neo access
   - Check if `PULUMI_ACCESS_TOKEN` is set
   - Ensure user has organization access: `pulumi whoami -v`

2. **Authentication**
   - Guide through MCP server authentication if needed
   - Verify Neo access in Pulumi Cloud console

3. **Usage Context**
   - Help identify appropriate entity context (stack, repo, PR)
   - Guide through task creation and monitoring

## Steering Files

- **getting-started** — Introduction to Pulumi Neo and task creation
- **task-management** — Creating, monitoring, and managing Neo tasks
- **entity-context** — Using stacks, repos, and PRs as context
- **best-practices** — Guidelines for effective Neo usage
- **idp-patterns** — Using Neo for Internal Developer Platform workflows
- **mcp-usage** — MCP tools for Neo delegation
