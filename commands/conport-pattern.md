---
description: Log a system pattern to ConPort for future reference
argument-hint: [pattern name]
allowed-tools: Bash, AskUserQuestion
---

Log system pattern: $ARGUMENTS

## Workflow

1. If $ARGUMENTS is empty, ask for pattern name

2. Ask for description (what the pattern does, when to use it)

3. Ask for tags (comma-separated, e.g., "architecture, data-layer")

4. Log to ConPort:
   ```bash
   npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
     conport.log_system_pattern \
     name:"$NAME" \
     description:"$DESCRIPTION" \
     tags:'["tag1", "tag2"]'
   ```

5. Confirm logged and show pattern ID

6. Ask if user wants to link this pattern to existing decisions

## Common Patterns
- Repository Pattern, Service Layer, Factory Pattern
- Event-Driven Architecture, CQRS, Saga Pattern
- API Gateway, Circuit Breaker, Rate Limiting
- Feature Flags, A/B Testing, Blue-Green Deployment

## Example
```bash
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.log_system_pattern \
  name:"Repository Pattern" \
  description:"Abstract data access behind interfaces. Used for all database operations to enable testing and future migration." \
  tags:'["architecture", "data-layer", "testing"]'
```
