---
description: Load and display current project context from ConPort
allowed-tools: Bash
---

Load project context from ConPort and display a summary.

## Display Order

1. **Product Context** (project overview)
2. **Active Context** (current focus)
3. **In-Progress Work** (pending tasks)
4. **Recent Decisions** (last 5)

## Commands

```bash
# Check if ConPort exists
ls context_portal/context.db 2>/dev/null || echo "No ConPort database. Run /conport-init first."

# Product Context
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.get_product_context

# Active Context
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.get_active_context

# In-Progress Work
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.get_progress status:"in_progress"

# Recent Decisions
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.get_decisions
```

## Output Format

Present as a readable session orientation summary:

### Project Overview
[Product context summary]

### Current Focus
[Active context - what we're working on]

### Pending Work
- [In-progress item 1]
- [In-progress item 2]

### Recent Decisions
1. [Decision summary] - [rationale snippet]
