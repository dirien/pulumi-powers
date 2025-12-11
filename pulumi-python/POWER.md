---
name: "pulumi-python"
displayName: "Deploy infrastructure with Pulumi Python"
description: "Build and manage Infrastructure as Code with Pulumi using Python - access Pulumi Cloud, ESC environments, dynamic secrets, OIDC credentials, and the Pulumi Registry"
keywords: ["pulumi", "python", "infrastructure", "iac", "aws", "azure", "gcp", "kubernetes", "esc", "secrets", "oidc", "cloud"]
author: "Pulumi"
---

# Pulumi Python Power

Build cloud infrastructure using Python with Pulumi's modern Infrastructure as Code platform.

## Capabilities

- **Pulumi Cloud Integration**: Manage stacks, deployments, and resources
- **ESC (Environments, Secrets, Configuration)**: Centralized secrets and config management
- **Registry Access**: Search providers, resources, and functions
- **OIDC Authentication**: Dynamic credentials for AWS, Azure, and GCP
- **Neo AI Agent**: Conversational infrastructure management

## Onboarding

When the user asks to get started with Pulumi Python or wants to create a new project:

1. **Check Prerequisites**
   - Verify Python is installed: `python3 --version` (requires Python 3.8+)
   - Check if Pulumi CLI is installed: `pulumi version`
   - Ensure user is logged in: `pulumi whoami`

2. **Project Detection**
   - Look for existing `Pulumi.yaml` with `runtime: python`
   - Check for `requirements.txt` or `pyproject.toml` with pulumi dependencies
   - If found, ask if user wants to continue with existing project or start fresh

3. **Environment Setup**
   - Recommend using Pulumi ESC for secrets management
   - Guide through `esc env init <org>/<env>` for new environments
   - Help configure OIDC for cloud providers when applicable

## Steering Files

- **getting-started** — Interactive setup for new Python projects
- **code-style** — Python conventions and patterns (auto-loads for .py files in Pulumi projects)
- **esc-integration** — ESC environment and secrets management
- **best-practices** — Security, organization, and deployment patterns
- **idp-patterns** — Internal Developer Platform best practices (Templates, Components, Environments, Policies)
- **mcp-usage** — Guidelines for using Pulumi MCP server tools
