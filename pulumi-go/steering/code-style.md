# Pulumi Go Code Style Guide

## Overview

This guide establishes conventions for writing consistent, maintainable Pulumi Go infrastructure code.

## Project Structure

Recommended directory layout:

```
project/
├── Pulumi.yaml              # Project metadata
├── Pulumi.dev.yaml          # Dev stack config
├── Pulumi.prod.yaml         # Prod stack config
├── go.mod                   # Go module
├── go.sum                   # Dependency checksums
├── main.go                  # Main entry point
├── config.go                # Configuration helpers
├── components/              # Reusable components
│   ├── vpc.go
│   └── cluster.go
└── resources/               # Resource definitions
    ├── networking.go
    └── compute.go
```

## Naming Conventions

### Resources

Use descriptive, lowercase names with hyphens:

```go
// Good
bucket, err := s3.NewBucket(ctx, "data-bucket", &s3.BucketArgs{...})
instance, err := ec2.NewInstance(ctx, "web-server", &ec2.InstanceArgs{...})

// Avoid
bucket, err := s3.NewBucket(ctx, "Bucket1", &s3.BucketArgs{...})
instance, err := ec2.NewInstance(ctx, "myInstance", &ec2.InstanceArgs{...})
```

### Variables and Functions

Use Go standard naming (camelCase for private, PascalCase for exported):

```go
// Private
var instanceType = "t3.micro"
func createSecurityGroup(ctx *pulumi.Context, name string) (*ec2.SecurityGroup, error) {...}

// Exported
var DefaultInstanceType = "t3.micro"
func NewVpcNetwork(ctx *pulumi.Context, name string, args *VpcArgs) (*VpcNetwork, error) {...}
```

### Component Resources

Use PascalCase for struct types:

```go
type VpcNetwork struct {
	pulumi.ResourceState
	VpcId            pulumi.StringOutput
	PublicSubnetIds  pulumi.StringArrayOutput
	PrivateSubnetIds pulumi.StringArrayOutput
}

type KubernetesCluster struct {
	pulumi.ResourceState
	ClusterName pulumi.StringOutput
	Kubeconfig  pulumi.StringOutput
}
```

## Code Organization

### Imports

Order imports in groups:

```go
import (
	// Standard library
	"fmt"

	// Pulumi core
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi/config"

	// Cloud providers (alphabetically)
	"github.com/pulumi/pulumi-aws/sdk/v6/go/aws"
	"github.com/pulumi/pulumi-aws/sdk/v6/go/aws/ec2"
	"github.com/pulumi/pulumi-aws/sdk/v6/go/aws/s3"

	// Other Pulumi packages
	"github.com/pulumi/pulumi-docker/sdk/v4/go/docker"

	// Local packages
	"myproject/components"
)
```

### Resource Definitions

Order resource properties consistently:

```go
bucket, err := s3.NewBucket(ctx, "data-bucket", &s3.BucketArgs{
	// 1. Required properties first
	Bucket: pulumi.String("my-unique-bucket-name"),

	// 2. Optional configuration
	Acl: pulumi.String("private"),
	Versioning: &s3.BucketVersioningArgs{
		Enabled: pulumi.Bool(true),
	},

	// 3. Tags last
	Tags: pulumi.StringMap{
		"Environment": pulumi.String(ctx.Stack()),
		"Project":     pulumi.String(ctx.Project()),
		"ManagedBy":   pulumi.String("Pulumi"),
	},
}, pulumi.Protect(true), pulumi.DependsOn([]pulumi.Resource{otherResource}))
```

## Go Patterns

### Error Handling

Always handle errors explicitly:

```go
func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		bucket, err := s3.NewBucket(ctx, "my-bucket", &s3.BucketArgs{})
		if err != nil {
			return fmt.Errorf("failed to create bucket: %w", err)
		}

		ctx.Export("bucketName", bucket.ID())
		return nil
	})
}
```

### Configuration Access

Use typed configuration:

```go
func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		cfg := config.New(ctx, "")

		// Type-safe config access
		instanceType := cfg.Get("instanceType")
		if instanceType == "" {
			instanceType = "t3.micro"
		}

		instanceCount := cfg.GetInt("instanceCount")
		if instanceCount == 0 {
			instanceCount = 1
		}

		// Required secrets
		dbPassword := cfg.RequireSecret("dbPassword")

		return nil
	})
}
```

### Output Transformations

Use `ApplyT` for single outputs:

```go
bucketArn := bucket.Arn.ApplyT(func(arn string) string {
	return fmt.Sprintf("%s/*", arn)
}).(pulumi.StringOutput)
```

Use `pulumi.All` for multiple outputs:

```go
connectionString := pulumi.All(db.Endpoint, db.Port, db.Name).ApplyT(
	func(args []interface{}) string {
		endpoint := args[0].(string)
		port := args[1].(int)
		name := args[2].(string)
		return fmt.Sprintf("postgresql://%s:%d/%s", endpoint, port, name)
	},
).(pulumi.StringOutput)
```

### Component Resources

Structure components properly:

```go
type VpcArgs struct {
	CidrBlock         pulumi.StringInput
	AvailabilityZones pulumi.StringArrayInput
	EnableNatGateway  pulumi.BoolInput
	Tags              pulumi.StringMapInput
}

type VpcNetwork struct {
	pulumi.ResourceState

	VpcId            pulumi.StringOutput      `pulumi:"vpcId"`
	PublicSubnetIds  pulumi.StringArrayOutput `pulumi:"publicSubnetIds"`
	PrivateSubnetIds pulumi.StringArrayOutput `pulumi:"privateSubnetIds"`
}

func NewVpcNetwork(ctx *pulumi.Context, name string, args *VpcArgs, opts ...pulumi.ResourceOption) (*VpcNetwork, error) {
	component := &VpcNetwork{}
	err := ctx.RegisterComponentResource("custom:network:VpcNetwork", name, component, opts...)
	if err != nil {
		return nil, err
	}

	// Create VPC
	vpc, err := ec2.NewVpc(ctx, fmt.Sprintf("%s-vpc", name), &ec2.VpcArgs{
		CidrBlock:          args.CidrBlock,
		EnableDnsHostnames: pulumi.Bool(true),
		Tags:               args.Tags,
	}, pulumi.Parent(component))
	if err != nil {
		return nil, fmt.Errorf("failed to create VPC: %w", err)
	}

	component.VpcId = vpc.ID().ToStringOutput()

	// Register outputs
	ctx.RegisterResourceOutputs(component, pulumi.Map{
		"vpcId":            component.VpcId,
		"publicSubnetIds":  component.PublicSubnetIds,
		"privateSubnetIds": component.PrivateSubnetIds,
	})

	return component, nil
}
```

### Conditional Resources

Use if statements for conditional creation:

```go
var natGateway *ec2.NatGateway
if enableNatGateway {
	natGateway, err = ec2.NewNatGateway(ctx, "nat-gateway", &ec2.NatGatewayArgs{...})
	if err != nil {
		return err
	}
}
```

Use loops for multiple resources:

```go
var subnets []*ec2.Subnet
for i, az := range availabilityZones {
	subnet, err := ec2.NewSubnet(ctx, fmt.Sprintf("subnet-%d", i), &ec2.SubnetArgs{
		VpcId:            vpc.ID(),
		AvailabilityZone: pulumi.String(az),
		CidrBlock:        pulumi.Sprintf("10.0.%d.0/24", i),
	})
	if err != nil {
		return err
	}
	subnets = append(subnets, subnet)
}
```

## Stack References

Access outputs from other stacks:

```go
networkStack, err := pulumi.NewStackReference(ctx, "myorg/network/prod", nil)
if err != nil {
	return err
}

vpcId := networkStack.GetStringOutput(pulumi.String("vpcId"))
subnetIds := networkStack.GetOutput(pulumi.String("subnetIds"))
```

## Best Practices

1. **Always tag resources** with Environment, Project, and ManagedBy
2. **Use ESC for secrets** instead of stack config files
3. **Enable resource protection** for stateful resources
4. **Run `pulumi preview`** before every `pulumi up`
5. **Export meaningful outputs** for cross-stack references
6. **Use component resources** for reusable infrastructure patterns
7. **Run `go mod tidy`** before deployments
8. **Handle all errors** with descriptive messages
