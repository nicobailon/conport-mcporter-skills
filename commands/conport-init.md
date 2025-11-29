---
description: Initialize ConPort for current project - creates database and sets up product context
allowed-tools: Bash, Read, Write, AskUserQuestion
---

Initialize Context Portal (ConPort) for this project.

## Steps

1. Check if ConPort database already exists:
   ```bash
   ls -la context_portal/context.db 2>/dev/null && echo "EXISTS" || echo "NOT_FOUND"
   ```

2. If exists, ask user if they want to continue (will append, not replace)

3. Gather project context interactively:
   - Project name and purpose
   - Tech stack and architecture
   - Key features and goals
   - Current development status

4. Create product_context:
   ```bash
   npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
     conport.update_product_context content:"[GATHERED_CONTEXT]"
   ```

5. Create initial active_context:
   ```bash
   npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
     conport.update_active_context content:"Project initialized. Ready for development."
   ```

6. Report success with available commands:
   - /conport-context - view current context
   - /conport-decision - log architectural decisions
   - /conport-pattern - document patterns
   - /conport-export - export to markdown

## MCPorter Base
```bash
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio"
```
