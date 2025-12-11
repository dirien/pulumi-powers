# Pulumi ESC Integration for TypeScript

## Overview

Pulumi ESC (Environments, Secrets, and Configuration) provides centralized management of secrets and configuration across all your Pulumi stacks and applications.

## Core Concepts

### Environments vs Stack Config

**Traditional approach (avoid):**
```yaml
# Pulumi.dev.yaml - secrets stored in stack config
config:
  aws:region: us-west-2
  app:dbPassword:
    secure: AAABAxxxxxxxxx...
```

**ESC approach (recommended):**
```yaml
# ESC environment: org/app/dev
values:
  pulumiConfig:
    aws:region: us-west-2
    app:dbPassword:
      fn::secret: "actual-password-here"
```

## Setting Up ESC

### Create Environment

```bash
# Initialize a new environment
esc env init myorg/myapp/dev

# Edit the environment
esc env edit myorg/myapp/dev
```

### Link to Stack

```bash
# Add ESC environment to stack
pulumi config env add myorg/myapp/dev

# Verify linked environments
pulumi config env
```

## Environment Configuration

### Basic Structure

```yaml
values:
  # Static configuration
  app:
    name: my-application
    environment: development

  # Pulumi stack configuration
  pulumiConfig:
    aws:region: us-west-2
    app:instanceType: t3.micro

  # Environment variables
  environmentVariables:
    NODE_ENV: development
    LOG_LEVEL: debug
```

### OIDC Authentication

Configure dynamic cloud credentials:

```yaml
values:
  # AWS OIDC
  aws:
    login:
      fn::open::aws-login:
        oidc:
          roleArn: arn:aws:iam::123456789012:role/pulumi-oidc
          sessionName: pulumi-esc
          duration: 1h

  # Azure OIDC
  azure:
    login:
      fn::open::azure-login:
        oidc:
          clientId: ${AZURE_CLIENT_ID}
          tenantId: ${AZURE_TENANT_ID}
          subscriptionId: ${AZURE_SUBSCRIPTION_ID}

  # GCP OIDC
  gcp:
    login:
      fn::open::gcp-login:
        oidc:
          workloadIdentityProvider: projects/123/locations/global/workloadIdentityPools/pool/providers/provider
          serviceAccount: pulumi@project.iam.gserviceaccount.com

  # Expose credentials as environment variables
  environmentVariables:
    AWS_ACCESS_KEY_ID: ${aws.login.accessKeyId}
    AWS_SECRET_ACCESS_KEY: ${aws.login.secretAccessKey}
    AWS_SESSION_TOKEN: ${aws.login.sessionToken}
    AZURE_CLIENT_ID: ${azure.login.clientId}
    GOOGLE_CREDENTIALS: ${gcp.login.accessToken}
```

### Secrets Management

Retrieve secrets from external providers:

```yaml
values:
  # AWS Secrets Manager
  dbCredentials:
    fn::open::aws-secrets:
      login: ${aws.login}
      get:
        dbPassword:
          secretId: prod/db/password

  # HashiCorp Vault
  vaultSecrets:
    fn::open::vault-secrets:
      address: https://vault.example.com
      login:
        token:
          displayName: pulumi-esc
      read:
        apiKey:
          path: secret/data/api
          field: key

  # 1Password
  onePasswordSecrets:
    fn::open::1password-secrets:
      login:
        serviceAccountToken:
          fn::secret: ${OP_SERVICE_ACCOUNT_TOKEN}
      get:
        sshKey:
          ref: op://vault/item/field

  pulumiConfig:
    app:dbPassword: ${dbCredentials.dbPassword}
    app:apiKey: ${vaultSecrets.apiKey}
```

### Environment Composition

Import from other environments:

```yaml
imports:
  - myorg/shared/base-config
  - myorg/aws/oidc-config

values:
  # Override or extend imported values
  pulumiConfig:
    app:environment: production
```

## Using ESC in TypeScript

### Access Configuration

```typescript
import * as pulumi from "@pulumi/pulumi";

const config = new pulumi.Config();

// These values come from ESC via pulumiConfig
const region = config.require("aws:region");
const instanceType = config.get("instanceType") || "t3.micro";
const dbPassword = config.requireSecret("dbPassword");
```

### ESC Runtime Commands

Run any command with ESC credentials injected:

```bash
# Run pulumi with ESC environment
esc run myorg/myapp/dev -- pulumi up

# Run any command with credentials
esc run myorg/aws/prod -- aws s3 ls

# Run npm scripts
esc run myorg/myapp/dev -- npm run deploy
```

### Access ESC in Scripts

```typescript
import { execSync } from "child_process";

// Get ESC value programmatically
const value = execSync("esc env get myorg/myapp/dev app.name -v").toString().trim();
```

## Environment Versioning

### Create Tagged Versions

```bash
# Tag current state
esc env version tag myorg/myapp/dev v1.0.0

# List versions
esc env version list myorg/myapp/dev

# Use specific version
pulumi config env add myorg/myapp/dev@v1.0.0
```

### Rollback

```bash
# Revert to previous version
esc env version tag myorg/myapp/dev latest --from v1.0.0
```

## Best Practices

1. **Never commit secrets** to stack config files
2. **Use OIDC** for cloud provider authentication
3. **Compose environments** for shared configuration
4. **Version tag** before making changes
5. **Use short-lived credentials** (1h max duration)
6. **Separate environments** by application and stage (org/app/dev, org/app/prod)
7. **Audit access** using Pulumi Cloud audit logs

## Common Patterns

### Multi-Environment Setup

```
myorg/
├── shared/
│   └── base-config          # Common settings
├── aws/
│   ├── oidc-dev             # Dev AWS OIDC
│   └── oidc-prod            # Prod AWS OIDC
└── myapp/
    ├── dev                  # Dev environment (imports shared + aws/oidc-dev)
    ├── staging              # Staging environment
    └── prod                 # Prod environment (imports shared + aws/oidc-prod)
```

### CI/CD Integration

```yaml
# GitHub Actions example
- name: Deploy Infrastructure
  run: esc run ${{ env.ESC_ENV }} -- pulumi up --yes
  env:
    PULUMI_ACCESS_TOKEN: ${{ secrets.PULUMI_ACCESS_TOKEN }}
    ESC_ENV: myorg/myapp/${{ github.ref_name }}
```
