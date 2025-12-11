# Pulumi Go Best Practices

## Overview

Essential practices for writing secure, maintainable Pulumi Go infrastructure code. These guidelines automatically apply when editing `.go` files in Pulumi projects.

## Security

### Secrets Management

**Do:** Use Pulumi ESC for all secrets

```go
cfg := config.New(ctx, "")

// Access secrets from ESC
dbPassword := cfg.RequireSecret("dbPassword")

// Secrets stay encrypted
db, err := rds.NewInstance(ctx, "database", &rds.InstanceArgs{
    Password: dbPassword, // Pulumi handles encryption
})
```

**Don't:** Hardcode or commit secrets

```go
// NEVER do this
dbPassword := pulumi.String("my-secret-password")
apiKey := os.Getenv("API_KEY") // Avoid env vars in code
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

```go
// Good: Specific permissions
policy, err := iam.NewPolicy(ctx, "api-policy", &iam.PolicyArgs{
    Policy: bucket.Arn.ApplyT(func(arn string) string {
        return fmt.Sprintf(`{
            "Version": "2012-10-17",
            "Statement": [{
                "Effect": "Allow",
                "Action": ["s3:GetObject", "s3:PutObject"],
                "Resource": "%s/*"
            }]
        }`, arn)
    }).(pulumi.StringOutput),
})

// Avoid: Wildcard permissions
badPolicy, _ := iam.NewPolicy(ctx, "bad-policy", &iam.PolicyArgs{
    Policy: pulumi.String(`{
        "Statement": [{
            "Effect": "Allow",
            "Action": ["s3:*"],
            "Resource": "*"
        }]
    }`),
})
```

### Resource Protection

Protect stateful resources from accidental deletion:

```go
database, err := rds.NewInstance(ctx, "production-db", &rds.InstanceArgs{
    // ... configuration
}, pulumi.Protect(true), pulumi.RetainOnDelete(true))
```

## Organization

### Component Resources

Encapsulate related resources:

```go
type WebAppArgs struct {
    Domain       pulumi.StringInput
    InstanceType pulumi.StringInput
    Environment  pulumi.StringInput
}

type WebApp struct {
    pulumi.ResourceState

    URL        pulumi.StringOutput `pulumi:"url"`
    InstanceId pulumi.StringOutput `pulumi:"instanceId"`
}

func NewWebApp(ctx *pulumi.Context, name string, args *WebAppArgs, opts ...pulumi.ResourceOption) (*WebApp, error) {
    component := &WebApp{}
    err := ctx.RegisterComponentResource("custom:app:WebApp", name, component, opts...)
    if err != nil {
        return nil, err
    }

    // Create all related resources with parent
    sg, err := ec2.NewSecurityGroup(ctx, fmt.Sprintf("%s-sg", name), &ec2.SecurityGroupArgs{
        // ...
    }, pulumi.Parent(component))
    if err != nil {
        return nil, fmt.Errorf("failed to create security group: %w", err)
    }

    instance, err := ec2.NewInstance(ctx, fmt.Sprintf("%s-instance", name), &ec2.InstanceArgs{
        InstanceType: args.InstanceType,
        // ...
    }, pulumi.Parent(component))
    if err != nil {
        return nil, fmt.Errorf("failed to create instance: %w", err)
    }

    component.URL = pulumi.Sprintf("https://%s", args.Domain)
    component.InstanceId = instance.ID().ToStringOutput()

    ctx.RegisterResourceOutputs(component, pulumi.Map{
        "url":        component.URL,
        "instanceId": component.InstanceId,
    })

    return component, nil
}
```

### Stack References

Share outputs between stacks:

```go
// In network stack
ctx.Export("vpcId", vpc.ID())
ctx.Export("privateSubnetIds", pulumi.ToStringArray(subnetIds))

// In application stack
networkStack, err := pulumi.NewStackReference(ctx, "myorg/network/prod", nil)
if err != nil {
    return err
}
vpcId := networkStack.GetStringOutput(pulumi.String("vpcId"))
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

```go
resource, err := ec2.NewInstance(ctx, "server", &ec2.InstanceArgs{
    // ...
},
    pulumi.DependsOn([]pulumi.Resource{securityGroup}),
    pulumi.DeleteBeforeReplace(true),
    pulumi.Timeouts(&pulumi.CustomTimeouts{
        Create: "30m",
        Delete: "20m",
    }),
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

```go
defaultTags := pulumi.StringMap{
    "Environment": pulumi.String(ctx.Stack()),
    "Project":     pulumi.String(ctx.Project()),
    "ManagedBy":   pulumi.String("Pulumi"),
    "Team":        pulumi.String("platform"),
}

bucket, err := s3.NewBucket(ctx, "data", &s3.BucketArgs{
    Tags: defaultTags,
})

// For AWS, use default_tags provider config
provider, err := aws.NewProvider(ctx, "aws", &aws.ProviderArgs{
    DefaultTags: &aws.ProviderDefaultTagsArgs{
        Tags: defaultTags,
    },
})
```

## Error Handling

### Validate Inputs

```go
cfg := config.New(ctx, "")
environment := cfg.Require("environment")

validEnvs := map[string]bool{"dev": true, "staging": true, "prod": true}
if !validEnvs[environment] {
    return fmt.Errorf("invalid environment: %s", environment)
}
```

### Wrap Errors

```go
bucket, err := s3.NewBucket(ctx, "data", &s3.BucketArgs{})
if err != nil {
    return fmt.Errorf("failed to create S3 bucket: %w", err)
}
```

## Testing

### Unit Tests

```go
package main

import (
    "testing"

    "github.com/pulumi/pulumi/sdk/v3/go/pulumi"
    "github.com/stretchr/testify/assert"
)

type mocks int

func (mocks) NewResource(args pulumi.MockResourceArgs) (string, resource.PropertyMap, error) {
    return args.Name + "-id", args.Inputs, nil
}

func (mocks) Call(args pulumi.MockCallArgs) (resource.PropertyMap, error) {
    return args.Args, nil
}

func TestInfrastructure(t *testing.T) {
    err := pulumi.RunErr(func(ctx *pulumi.Context) error {
        // Test your infrastructure
        return nil
    }, pulumi.WithMocks("project", "stack", mocks(0)))
    assert.NoError(t, err)
}
```

## Summary Checklist

- [ ] Use ESC for secrets, never hardcode
- [ ] Enable OIDC for cloud authentication
- [ ] Protect stateful resources
- [ ] Create component resources for reusability
- [ ] Use stack references for cross-stack dependencies
- [ ] Always preview before applying
- [ ] Tag all resources consistently
- [ ] Validate configuration inputs
- [ ] Handle all errors with descriptive messages
- [ ] Run `go mod tidy` before deployments
