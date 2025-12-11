# Pulumi IDP Best Practices with Neo

## Overview

Best practices for using Pulumi Neo in Internal Developer Platform (IDP) workflows, based on the four foundational factors: Templates, Components, Environments, and Policies.

## Neo in the IDP Context

Pulumi Neo enhances IDP workflows by providing AI-powered automation for:
- Template customization and generation
- Component discovery and recommendations
- Environment configuration analysis
- Policy compliance checking

## The Four Factors with Neo

### 1. Templates with Neo

Use Neo to help create and customize templates.

**Task Examples:**

```
"Analyze our existing EKS deployments and suggest a standardized
template that captures our common patterns and security requirements"
```

```
"Review the aws-typescript template and customize it to include:
- Our standard tagging policy
- VPC configuration for our network architecture
- ESC environment linking for secrets"
```

**Best Practices:**
- Ask Neo to analyze existing infrastructure before creating templates
- Use Neo to validate template compliance with policies
- Request Neo to document template configurations

### 2. Components with Neo

Leverage Neo for component discovery, analysis, and recommendations.

**Discovery Tasks:**

```
"Search the Pulumi Registry for S3 bucket components that include:
- Encryption at rest
- Versioning
- Public access blocking
Compare options and recommend the best fit for our compliance requirements"
```

**Analysis Tasks:**

```
"Analyze our custom VpcNetwork component for:
- Security best practices
- Cost optimization opportunities
- Compliance with CIS benchmarks
Suggest improvements"
```

**Composition Tasks:**

```
"Design a component that combines:
- EKS cluster
- RDS database
- ElastiCache
With proper network isolation and security groups"
```

### 3. Environments with Neo

Use Neo to manage and optimize ESC environments.

**Configuration Analysis:**

```
"Review our ESC environment hierarchy:
- org/shared/base
- org/aws/oidc-prod
- org/app/prod

Check for:
- Redundant configurations
- Missing security settings
- OIDC best practices"
```

**Secret Management:**

```
"Audit our ESC environments for:
- Secrets that should use external providers
- Hardcoded values that should be dynamic
- Missing environment variable mappings"
```

**Environment Organization:**

```
"Our team has 15 microservices. Recommend an ESC environment
structure that:
- Minimizes duplication
- Enables service-specific overrides
- Supports dev/staging/prod lifecycle"
```

### 4. Policies with Neo

Leverage Neo for policy analysis and enforcement.

**Compliance Checking:**

```
"Scan all S3 buckets in the production stack for:
- Public access violations
- Missing encryption
- Logging configuration
Map findings to CIS AWS Foundations Benchmark"
```

**Policy Recommendations:**

```
"Based on our current infrastructure, recommend CrossGuard policies for:
- Cost control (budget limits, instance types)
- Security (encryption, network isolation)
- Operational (tagging, naming conventions)"
```

**Violation Remediation:**

```
"We have 12 policy violations in the staging stack.
For each violation:
1. Explain the risk
2. Propose a fix
3. Estimate impact of the change
Wait for approval before making changes"
```

## Neo Workflow Patterns

### IDP Onboarding

```
"A new team needs infrastructure for a Node.js API service.
Using our IDP patterns:
1. Recommend the appropriate template
2. Configure ESC environments (dev, staging, prod)
3. Set up policy pack assignment
4. Create initial stack with secure defaults"
```

### Compliance Audit

```
"Perform a comprehensive IDP compliance audit:

1. Templates: Check all templates follow current security standards
2. Components: Verify custom components have proper input validation
3. Environments: Audit ESC for secret exposure risks
4. Policies: Confirm all production stacks have mandatory policies

Generate a report with findings and remediation priority"
```

### Cost Optimization

```
"Analyze our IDP for cost optimization:

1. Find underutilized resources across all stacks
2. Identify components that could share infrastructure
3. Recommend ESC configurations for right-sizing
4. Suggest policies to prevent cost overruns

Prioritize by potential monthly savings"
```

### Security Hardening

```
"Harden our IDP security posture:

1. Audit all stacks for public exposure
2. Check OIDC configurations in ESC
3. Verify encryption settings across components
4. Review IAM policies for least privilege
5. Check for missing security policies

Create a prioritized remediation plan"
```

## Best Practices for Neo in IDP

### Task Design

1. **Be Specific** - Reference exact stacks, components, or environments
2. **Set Boundaries** - Specify read-only for analysis tasks
3. **Request Approval** - Always require confirmation for changes

### Safety Guidelines

| Operation | Recommendation |
|-----------|----------------|
| Template analysis | Safe - read-only |
| Component creation | Review before apply |
| Environment changes | Require approval |
| Policy enforcement | Test in dev first |

### Integration Points

```
┌─────────────────────────────────────────────────────────┐
│                    Developer Portal                      │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                      Pulumi Neo                          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │Templates│ │Components│ │   ESC   │ │Policies │       │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   Cloud Infrastructure                   │
│      AWS        Azure        GCP        Kubernetes       │
└─────────────────────────────────────────────────────────┘
```

## Summary

| IDP Factor | Neo Use Case | Key Benefit |
|------------|--------------|-------------|
| Templates | Generation & customization | Faster onboarding |
| Components | Discovery & analysis | Best practice adoption |
| Environments | Audit & optimization | Security & efficiency |
| Policies | Compliance & remediation | Governance at scale |
