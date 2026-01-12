# Frink Plugin

> **DEPRECATED**: Use [flow-next:interview](https://github.com/gmickel/gmickel-claude-marketplace) instead. See [Why Deprecated](#why-deprecated) for the full story.

Implementation of the Professor Frink technique for obsessive PRD interrogation in Claude Code.

## Why Deprecated

I built Frink to prepare specs for [Anthropic's official ralph-wiggum plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop). The idea: interrogate your PRD for gaps before letting Ralph run overnight.

Then I discovered Anthropic's plugin doesn't actually follow [Geoffrey Huntley's original vision](https://ghuntley.com/ralph/):

| Aspect | Geoff's Vision | Anthropic's Plugin |
|--------|----------------|-------------------|
| Session model | Fresh context per iteration | Single session, accumulating |
| State storage | File I/O | In-memory transcript |
| Loop mechanism | Dumb bash loop | Stop hook in same session |
| Re-anchoring | Every iteration | None |

Anthropic's version uses a stop hook that blocks exit and re-feeds the prompt in the SAME session. Transcript grows. Context fills up. Failed attempts pollute future iterations. No re-anchoring means drift is inevitable.

[Gordon Mickel's flow-next](https://github.com/gmickel/gmickel-claude-marketplace) actually implements the original vision correctly:
- Fresh context per iteration (external bash loop, new `claude -p` each time)
- File I/O as state (`.flow/` directory)
- Re-anchors EVERY task (re-reads epic spec, task spec, git state)
- Multi-model reviews via RepoPrompt
- Auto-blocks stuck tasks after N failures

**flow-next:interview** does everything Frink does (spec interrogation) plus integrates with a proper autonomous workflow. There's no reason to maintain Frink separately.

## Migration

Replace:
```bash
/frink:feed-ralph
```

With:
```bash
# Install flow-next
/plugin marketplace add https://github.com/gmickel/gmickel-claude-marketplace
/plugin install flow-next

# Use the interview command
/flow-next:interview "your feature description"
# or point to a spec file
/flow-next:interview specs/my-feature.md
```

---

## Historical Documentation

*The following is preserved for reference.*

### What Frink Did

Before letting Ralph run overnight, Frink asked all the detailed questions about your PRD:

- Missing error states ("What happens when rembg fails?")
- Vague values ("'Reasonably sized' is not a specification")
- Edge cases ("User drops a .gif? File is 500MB? Disk full?")
- Undefined behavior ("5 images - sequential or parallel?")
- Dependency gaps ("What if Homebrew isn't installed?")

Every ambiguity Ralph encounters overnight becomes a guess. Guesses become bugs. Bugs become wasted overnight runs.

### The Three Phases

**Phase 1: Assessment** - Scans your PRD for all gaps and ambiguities

**Phase 2: Interrogation** - Asks questions ONE AT A TIME until every gap is filled:

```
+---------------------------------------------------------------------+
| GLAVIN #1 of 7: Error states undefined                              |
+---------------------------------------------------------------------+
| Context:                                                            |
| When rembg fails, Ralph will either crash silently, show a          |
| Python traceback, or invent an error message.                       |
|                                                                     |
| Question:                                                           |
| What should the user see when rembg fails to process an image?      |
|                                                                     |
| Example answer format:                                              |
| "Show: 'Processing failed. Try a different image.'"                 |
+---------------------------------------------------------------------+
```

**Phase 3: Spec Generation** - Compiles answers into structured additions for your PRD

### The 18 Gap Categories

Frink checked these categories with priority ratings:

| Priority | Categories |
|----------|------------|
| HIGH | Error States, Vague Values, Edge Cases, API/Integration Specs, Data Formats |
| MEDIUM | Dependency Tree, Batch/Async Behavior, UI Specifications, Validation Rules, Configuration, Platform/Environment |
| LOW-MEDIUM | Test Criteria, Logging/Observability |
| VARIES | Security, State Management, Performance Requirements, Migration/Compatibility, Internationalization |

These categories could be contributed to flow-next:interview if there's interest.

### Why "Frink"?

Named after Professor Frink (the eccentric scientist from The Simpsons), embodying obsessive specification before execution:

- **"Glavin!"** - his exclamation when something unexpected happens
- **"With the X and the Y and the 'hey, hey, hey'..."** - over-explaining technical babble
- **Brilliant but socially inept** - exactly what you need interrogating specs

```
You write:     "Handle errors gracefully"
Ralph:         *eats paste*
Frink says:    "Glavin! Define 'gracefully' or Ralph will guess."
```

## Credits

- [flow-next](https://github.com/gmickel/gmickel-claude-marketplace) - The correct implementation
- [Geoffrey Huntley](https://ghuntley.com/ralph/) - Origin of the Ralph technique
- Matt Groening - The Simpsons

## License

MIT
