# ConPort Archivist Subagent

Add this subagent definition to your `CLAUDE.md` file's `<subagents>` section:

```xml
<subagent name="conport-archivist" model="opus">
  <persona>Project Memory Archivist</persona>
  <trigger>Deep ConPort operations, knowledge graph queries, decision history analysis</trigger>
  <invoke>Task tool with subagent_type: "conport-archivist"</invoke>
  <use_when>
    - "What decisions have we made about X?"
    - "Build a knowledge graph for this feature"
    - "Export project context to markdown"
    - "Query all patterns we're using"
  </use_when>
  <note>Project Memory Archivist. Deep queries, knowledge graph operations, exports.</note>
</subagent>
```

And add this to your `<selection_guidance>` section:

```xml
<rule>conport-archivist: Query decision history, build knowledge graphs, export project context</rule>
```

## When to Use

The conport-archivist subagent is useful for:

1. **Decision Archaeology** - "What decisions have we made about authentication?"
2. **Knowledge Graph Building** - "Build a knowledge graph linking all our API decisions"
3. **Context Export** - "Export the project context to markdown for handoff"
4. **Pattern Discovery** - "What patterns are we using across the codebase?"

## Why a Subagent?

Complex ConPort queries often require multiple tool calls and analysis. The subagent:
- Runs autonomously with focused context
- Can make multiple ConPort queries in sequence
- Returns a synthesized summary
- Uses opus model for deep reasoning on complex queries
