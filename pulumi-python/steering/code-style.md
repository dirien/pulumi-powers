# Pulumi Python Code Style Guide

## Overview

This guide establishes conventions for writing consistent, maintainable Pulumi Python infrastructure code.

## Project Structure

Recommended directory layout:

```
project/
├── Pulumi.yaml              # Project metadata
├── Pulumi.dev.yaml          # Dev stack config
├── Pulumi.prod.yaml         # Prod stack config
├── requirements.txt         # Dependencies (pip)
├── pyproject.toml           # Dependencies (poetry/uv)
├── __main__.py              # Main entry point
├── config.py                # Configuration helpers
├── components/              # Reusable components
│   ├── __init__.py
│   ├── vpc.py
│   └── cluster.py
└── resources/               # Resource definitions
    ├── __init__.py
    ├── networking.py
    └── compute.py
```

## Naming Conventions

### Resources

Use descriptive, lowercase names with hyphens:

```python
# Good
bucket = aws.s3.Bucket("data-bucket", ...)
instance = aws.ec2.Instance("web-server", ...)

# Avoid
bucket = aws.s3.Bucket("Bucket1", ...)
instance = aws.ec2.Instance("myInstance", ...)
```

### Variables and Functions

Use snake_case for variables and functions:

```python
instance_type = "t3.micro"
subnet_ids = vpc.private_subnet_ids

def create_security_group(name: str, vpc_id: pulumi.Input[str]) -> aws.ec2.SecurityGroup:
    ...
```

### Component Resources

Use PascalCase for class names:

```python
class VpcNetwork(pulumi.ComponentResource):
    ...

class KubernetesCluster(pulumi.ComponentResource):
    ...
```

## Code Organization

### Imports

Order imports consistently:

```python
# 1. Standard library
from typing import Optional, Sequence

# 2. Pulumi core
import pulumi
from pulumi import Config, Output, ResourceOptions

# 3. Cloud providers (alphabetically)
import pulumi_aws as aws
import pulumi_azure_native as azure
import pulumi_gcp as gcp

# 4. Other Pulumi packages
import pulumi_docker as docker
import pulumi_kubernetes as k8s

# 5. Local modules
from components.vpc import VpcNetwork
from config import get_config
```

### Resource Definitions

Order resource properties consistently:

```python
bucket = aws.s3.Bucket(
    "data-bucket",
    # 1. Required properties first
    bucket="my-unique-bucket-name",

    # 2. Optional configuration
    acl="private",
    versioning=aws.s3.BucketVersioningArgs(
        enabled=True,
    ),

    # 3. Tags last
    tags={
        "Environment": pulumi.get_stack(),
        "Project": pulumi.get_project(),
        "ManagedBy": "Pulumi",
    },

    # 4. Resource options
    opts=pulumi.ResourceOptions(
        protect=True,
        depends_on=[other_resource],
    ),
)
```

## Python Patterns

### Type Hints

Use type hints for better IDE support:

```python
from typing import Optional, Sequence
import pulumi
from pulumi import Input, Output

def create_vpc(
    name: str,
    cidr_block: Input[str],
    availability_zones: Input[Sequence[str]],
    enable_nat: bool = True,
) -> aws.ec2.Vpc:
    ...
```

### Configuration Access

Use typed configuration:

```python
config = pulumi.Config()

# Type-safe config access
instance_type = config.get("instance_type") or "t3.micro"
instance_count = config.get_int("instance_count") or 1
enable_monitoring = config.get_bool("enable_monitoring") or True

# Required secrets
db_password = config.require_secret("db_password")
```

### Output Transformations

Use `.apply()` for single outputs:

```python
bucket_arn = bucket.arn.apply(lambda arn: f"{arn}/*")
```

Use `pulumi.Output.all()` for multiple outputs:

```python
connection_string = pulumi.Output.all(
    db.endpoint,
    db.port,
    db.name
).apply(lambda args: f"postgresql://{args[0]}:{args[1]}/{args[2]}")
```

### Component Resources

Structure components properly:

```python
from typing import Optional, Mapping
import pulumi
from pulumi import Input, Output, ResourceOptions
import pulumi_aws as aws


@pulumi.input_type
class VpcNetworkArgs:
    def __init__(
        self,
        cidr_block: Input[str],
        availability_zones: Input[Sequence[str]],
        enable_nat_gateway: Optional[Input[bool]] = None,
        tags: Optional[Input[Mapping[str, Input[str]]]] = None,
    ):
        self.cidr_block = cidr_block
        self.availability_zones = availability_zones
        self.enable_nat_gateway = enable_nat_gateway
        self.tags = tags


class VpcNetwork(pulumi.ComponentResource):
    vpc_id: Output[str]
    public_subnet_ids: Output[Sequence[str]]
    private_subnet_ids: Output[Sequence[str]]

    def __init__(
        self,
        name: str,
        args: VpcNetworkArgs,
        opts: Optional[ResourceOptions] = None,
    ):
        super().__init__("custom:network:VpcNetwork", name, {}, opts)

        # Create VPC
        self.vpc = aws.ec2.Vpc(
            f"{name}-vpc",
            cidr_block=args.cidr_block,
            enable_dns_hostnames=True,
            tags=args.tags,
            opts=ResourceOptions(parent=self),
        )

        self.vpc_id = self.vpc.id

        # ... create subnets ...

        self.register_outputs({
            "vpc_id": self.vpc_id,
            "public_subnet_ids": self.public_subnet_ids,
            "private_subnet_ids": self.private_subnet_ids,
        })
```

### Conditional Resources

Use ternary for conditional creation:

```python
nat_gateway = (
    aws.ec2.NatGateway("nat-gateway", ...)
    if enable_nat_gateway
    else None
)
```

Use list comprehensions for multiple resources:

```python
subnets = [
    aws.ec2.Subnet(
        f"subnet-{i}",
        vpc_id=vpc.id,
        availability_zone=az,
        cidr_block=f"10.0.{i}.0/24",
    )
    for i, az in enumerate(availability_zones)
]
```

## Stack References

Access outputs from other stacks:

```python
network_stack = pulumi.StackReference("myorg/network/prod")
vpc_id = network_stack.get_output("vpc_id")
subnet_ids = network_stack.get_output("subnet_ids")
```

## Dictionary vs Args Classes

Both patterns are valid:

```python
# Using Args class (recommended for type safety)
bucket = aws.s3.Bucket(
    "bucket",
    versioning=aws.s3.BucketVersioningArgs(enabled=True),
)

# Using dictionary (simpler for dynamic config)
bucket = aws.s3.Bucket(
    "bucket",
    versioning={"enabled": True},
)
```

## Best Practices

1. **Always tag resources** with Environment, Project, and ManagedBy
2. **Use ESC for secrets** instead of stack config files
3. **Enable resource protection** for stateful resources
4. **Run `pulumi preview`** before every `pulumi up`
5. **Export meaningful outputs** for cross-stack references
6. **Use component resources** for reusable infrastructure patterns
7. **Add type hints** for better IDE support and documentation
8. **Use `@pulumi.input_type`** for component arguments
