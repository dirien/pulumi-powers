# Pulumi Python Best Practices

## Overview

Essential practices for writing secure, maintainable Pulumi Python infrastructure code. These guidelines automatically apply when editing `.py` files in Pulumi projects.

## Security

### Secrets Management

**Do:** Use Pulumi ESC for all secrets

```python
config = pulumi.Config()

# Access secrets from ESC
db_password = config.require_secret("db_password")

# Secrets stay encrypted
db = aws.rds.Instance(
    "database",
    password=db_password,  # Pulumi handles encryption
)
```

**Don't:** Hardcode or commit secrets

```python
# NEVER do this
db_password = "my-secret-password"
api_key = os.environ.get("API_KEY")  # Avoid env vars in code
```

### OIDC Authentication

Prefer OIDC over static credentials:

```yaml
# ESC environment
values:
  aws:
    login:
      fn::open::aws-login:
        oidc:
          roleArn: arn:aws:iam::123456789:role/pulumi-oidc
          sessionName: pulumi-esc
          duration: 1h  # Short-lived credentials
```

### Least Privilege IAM

```python
# Good: Specific permissions
policy = aws.iam.Policy(
    "api-policy",
    policy=bucket.arn.apply(lambda arn: json.dumps({
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Action": ["s3:GetObject", "s3:PutObject"],
            "Resource": f"{arn}/*",
        }],
    })),
)

# Avoid: Wildcard permissions
bad_policy = aws.iam.Policy(
    "bad-policy",
    policy=json.dumps({
        "Statement": [{
            "Effect": "Allow",
            "Action": ["s3:*"],
            "Resource": "*",  # Too permissive
        }],
    }),
)
```

### Resource Protection

Protect stateful resources from accidental deletion:

```python
database = aws.rds.Instance(
    "production-db",
    # ... configuration
    opts=pulumi.ResourceOptions(
        protect=True,  # Prevents accidental deletion
        retain_on_delete=True,  # Keep resource if removed from code
    ),
)
```

## Organization

### Component Resources

Encapsulate related resources:

```python
from typing import Optional, Mapping
import pulumi
from pulumi import Input, Output, ResourceOptions
import pulumi_aws as aws


@pulumi.input_type
class WebAppArgs:
    def __init__(
        self,
        domain: Input[str],
        instance_type: Optional[Input[str]] = None,
        environment: Input[str] = "dev",
    ):
        self.domain = domain
        self.instance_type = instance_type or "t3.micro"
        self.environment = environment


class WebApp(pulumi.ComponentResource):
    url: Output[str]
    instance_id: Output[str]

    def __init__(
        self,
        name: str,
        args: WebAppArgs,
        opts: Optional[ResourceOptions] = None,
    ):
        super().__init__("custom:app:WebApp", name, {}, opts)

        child_opts = ResourceOptions(parent=self)

        # Create all related resources
        sg = aws.ec2.SecurityGroup(
            f"{name}-sg",
            # ...
            opts=child_opts,
        )

        instance = aws.ec2.Instance(
            f"{name}-instance",
            instance_type=args.instance_type,
            # ...
            opts=child_opts,
        )

        self.url = pulumi.Output.concat("https://", args.domain)
        self.instance_id = instance.id

        self.register_outputs({
            "url": self.url,
            "instance_id": self.instance_id,
        })
```

### Stack References

Share outputs between stacks:

```python
# In network stack
pulumi.export("vpc_id", vpc.id)
pulumi.export("private_subnet_ids", [s.id for s in private_subnets])

# In application stack
network_stack = pulumi.StackReference("myorg/network/prod")
vpc_id = network_stack.get_output("vpc_id")
subnet_ids = network_stack.get_output("private_subnet_ids")
```

### Configuration Hierarchy

```
Pulumi.yaml           # Project-level defaults
Pulumi.<stack>.yaml   # Stack-specific overrides
ESC environment       # Secrets and dynamic config
```

## Deployment

### Always Preview First

```bash
# Preview changes before applying
pulumi preview

# Only then deploy
pulumi up
```

### Use Resource Options

```python
resource = aws.ec2.Instance(
    "server",
    # ...
    opts=pulumi.ResourceOptions(
        depends_on=[security_group],
        delete_before_replace=True,
        custom_timeouts=pulumi.CustomTimeouts(
            create="30m",
            delete="20m",
        ),
    ),
)
```

### Staged Rollouts

```bash
# Deploy to dev first
pulumi stack select dev
pulumi up

# Run tests, then promote
pulumi stack select staging
pulumi up

# Finally production
pulumi stack select prod
pulumi up
```

## Resource Tagging

Always tag resources consistently:

```python
default_tags = {
    "Environment": pulumi.get_stack(),
    "Project": pulumi.get_project(),
    "ManagedBy": "Pulumi",
    "Team": "platform",
}

bucket = aws.s3.Bucket("data", tags=default_tags)

# For AWS, use default_tags provider config
provider = aws.Provider(
    "aws",
    default_tags=aws.ProviderDefaultTagsArgs(
        tags=default_tags,
    ),
)
```

## Type Hints

Use type hints for better maintainability:

```python
from typing import Optional, Sequence, Mapping
from pulumi import Input, Output


def create_vpc(
    name: str,
    cidr_block: Input[str],
    availability_zones: Input[Sequence[str]],
    tags: Optional[Input[Mapping[str, Input[str]]]] = None,
) -> aws.ec2.Vpc:
    """Create a VPC with the given configuration."""
    return aws.ec2.Vpc(
        name,
        cidr_block=cidr_block,
        tags=tags,
    )
```

## Virtual Environment Options

Configure in `Pulumi.yaml`:

```yaml
# pip with virtualenv (default)
runtime:
  name: python
  options:
    toolchain: pip
    virtualenv: venv

# poetry
runtime:
  name: python
  options:
    toolchain: poetry

# uv (fast)
runtime:
  name: python
  options:
    toolchain: uv

# Type checking
runtime:
  name: python
  options:
    typechecker: mypy  # or pyright
```

## Testing

### Unit Tests

```python
import pulumi
import pytest


class Mocks(pulumi.runtime.Mocks):
    def new_resource(self, args):
        return [f"{args.name}-id", args.inputs]

    def call(self, args):
        return {}


@pytest.fixture
def pulumi_mocks():
    pulumi.runtime.set_mocks(Mocks())


def test_bucket_created(pulumi_mocks):
    import __main__

    @pulumi.runtime.test
    def check_bucket():
        def check(args):
            assert args[0] is not None

        return pulumi.Output.all(__main__.bucket.id).apply(check)

    check_bucket()
```

## Summary Checklist

- [ ] Use ESC for secrets, never hardcode
- [ ] Enable OIDC for cloud authentication
- [ ] Protect stateful resources
- [ ] Create component resources for reusability
- [ ] Use stack references for cross-stack dependencies
- [ ] Always preview before applying
- [ ] Tag all resources consistently
- [ ] Add type hints for better IDE support
- [ ] Use `@pulumi.input_type` for component arguments
- [ ] Keep virtual environment activated
