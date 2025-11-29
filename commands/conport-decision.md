---
description: Log an architectural decision to ConPort with rationale and tags
argument-hint: [decision summary]
allowed-tools: Bash, AskUserQuestion
---

Log architectural decision: $ARGUMENTS

## Workflow

1. If $ARGUMENTS is empty, ask for decision summary

2. Ask for rationale (why this decision was made)

3. Ask for details (implementation notes, alternatives considered) - optional

4. Ask for tags (comma-separated, e.g., "architecture, database, performance")

5. Log to ConPort:
   ```bash
   npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
     conport.log_decision \
     summary:"$SUMMARY" \
     rationale:"$RATIONALE" \
     details:"$DETAILS" \
     tags:'["tag1", "tag2"]'
   ```

6. Confirm logged and show decision ID

7. Ask if user wants to link this decision to existing items (progress, patterns)

## Common Tags
- architecture, database, api, security, performance
- frontend, backend, infrastructure, testing
- dependency, migration, refactoring

## Example
```bash
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.log_decision \
  summary:"Use PostgreSQL for primary database" \
  rationale:"Need ACID compliance and JSON support for flexible schemas" \
  details:"Considered MongoDB but relational model fits our domain better" \
  tags:'["database", "architecture"]'
```
