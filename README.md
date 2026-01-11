# Frink Plugin

Implementation of the Professor Frink technique for obsessive PRD interrogation in Claude Code.

```
/frink:feed-ralph   ->  "Feed Ralph a properly specified spec"
/frink:glavin       ->  (alias - Frink's catchphrase)
```

## What is this?

Before you let [Ralph Loop](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) run overnight, you need someone to ask all the detailed questions about your PRD.

That's Frink.

This technique is inspired by Professor Frink (the eccentric scientist from The Simpsons), embodying the philosophy of obsessive specification before execution.

**Have a PRD?** Frink interrogates it for gaps.
**No PRD yet?** Frink interrogates YOU to create one.

Either way, Frink finds:
- Missing error states ("What happens when rembg fails?")
- Vague values ("'Reasonably sized' is not a specification")  
- Edge cases ("User drops a .gif? File is 500MB? Disk full?")
- Undefined behavior ("5 images - sequential or parallel?")
- Dependency gaps ("What if Homebrew isn't installed?")

Every ambiguity Ralph encounters overnight becomes a guess. Guesses become bugs. Bugs become wasted overnight runs.

Frink eliminates the guesses.

## How It Works

Frink runs in three phases:

**Phase 1: Assessment** - Scans your PRD for all gaps and ambiguities

**Phase 2: Interrogation** - Asks you questions ONE AT A TIME until every gap is filled:

```
┌─────────────────────────────────────────────────────────────────┐
│ GLAVIN #1 of 7: Error states undefined                          │
├─────────────────────────────────────────────────────────────────┤
│ Context:                                                        │
│ When rembg fails, Ralph will either crash silently, show a      │
│ Python traceback, or invent an error message.                   │
│                                                                 │
│ Question:                                                       │
│ What should the user see when rembg fails to process an image?  │
│                                                                 │
│ Example answer format:                                          │
│ "Show: 'Processing failed. Try a different image.'"             │
└─────────────────────────────────────────────────────────────────┘
```

**Phase 3: Spec Generation** - Compiles your answers into structured additions for your PRD

## Installation

```bash
# Add the marketplace, then install
/plugin marketplace add benfallon/frink
/plugin install frink@frink-plugin
```

Or clone locally:

```bash
git clone https://github.com/benfallon/frink.git ~/.claude/plugins/frink
```

## Usage

```bash
# Frink auto-detects PRD.md, SPEC.md, or docs in your project
# No PRD yet? He'll interview you to create one
/frink:feed-ralph

# Or point to a specific file
/frink:feed-ralph path/to/my-spec.md
```

Frink looks for spec files in this order:
1. PRD.md, SPEC.md, README.md in project root
2. Markdown files in /docs or /specs directories
3. If nothing found, asks you what you're building

**Pro tip:** Enter Plan Mode first (Shift+Tab until you see "⏸ plan mode on") so Frink can analyze without modifying anything. Then exit Plan Mode when you're ready to generate spec additions.

## The Philosophy

Ralph Wiggum works because he's relentlessly literal. He does exactly what you tell him.

The failure mode isn't Ralph - it's your spec.

Frink exists *before* execution, not during. He's the obsessive gate that forces implicit assumptions into explicit language.

```
You write:     "Handle errors gracefully"
Ralph:         *eats paste*
Frink says:    "Glavin! Define 'gracefully' or Ralph will guess."
```

## The Workflow

```
1. Write your PRD (or let Frink help you create one)
2. Enter Plan Mode (Shift+Tab until you see "⏸ plan mode on")
3. /frink:feed-ralph
4. Frink assesses -> lists all Glavins
5. Frink asks you questions ONE BY ONE
6. You answer each (or skip)
7. Frink generates spec additions
8. Exit Plan Mode -> apply the additions
9. Run ralph-loop with your complete spec
10. Sleep
```

**Example post-frink ralph-loop command (simple):**

```bash
/ralph-loop "Build everything per PRD.md. Output <promise>COMPLETE</promise> when done." --completion-promise "COMPLETE" --max-iterations 50
```

After Frink, your PRD should be self-sufficient. Ralph reads it, does what it says.

**Or be explicit (for extra assurance):**

```bash
/ralph-loop "Build the image background remover per PRD.md.

Success criteria:
- All features from PRD.md implemented
- Error handling per Error Handling section
- UI matches UI Specifications section
- All edge cases handled per Edge Cases section
- Tests passing with >80% coverage

Output <promise>COMPLETE</promise> when done." --completion-promise "COMPLETE" --max-iterations 50
```

The key difference: Frink doesn't just list problems - he **interrogates you** until every ambiguity is resolved.

## Why "Frink"?

The technique is named after Professor Frink (the eccentric scientist from The Simpsons), embodying the philosophy of obsessive specification before execution. Known for:

- **"Glavin!"** - his exclamation when something unexpected happens
- **"With the X and the Y and the 'hey, hey, hey'..."** - over-explaining technical babble no one asked for
- **Brilliant but socially inept** - exactly what you need interrogating specs before letting an AI run unsupervised

## Credits

- [Ralph Loop plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) - The loop that keeps going
- [Geoffrey Huntley](https://ghuntley.com/ralph/) - Origin of the Ralph technique
- Matt Groening - The Simpsons

## File Structure

```
frink/                          # Marketplace root
├── .claude-plugin/
│   └── marketplace.json        # Points to ./plugins/frink
├── plugins/
│   └── frink/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── commands/
│           ├── feed-ralph.md
│           └── glavin.md
├── README.md
└── LICENSE
```

## License

MIT
