---
description: Create a knowledge graph link between ConPort items
argument-hint: [source_type:id -> target_type:id]
allowed-tools: Bash, AskUserQuestion
---

Create knowledge graph link: $ARGUMENTS

## Workflow

1. If $ARGUMENTS is empty, ask for:
   - Source type (decision, progress, pattern, custom_data)
   - Source ID
   - Target type
   - Target ID
   - Relationship type

2. Create the link:
   ```bash
   npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
     conport.link_conport_items \
     source_type:"$SOURCE_TYPE" \
     source_id:"$SOURCE_ID" \
     target_type:"$TARGET_TYPE" \
     target_id:"$TARGET_ID" \
     relationship:"$RELATIONSHIP"
   ```

3. Confirm link created

## Relationship Types
- implements - decision implements a pattern
- uses - feature uses a pattern
- depends_on - item depends on another
- supersedes - new decision replaces old one
- relates_to - general relationship

## Example
```bash
# Link a decision to a pattern it implements
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.link_conport_items \
  source_type:"decision" source_id:"dec-001" \
  target_type:"pattern" target_id:"pat-001" \
  relationship:"implements"
```

## Query Links
```bash
npx mcporter call --stdio "uvx --from context-portal-mcp conport-mcp --mode stdio" \
  conport.get_linked_items item_type:"decision" item_id:"dec-001"
```
