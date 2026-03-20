# Justfile Reference Manual

## Basic Syntax

### Recipes
Recipes are the primary unit of work in a `justfile`.
```just
# A descriptive comment
[group('category')]
recipe-name: dependency1 dependency2
    command1
    command2
```
- **Comments**: Always place comments *above* attributes.
- **Attributes**: Use `[attribute]` syntax (e.g., `[group('name')]`) directly above the recipe name.
- **Dependencies**: Listed after the colon.
- **Commands**: Must be indented.

### Variables and Assignments
```just
cc := "gcc"
flags := "-O3"

build:
    {{cc}} {{flags}} main.c -o main
```

## Advanced Features

### Groups and Attributes
Organize recipes into logical groups for better documentation.
```just
# Build the project
[group('build')]
compile:
    gcc main.c
```

### Functions and Conditionals
- `os()`, `arch()`, `env_var(name)`
- `target := if os() == "windows" { "main.exe" } else { "main" }`

## Best Practices

### Organization
1. **Default Recipe**: Define a `default` recipe first.
2. **Naming**: Use kebab-case.
3. **Comment & Attribute Order**: 
   - 1. Comment (`# ...`)
   - 2. Attribute (`[group(...)]`)
   - 3. Recipe name (`name:`)

### Parameters and Environment
- `greet name="world":`
- `export PORT := "8080"`
