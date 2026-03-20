---
name: justfile
description: Create, optimize, and maintain justfiles for project task automation. Use when the user needs to automate builds, tests, deployments, or update existing tasks with `just`.
---

# Justfile Skill

Expert guidance on creating and maintaining `justfiles` with correct grouping, attribute placement, and validation.

## Core Principles

- **Comment First**: Always place documentation comments above recipe attributes.
- **Group Organization**: Use `[group('name')]` to categorize related tasks.
- **Portability**: Use built-in functions like `os()` for cross-platform logic.

## Common Patterns

### Correct Recipe Structure
```just
# List all available recipes
[group('setup')]
default:
    @just --list
```

### Parameterized Recipes
```just
# Deploy to a specific environment
[group('deploy')]
deploy env="prod":
    ./scripts/deploy.sh --{{env}}
```

## Advanced Features

Refer to the official [just manual](https://just.systems/man/en/) and the full local reference for advanced syntax:
- **Grouping & Attributes**: [just-manual-summary.md](references/just-manual-summary.md)

## Best Practices
- Place `[group(...)]` attributes *below* the recipe's descriptive comment.
- Use `:=` for constant assignments.
- Always include a `default` recipe.
