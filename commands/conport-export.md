---
description: Export ConPort data to markdown files for review or handoff
argument-hint: [output directory, default: ./context-export]
allowed-tools: Bash
---

Export ConPort to markdown.

Output directory: $ARGUMENTS (default: ./context-export)

## Command

```bash
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.export_conport_to_markdown output_dir:"${ARGUMENTS:-./context-export}"
```

## Creates
- product-context.md - Project overview
- active-context.md - Current working state
- decisions.md - All architectural decisions
- progress.md - Task history
- patterns.md - System patterns
- custom-data.md - Project-specific data

## Use Cases
- Handoff to another developer
- Human review of project history
- Backup project knowledge
- Generate documentation
