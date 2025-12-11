# Contributing to Pulumi Powers for Kiro

Thank you for your interest in contributing to Pulumi Powers for Kiro!

## How to Contribute

### Reporting Issues

- Use GitHub Issues to report bugs or suggest features
- Include as much detail as possible
- For bugs, include steps to reproduce

### Pull Requests

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Make your changes
4. Ensure documentation is updated
5. Commit your changes (`git commit -m "Add my feature"`)
6. Push to your fork (`git push origin feature/my-feature`)
7. Open a Pull Request

### Documentation Updates

- Keep POWER.md files consistent across all powers
- Update steering files when adding new patterns or best practices
- Update README.md if adding new features or changing installation steps

## Power Structure

Each power should follow this structure:

```
pulumi-<language>/
├── POWER.md              # Required: Metadata and onboarding
├── mcp.json              # Required: MCP server configuration
└── steering/             # Required: Workflow guidance
    ├── getting-started.md
    ├── code-style.md
    ├── esc-integration.md
    ├── best-practices.md
    ├── idp-patterns.md
    └── mcp-usage.md
```

### POWER.md Format

The POWER.md file must include:

```yaml
---
name: "power-name"
displayName: "Human Readable Name"
description: "Brief description of what the power does"
keywords: ["keyword1", "keyword2"]
author: "Author Name"
---
```

Followed by:
- Overview section
- Capabilities list
- Onboarding instructions
- Steering files list

### Steering Files

Each steering file should:
- Have a clear, descriptive title
- Include trigger conditions (when to activate)
- Provide actionable guidance
- Include code examples where applicable
- Follow the existing format for consistency

## Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Help maintain a welcoming community

## Questions?

Open an issue with the "question" label if you have questions about contributing.
