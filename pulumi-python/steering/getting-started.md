# Getting Started with Pulumi Python

## Trigger

Activate when users request:
- "Get started with Pulumi Python"
- "Create a new Pulumi Python project"
- "Initialize Pulumi infrastructure with Python"
- "Set up Pulumi for AWS/Azure/GCP with Python"

## Interactive Setup Flow

### Step 1: Check Existing Project

Look for existing Pulumi artifacts:
- `Pulumi.yaml` with `runtime: python`
- `requirements.txt` with `pulumi` dependencies
- `pyproject.toml` with pulumi packages
- `__main__.py` in root directory
- `venv/` or `.venv/` virtual environment

If found, ask:
> "I found an existing Pulumi project. Would you like to continue with it or start fresh?"

### Step 2: Select Cloud Provider

Ask the user which cloud provider they want to use:
- **AWS** — `pulumi new aws-python`
- **Azure** — `pulumi new azure-python`
- **GCP** — `pulumi new gcp-python`
- **Kubernetes** — `pulumi new kubernetes-python`
- **Multi-cloud** — `pulumi new python`

Use MCP tools to get provider information:
```
mcp__pulumi__get-type provider=aws
```

### Step 3: Create Foundation Files

Generate the standard project structure:

```
my-project/
├── Pulumi.yaml           # Project configuration
├── Pulumi.dev.yaml       # Stack configuration (dev)
├── requirements.txt      # Python dependencies
├── __main__.py           # Main entry point
├── venv/                 # Virtual environment
└── README.md             # Project documentation
```

**Pulumi.yaml** example:
```yaml
name: my-project
runtime:
  name: python
  options:
    toolchain: pip
    virtualenv: venv
description: Infrastructure as Code with Pulumi Python
```

**__main__.py** template:
```python
"""Pulumi infrastructure program."""
import pulumi

# Infrastructure code here
```

### Step 4: Configure ESC Environment

Recommend ESC for secrets management:

```bash
# Create a new ESC environment
esc env init <org>/dev

# Edit the environment
esc env edit <org>/dev
```

Example ESC configuration:
```yaml
values:
  aws:
    login:
      fn::open::aws-login:
        oidc:
          roleArn: arn:aws:iam::123456789:role/pulumi-oidc
          sessionName: pulumi-esc
  environmentVariables:
    AWS_ACCESS_KEY_ID: ${aws.login.accessKeyId}
    AWS_SECRET_ACCESS_KEY: ${aws.login.secretAccessKey}
    AWS_SESSION_TOKEN: ${aws.login.sessionToken}
  pulumiConfig:
    aws:region: us-west-2
```

Link ESC to stack:
```bash
pulumi config env add <org>/dev
```

### Step 5: Create First Resource

Help users create their first resource using MCP to search documentation:

```python
"""Pulumi infrastructure program."""
import pulumi
import pulumi_aws as aws

# Create an S3 bucket
bucket = aws.s3.Bucket(
    "my-bucket",
    tags={
        "Environment": pulumi.get_stack(),
        "ManagedBy": "Pulumi",
    },
)

# Export the bucket name
pulumi.export("bucket_name", bucket.id)
```

### Step 6: Initialize and Deploy

Guide through deployment:

```bash
# Create virtual environment (if not using poetry/uv)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Preview changes
pulumi preview

# Deploy infrastructure
pulumi up

# View outputs
pulumi stack output
```

## Quick Reference

| Command | Description |
|---------|-------------|
| `pulumi new python` | Create new Python project |
| `pulumi stack init` | Create new stack |
| `pulumi preview` | Preview changes |
| `pulumi up` | Deploy changes |
| `pulumi destroy` | Tear down infrastructure |
| `pulumi stack output` | View stack outputs |
| `pip install -r requirements.txt` | Install dependencies |
| `esc env init` | Create ESC environment |
| `esc run` | Run command with ESC credentials |

## Toolchain Options

Configure in `Pulumi.yaml`:

```yaml
# Using pip (default)
runtime:
  name: python
  options:
    toolchain: pip
    virtualenv: venv

# Using poetry
runtime:
  name: python
  options:
    toolchain: poetry

# Using uv
runtime:
  name: python
  options:
    toolchain: uv
```

## Next Steps

After initial setup, suggest:
1. Add more resources using Registry documentation
2. Create component resources for reusability
3. Set up stack references for multi-stack architectures
4. Configure CI/CD with Pulumi Deployments
5. Implement policy-as-code with CrossGuard
6. Add type hints for better IDE support
